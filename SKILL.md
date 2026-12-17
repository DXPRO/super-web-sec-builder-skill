---
name: super-web-sec-builder
description: >-
  Orquestrador completo para projetar, desenvolver, revisar e blindar interfaces web,
  landing pages, dashboards e sistemas full-stack. Unifica CRO e copywriting, revisão
  anti-IA, Design System com contraste WCAG, SEO técnico com JSON-LD e auditoria
  defensiva de AppSec e correção de bugs. Use ao criar ou refatorar páginas web,
  sistemas, componentes ou auditar e corrigir falhas de segurança e bugs.
license: MIT
metadata:
  version: "1.0.0"
---

# Super Web & Sec Builder

Orquestrador modular em 5 fases para entregar interfaces, landing pages e sistemas web completos, rápidos, acessíveis e seguros.

## Regra de Divulgação Progressiva (Obrigatória)

**NUNCA carregue todos os arquivos de `references/` de uma só vez.** Leia cada guia **apenas no momento exato** em que a fase correspondente iniciar, seguindo a Matriz de Roteamento abaixo. Ao concluir uma fase, avance para a próxima carregando somente o arquivo necessário.

---

## Regra Universal Obrigatória de Copy para Interfaces

Esta regra se aplica a todo texto novo ou reescrito que apareça em sites e aplicações, mesmo quando as Fases 1 e 2 forem puladas:

- Não insira emojis ou pictogramas decorativos em títulos, botões, CTAs, links, navegação, rótulos, placeholders, alertas, mensagens ou corpo de página. Não use setas ou símbolos decorativos como parte do texto.
- Não use travessão (`—`) nem meia-risca (`–`) como pontuação em copy nova. Reescreva com ponto, vírgula, dois-pontos ou parênteses. Para intervalos, escreva `de X a Y`. Preserve hífen ASCII em palavras compostas, nomes oficiais, código e URLs.
- Escreva rótulos de ação com verbo e resultado real, sem promessas vagas. Não invente benefícios, prazos, preços, provas, clientes ou funcionalidades.
- Preserve texto fornecido literalmente pelo usuário e requisitos legais ou de marca. Só abra exceção à regra de estilo quando o usuário pedir explicitamente; não acrescente esses elementos por iniciativa própria.
- Antes da entrega, revise o texto visível e leia [references/02-humanizer-anti-ai.md](references/02-humanizer-anti-ai.md). Para headlines, landing pages e CTAs de conversão, leia também [references/01-cro-copywriting.md](references/01-cro-copywriting.md).

---

## Matriz de Roteamento por Tipo de Tarefa

Classifique a solicitação do usuário **antes de ler qualquer referência** para economizar contexto e evitar etapas irrelevantes:

| Tipo de Tarefa | Fluxo de Fases | O que Pular e Por quê |
|---|---|---|
| **Landing Page de Vendas / Institucional / Produto** | `Fase 1 → Fase 2 → Fase 3 → Fase 4 → Fase 5` | Executa o pipeline completo: conversão, humanização, UI/UX, SEO/Schema e blindagem. |
| **Sistema Web / Dashboard / Design System / Componente de UI** | `Fase 3 → Fase 4 (semântica e acessibilidade) → Fase 5 (rigorosa)` | Pula Fases 1 e 2 quando não houver conteúdo comercial. Use `noindex` apenas para reduzir indexação; isso nunca substitui autenticação nem autorização. |
| **Auditoria de Segurança ou Correção de Bug** | `Fase 5` (direto) | Pula Fases 1 a 4; vai direto para análise de vulnerabilidades, segredos e depuração. |
| **Revisão de Copy / Conteúdo Existente** | `Fase 1 → Fase 2` (+ `Fase 4` se artigo/página pública) | Foco em clareza, conversão, remoção de clichês de IA e metadados on-page. |

> **Regra de Stack Agnóstica:** Todas as instruções funcionam em HTML/CSS/JS puro, PHP, Tailwind CSS, React, Next.js, Vue ou qualquer outro stack web. Detecte o stack no projeto atual (`package.json`, `composer.json`, arquivos `.html`/`.php`) antes de escrever código; se for projeto novo sem preferência declarada, pergunte ou adote HTML5 + CSS Tokens / Tailwind limpo sem dependências desnecessárias.

---

## Fluxo Orquestrado em 5 Fases

### Fase 1 — Estratégia, CRO e Copywriting
- **Quando executar:** Landing pages, homepages, páginas de preço, formulários de captura e revisão de copy comercial.
- **Ação obrigatória:** Leia [references/01-cro-copywriting.md](references/01-cro-copywriting.md) agora.
- **Entregável da fase:**
  1. Diagnóstico do contexto (página nova, texto com voz existente ou edição pontual).
  2. Estrutura de seções orientada à conversão (Dobra Principal / Above the Fold, Prova Social, Dor/Solução, Como Funciona, Quebra de Objeções, Oferta e CTA).
  3. Rascunho de títulos, subtítulos, microcopy e CTAs específicos (sem emojis, símbolos decorativos ou travessões; sem inventar métricas, clientes ou prêmios; lacunas devem ser sinalizadas com `[NECESSÁRIO: dado real]`).

### Fase 2 — Revisão Anti-IA (Humanização)
- **Quando executar:** Imediatamente após a Fase 1 (ou ao revisar qualquer texto voltado ao usuário final).
- **Ação obrigatória:** Leia [references/02-humanizer-anti-ai.md](references/02-humanizer-anti-ai.md) agora.
- **Entregável da fase:**
  1. Varredura e eliminação de padrões estruturais de IA ("Não é X, é Y", listas negativas em trio, perguntas retóricas auto-respondidas, fechamentos dramáticos de uma linha, travessões excessivos, palavras-muleta infladas).
  2. Substituição de adjetivos genéricos ("robusto", "inovador", "revolucionário") por mecanismos concretos e linguagem do cliente.
  3. Texto final validado em voz ativa, ritmo variado e pronto para entrar na interface.

### Fase 3 — Design System, Dashboards, Cores, Tipografia e Código UI
- **Quando executar:** Criação ou refatoração de qualquer interface, landing page, dashboard ou componente.
- **Ação obrigatória:** Leia [references/03-design-ui-ux.md](references/03-design-ui-ux.md) agora.
- **Ação condicional:** Para dashboards e sistemas administrativos, leia [references/06-dashboard-patterns.md](references/06-dashboard-patterns.md). Para criar ou evoluir tokens e componentes reutilizáveis, leia [references/07-design-system.md](references/07-design-system.md). Quando um template existente puder acelerar o trabalho, leia [references/08-template-reuse.md](references/08-template-reuse.md) antes de escolhê-lo ou baixá-lo.
- **Entregável da fase:**
  1. Plano visual breve antes do código: tokens semânticos, tipografia intencional, hierarquia visual e conceito de layout responsivo (mobile-first). Use paletas como ponto de partida e valide os pares reais de contraste antes de declarar conformidade.
  2. Verificação contra clichês visuais de IA (proibido gradiente roxo padrão sem justificativa do briefing, cards repetidos sem hierarquia, emojis como ícones de UI, etiquetas ALL-CAPS decorativas em excesso).
  3. Implementação limpa com contraste WCAG AA (≥ 4.5:1 para texto normal; ≥ 3:1 para texto grande e componentes não textuais quando o critério aplicável exigir), foco de teclado visível, alvos de toque ≥ 44×44px, ícones SVG consistentes e suporte a `prefers-reduced-motion`.
  4. Para dashboards, documente usuários, tarefas, definição/origem dos KPIs, filtros, período, estados de dados e comportamento responsivo antes de implementar.
  5. Para design systems, entregue tokens e componentes somente na escala necessária ao produto, com estados, regras de uso e validações reproduzíveis.
  6. Reaproveite templates apenas após conferir stack, manutenção, dependências e licença; em projetos PHP ou HTML/CSS/JS, trate referências React/Next.js como inspiração visual e reimplemente no stack existente.

### Fase 4 — SEO Técnico, Semântica e Schema Markup
- **Quando executar:** Páginas públicas (completo) ou sistemas/dashboards (HTML semântico, acessibilidade de headings e controle de indexação).
- **Ação obrigatória:** Leia [references/04-seo-schema.md](references/04-seo-schema.md) agora.
- **Entregável da fase:**
  1. HTML5 semântico (`<header>`, `<nav>`, `<main>`, `<article>`, `<section>`, `<footer>`) e hierarquia estrita (`<h1>` único → `<h2>` → `<h3>`).
  2. Para páginas públicas: `<title>` (50–60 chars), `<meta name="description">` (150–160 chars), canonical, Open Graph / Twitter Cards, `alt` descritivo e otimização de Core Web Vitals (`width`/`height` ou `aspect-ratio`, `loading="lazy"` abaixo da dobra, `font-display: swap`).
  3. Para páginas públicas elegíveis: bloco `<script type="application/ld+json">` validado para tipos atualmente suportados (evitando recomendar `FAQPage` ou `HowTo` para rich results descontinuados).
  4. Para áreas autenticadas/internas: configure `noindex` quando apropriado para motores de busca. **Não use `noindex`, `robots.txt` ou rotas ocultas como controle de acesso.**

### Fase 5 — Auditoria Defensiva de Segurança (AppSec) e Caça a Bugs
- **Quando executar:** **SEMPRE** ao final da construção de qualquer código (Fases 1–4 ou 3–4) ou **diretamente** quando a tarefa for auditar segurança / corrigir bugs. Limite testes ativos a sistemas próprios ou explicitamente autorizados; use ambiente local/staging por padrão e evite ações destrutivas.
- **Ação obrigatória:** Leia [references/05-security-bughunter.md](references/05-security-bughunter.md) agora.
- **Entregável da fase:**
  1. Revisão dos riscos aplicáveis e de autenticação, sessão, autorização por objeto/tenant, privacidade e dependências. Para Next.js, verifique cada Server Action, Route Handler, Server Component e caminho de dados/cache, sem depender apenas de middleware ou da interface.
  2. Varredura obrigatória de segredos e vazamentos no frontend/repositório (chaves de API, tokens, `.env`, `.js.map` em produção).
  3. Validação de cabeçalhos de segurança HTTP e proteção de formulários/APIs conforme a arquitetura real; não aplique snippets sem revisar domínio, cookies, embeds e serviços de terceiros.
  4. Registre achados com evidência, impacto, gravidade, rota/método/ator, correção e teste de regressão. Mapeie requisitos aplicáveis para uma versão explícita do OWASP ASVS.
  5. Se houver bug reportado: execução do **Protocolo Estruturado de Depuração e Correção** (reproduzir → isolar causa raiz → corrigir na origem → checar regressões em rotas irmãs → validar).

---

## Portão Final de Entrega (Pre-Flight Check)

Antes de apresentar o resultado final ao usuário, confirme objetivamente:

- [ ] **Copy & Tom (se aplicável):** Proposta de valor clara em 5 segundos, CTA específico e zero clichês de IA.
- [ ] **Copy de Interface:** Sem emojis/símbolos decorativos ou travessões adicionados; rótulos descrevem ações reais e claims têm base nos dados fornecidos.
- [ ] **UI & Acessibilidade (se aplicável):** Contraste medido em cada par real (≥ 4.5:1 para texto normal; ≥ 3:1 para texto grande e componentes não textuais aplicáveis), foco visível e tokens CSS consistentes.
- [ ] **SEO & Semântica:** Um único `<h1>`, landmarks HTML5 corretos, dimensões explícitas em mídias (CLS < 0.1) e JSON-LD válido quando aplicável.
- [ ] **AppSec & Bugs:** Nenhum sink HTML ou query insegura sem tratamento apropriado; autorização e entrada validadas no servidor, zero segredos expostos no cliente e headers documentados/testados conforme o deployment.
- [ ] **Veracidade:** Nenhum dado, depoimento, teste ou comando não executado foi inventado no resultado.
