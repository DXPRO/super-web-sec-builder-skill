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
- **Cookies de sessão:** Defina sempre `HttpOnly; Secure; SameSite=Lax` (ou `Strict` quando não depender de links externos). Nunca use `SameSite=None` sem necessidade real.
- **Ações que alteram estado (POST/PUT/PATCH/DELETE):**
  - Nunca execute mutações de estado (ex.: alterar email, transferir, deletar) em requisições `GET`.
  - Exija **token CSRF criptográfico ligado à sessão do usuário** (não apenas um token estático global, e rejeite se o campo estiver ausente ou vazio — nunca pule validação se o campo faltar).
- **APIs JSON não são imunes por padrão:** Formulários HTML cross-origin conseguem enviar `Content-Type: text/plain` ou `application/x-www-form-urlencoded` sem preflight CORS. Valide **estritamente** no backend que `Content-Type` começa com `application/json` (rejeitando `text/plain` com `415 Unsupported Media Type`) além de exigir header customizado / token Bearer ou CSRF.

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

> Ajuste `script-src`, `style-src` e `connect-src` conforme os domínios exatos de fontes/APIs usados pelo projeto (prefira `nonce` ou hashes em vez de `'unsafe-inline'` em scripts).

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
