# Fase 5 — Auditoria Defensiva de Segurança (AppSec) e Caça a Bugs

> Destilação defensiva do `Claude-BugHunter` adaptada exclusivamente para blindagem de código próprio, revisão de aplicações web/APIs e correção estruturada de bugs.

---

## 1. Checklist de Vulnerabilidades Web (Revisão e Prevenção)

### A. XSS (Cross-Site Scripting — Reflected, Stored, DOM & SVG)
- **Regra de ouro:** Trate toda entrada do usuário como texto não confiável e aplique **encoding contextual na saída** (HTML body, atributo HTML, URL ou JSON).
- **Sinks perigosos proibidos em JS sem sanitização estrita:** `innerHTML`, `outerHTML`, `document.write()`, `insertAdjacentHTML()`, `eval()`, `new Function()`, `setTimeout(string)`, `dangerouslySetInnerHTML`, `v-html`.
  - *Seguro:* Use `textContent` / `innerText` ou criação explícita via `document.createElement`. Se precisar renderizar HTML rico (ex.: Markdown), sanitize no servidor e/ou com **DOMPurify atualizado** (evite combinações `<math>`/`<svg>` + `<style>` que causam mutation XSS).
- **Links dinâmicos (`href` / `src`):** Nunca aceite URLs arbitrárias sem validar o protocolo. Bloqueie `javascript:`, `data:` e `vbscript:`; exija `https:` ou `http:` ou caminho relativo `/`.
- **Upload/Renderização de SVG:** Arquivos `.svg` podem conter `<script>` e manipuladores `onload`. Sirva uploads de usuário em domínio separado/sandboxed ou force `Content-Disposition: attachment` + `X-Content-Type-Options: nosniff`, ou sanitize o SVG removendo scripts e event handlers.

### B. SQL Injection (SQLi) e NoSQL Injection
- **SQLi:** Nunca concatene ou interpole entrada do usuário em queries (`"SELECT ... " + id` ou template strings). Use **sempre Prepared Statements / Queries Parametrizadas** (`?`, `$1`, `:param`) ou métodos nativos do ORM sem raw fragments.
- **Ordenação e colunas dinâmicas (`ORDER BY`, `GROUP BY`):** Parâmetros de bind não protegem nomes de coluna/tabela. Use **allowlist explícita** (ex.: `const allowedSorts = { name: 'name', date: 'created_at' }`).
- **NoSQLi (MongoDB / Mongoose):** Nunca passe `req.body` ou `req.query` direto para `.find(req.query)`. Um objeto `{"$ne": ""}` ou `{"$regex": ".*"}` burla login/filtros. Valide tipos estritamente (`typeof x === 'string'`, Zod/Joi) e bloqueie `$where`.

### C. CSRF (Cross-Site Request Forgery)
- **Cookies de sessão:** Use `HttpOnly; Secure` em HTTPS e selecione `SameSite=Lax`/`Strict` de acordo com os fluxos legítimos. Só use `SameSite=None` quando necessário e sempre com `Secure`.
- **Ações que alteram estado (POST/PUT/PATCH/DELETE):** Nunca execute mutações de estado em `GET`. Para autenticação enviada automaticamente pelo navegador (especialmente cookies), aplique proteção CSRF apropriada à arquitetura, como token ligado à sessão e/ou validação de origem conforme o framework. Não exija token CSRF de forma cega quando o mecanismo não usa credenciais ambientemente enviadas; registre o threat model e as proteções compensatórias. `SameSite` sozinho não deve ser presumido como proteção suficiente em todos os fluxos.
- **APIs JSON não são imunes por padrão:** Rejeite tipos de conteúdo inesperados e avalie ataques via formulários cross-origin. `Content-Type: application/json` ou um header customizado pode ajudar, mas não substitui autenticação, autorização, CORS restritivo e proteção CSRF quando aplicável.

### D. IDOR / BOLA / BFLA (Quebra de Controle de Acesso em Objetos e Rotas)
- **Login ≠ Autorização:** Todo endpoint de API — inclusive rotas ocultas em bundles SPA (`/api/v2/...`) ou GraphQL — deve validar **autenticação** E **posse do recurso (ownership)**.
- **Query com escopo obrigatório:**
  - *Vulnerável:* `Invoice.findById(req.params.id)`
  - *Seguro:* `Invoice.findOne({ _id: req.params.id, userId: req.user.id, tenantId: req.user.tenantId })`
- **Multi-tenancy e privilégios:** Nunca confie em `user_id`, `org_id`, `role_id` ou `is_admin` vindos do corpo da requisição; derive sempre do token/sessão validado no servidor.
- **Consistência entre verbos e versões:** Verifique permissões em **todos** os métodos HTTP (`GET`, `POST`, `PUT`, `PATCH`, `DELETE`) e em versões antigas (`/api/v1` vs `/api/v2`).

### E. SSRF (Server-Side Request Forgery)
- Sempre que o servidor buscar uma URL fornecida pelo usuário (preview de link, webhook, importação, gerador de PDF/headless browser):
  1. Permita apenas esquemas `http://` e `https://` (bloqueie `file://`, `gopher://`, `ftp://`).
  2. Resolva o DNS antes da conexão e **bloqueie faixas privadas/internas/link-local**: `127.0.0.0/8`, `10.0.0.0/8`, `172.16.0.0/12`, `192.168.0.0/16`, `169.254.0.0/16` (AWS/GCP/Azure metadata!), `::1`, `fc00::/7`.
  3. **Desabilite redirecionamentos automáticos** (`redirect: 'manual'` / `follow_redirects=False`) ou revalide o destino a cada salto 30x (protege contra redirect SSRF e DNS rebinding).
  4. Prefira uma **allowlist de domínios confiáveis** sempre que possível.

### F. Open Redirect
- Nunca redirecione diretamente para `?next=`, `?redirect=`, `?returnTo=` ou `redirect_uri` sem validação.
- **Armadilhas clássicas de validação fraca:** `//evil.com`, `/\evil.com`, `https://meusite.com@evil.com`, `https://meusite.com.evil.com`, `%2Fevil.com`.
- **Implementação segura:**
  - Aceite apenas caminhos relativos começando com uma única `/` seguida de caractere alfanumérico (rejeite `//` e `/\`), **ou** faça parse com `new URL(input, ORIGIN)` e compare `parsed.origin === ALLOWED_ORIGIN` (igualdade estrita de origem, nunca `includes()` ou `endsWith()`).

### G. Upload Inseguro de Arquivos
- **Nunca confie** na extensão original sozinha nem no header `Content-Type` enviado pelo cliente.
- **Defesa em camadas:**
  1. Allowlist estrita de extensões (apenas a extensão final após normalização em minúsculas; rejeite null bytes `%00` e dupla extensão executável).
  2. Valide **magic bytes** reais do conteúdo (JPEG `FF D8 FF`, PNG `89 50 4E 47`, PDF `25 50 44 46`) e reprocesse imagens com biblioteca segura (re-encode remove payloads poliglotas e metadados maliciosos).
  3. Gere nome aleatório (`UUID`) sem aproveitar o `filename` do usuário no caminho em disco.
  4. Em extração de `.zip`/`.tar` (**Zip Slip**), normalize o caminho de destino (`path.resolve`) e garanta que começa com o diretório base permitido; rejeite symlinks.
  5. Armazene fora da pasta pública executável (ou em object storage separado com `Content-Disposition: attachment`).

### H. CORS e `postMessage`
- **CORS:** Nunca reflita o header `Origin` da requisição em `Access-Control-Allow-Origin` junto com `Access-Control-Allow-Credentials: true`. Nunca aceite `Origin: null`. Se usar regex de subdomínios, ancore início/fim e escape os pontos (`^https:\/\/[a-z0-9-]+\.seudominio\.com$`), rejeitando `http://` em produção.
- **`postMessage`:**
  - No receptor (`window.addEventListener('message', e => ...)`): valide `e.origin === 'https://origem-exata.com'` (nunca use `indexOf` ou `endsWith`), antes de ler `e.data`.
  - No emissor: nunca envie tokens ou dados sensíveis com `targetOrigin = '*'`; especifique a origem exata de destino.

---

## 2. Varredura de Segredos e Vazamentos no Frontend / Build

Antes de finalizar qualquer código ou build web, audite os arquivos públicos e o bundle JS:

1. **Source Maps em produção:** Desative `.js.map` públicos (`GENERATE_SOURCEMAP=false` no CRA, `productionBrowserSourceMaps: false` no Next.js, `sourcemap: false` no Vite em produção) ou restrinja acesso apenas a ferramentas internas de observabilidade.
2. **Arquivos ocultos nunca servidos pelo servidor web:** Garanta bloqueio/ausência de `.env`, `.env.local`, `.env.production`, `.git/`, `.DS_Store`, dumps SQL, `swagger.json` interno e rotas de debug (`/phpinfo.php`, `/actuator`).
3. **Nenhuma chave privada no cliente:** Prefixos públicos (`NEXT_PUBLIC_`, `VITE_`) só devem conter chaves públicas não privilegiadas. Qualquer chave de banco, IA, pagamento ou webhook deve ficar **apenas no backend**.

### Padrões de Auditoria (Busque no código-fonte e bundles antes de publicar)
Verifique via busca regex se há vazamentos acidentais:
- **Cloud / Infra:** `AKIA[0-9A-Z]{16}`, `ASIA[0-9A-Z]{16}`, `"type"\s*:\s*"service_account"`, `-----BEGIN (RSA |EC |OPENSSH |)PRIVATE KEY-----`
- **IA & APIs:** `sk-ant-`, `sk-proj-`, `sk-[A-Za-z0-9]{20}T3BlbkFJ`, `hf_[A-Za-z0-9]{30,}`, `AIza[0-9A-Za-z_-]{35}` (validar escopo se Maps vs Auth)
- **Pagamentos & SaaS:** `sk_live_[0-9A-Za-z]{24,}`, `ghp_[A-Za-z0-9]{36}`, `github_pat_`, `xox[abpors]-`, `SG\.[A-Za-z0-9_-]{22}\.`, `npm_[A-Za-z0-9]{36}`
- **Auth em URLs / Tokens hardcoded:** `https?://[^/\s:@]+:[^/\s:@]+@`, `Bearer\s+[A-Za-z0-9._-]{20,}`, `eyJ[A-Za-z0-9_-]{10,}\.eyJ` (diferenciar JWT de exemplo de token real).

---

## 3. Cabeçalhos de Segurança HTTP Recomendados

Configure no servidor web, reverse proxy (Nginx/Cloudflare) ou middleware da aplicação:

```http
Strict-Transport-Security: max-age=31536000; includeSubDomains
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Referrer-Policy: strict-origin-when-cross-origin
Permissions-Policy: camera=(), microphone=(), geolocation=()
Content-Security-Policy: default-src 'self'; script-src 'self'; style-src 'self' 'unsafe-inline'; img-src 'self' data: https:; object-src 'none'; base-uri 'self'; frame-ancestors 'none'; form-action 'self';
```

> Este é um ponto de partida, não uma política universal. Ajuste `script-src`, `style-src`, `connect-src`, fontes, imagens e frames conforme o projeto; prefira nonces/hashes a `'unsafe-inline'` quando tecnicamente possível. Restrinja origens em vez de liberar `https:` sem necessidade e valide primeiro com `Content-Security-Policy-Report-Only`. Aplique HSTS somente depois de confirmar HTTPS e cobertura dos subdomínios afetados; `includeSubDomains` pode quebrar hosts que ainda não usam HTTPS.

---

## 4. Protocolo Estruturado de Depuração e Correção de Bugs

Ao investigar um bug ou falha de segurança em código existente, siga esta ordem sem pular etapas:

1. **Reproduzir com caso mínimo isolado:** Capture exatamente entrada, rota, método HTTP, usuário/sessão e saída observada. Não deduza comportamento de código sem ler a implementação e os logs reais.
2. **Verificar ordenação de camadas (*Layer Ordering Trap*):** Confirme *qual* camada respondeu antes de concluir a causa. Exemplo: um `400 Bad Request` em payload malformado pode vir de um sanitizador/parser global que roda *antes* do middleware de auth — teste também com payload mínimo bem-formado `{}` para verificar onde a autenticação realmente está.
3. **Isolar a causa raiz e o parâmetro exato:** Se uma ação aceita múltiplos parâmetros (`url`, `apiUrl`, `redirect`), teste um por vez com controle negativo para corrigir a fonte real, não o sintoma.
4. **Corrigir na origem (Server-Side First):** Validações no frontend melhoram a UX, mas **nunca** substituem validação de esquema, autorização e sanitização no backend.
5. **Caçar regressões em rotas irmãs:** Depois de corrigir um endpoint ou componente (ex.: `/api/v2/invoices/:id` ou método `POST`), verifique imediatamente:
   - Versões antigas (`/api/v1/...`)
   - Outros verbos HTTP (`PUT`, `PATCH`, `DELETE`, `GET`)
   - Fluxos parecidos no mesmo módulo (ex.: cadastro vs edição de perfil).
6. **Validar com teste positivo + teste negativo:** Confirme que o caso legítimo continua funcionando e que o payload/acesso indevido agora falha de forma segura (401/403/400 sem vazar stack trace ou dados internos).

---

## 5. Autenticação, sessões, autorização e privacidade

- **Autenticação:** Identifique o provedor e o modelo de sessão existentes; não crie criptografia, fluxo de login ou armazenamento de senha próprio quando o projeto já usa solução mantida. Considere MFA/reautenticação conforme risco das operações. Proteja login, recuperação, convite e alteração de credenciais contra abuso e enumeração de contas.
- **Sessões:** Defina expiração, rotação após autenticação ou mudança de privilégio, logout/invalidação, armazenamento seguro e resposta a roubo/revogação. Proteja cookies com atributos adequados e nunca coloque credenciais sensíveis em URL ou `localStorage` sem análise explícita.
- **Autorização:** Modele ator × recurso × ação × tenant; negue por padrão. Faça checagem no servidor para cada requisição/ação, inclusive APIs, exportações, arquivos estáticos, tarefas em background e rotas não ligadas à navegação. IDs enviados pelo cliente selecionam objetos, mas não provam permissão.
- **Dados:** Minimize dados retornados à UI, Server Components e logs. Remova ou reduza PII de logs; aplique retenção e acesso compatíveis com a necessidade. Escopo e filtros de um dashboard/exportação precisam respeitar as mesmas permissões do backend.
- **Indexação:** `noindex`, `robots.txt`, URLs difíceis de adivinhar e esconder links não são autenticação nem autorização. Teste o acesso direto à rota e ao endpoint sem depender da interface.

### Next.js (App Router e Pages Router)

Classifique cada superfície de servidor separadamente: Server Actions, Route Handlers/API Routes, Server Components, páginas de dados, Draft Mode e integrações. Valide entradas não confiáveis, autentique e autorize o recurso no limite de confiança que todos os caminhos protegidos realmente percorrem. Middleware/Proxy pode filtrar ou redirecionar cedo, mas não deve ser a única autorização. Retorne DTOs mínimos ao browser e inclua usuário/tenant/audiência em cache quando isso alterar quais dados podem ser compartilhados. Corrija versões vulneráveis do framework.

Consulte a [OWASP Next.js Security Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Nextjs_Security_Cheat_Sheet.html) e a documentação de segurança da versão alvo; não transplante controles de uma versão para outra sem verificar nomes de APIs e comportamento.

---

## 6. Verificação de dependências e portões de CI

Ao importar ou manter dependências, confira lockfile, versão/runtime, manutenção, avisos e licenças. Use o gerenciador do projeto em modo frozen/locked quando houver lockfile. Execute auditoria de dependências e atualize pacotes por meio de testes; não faça upgrade em massa sem verificar compatibilidade.

Adicione verificações proporcionais ao stack e ao risco:

- lint, typecheck e testes unitários/integrados existentes;
- scanner de dependências e alerta de vulnerabilidades;
- scanner de segredos em arquivos e histórico relevante;
- análise estática de segurança e testes negativos de autorização por ator/tenant;
- testes de headers, cookies e CSP em ambiente de staging;
- testes de acessibilidade e contrastes nos tokens/pares aprovados.

Não alegue que uma ferramenta foi executada se não houver saída observável. Registre versão, comando, escopo, limitações e achados relevantes; revise falsos positivos sem apagar o registro.

---

## 7. Escopo, padrão de verificação e relatório

Faça revisão de código em modo read-only por padrão. Testes ativos só podem atingir código/sistemas próprios ou explicitamente autorizados. Use local/staging por padrão. Não execute brute force, DoS, exploração destrutiva, exclusão de dados, alteração de contas, upload de payloads persistentes ou varredura ampla de produção sem autorização específica para aquele alvo e método.

Use o [OWASP ASVS](https://owasp.org/www-project-application-security-verification-standard/) como catálogo de requisitos verificáveis e escolha o rigor de acordo com risco e contexto. Registre a versão (por exemplo, `v5.0.0`) junto aos identificadores para evitar ambiguidade entre versões. Não trate uma checklist curta como certificação ASVS.

Para cada achado, forneça: identificador, gravidade e impacto, pré-condições/ator, rota e método quando aplicável, evidência mínima sem expor dados sensíveis, causa raiz, correção e teste positivo/negativo de regressão. Separe achado confirmado de hipótese e não declare segurança absoluta.
