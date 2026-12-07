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

## Matriz de Roteamento por Tipo de Tarefa

Classifique a solicitação do usuário **antes de ler qualquer referência** para economizar contexto e evitar etapas irrelevantes:

| Tipo de Tarefa | Fluxo de Fases | O que Pular e Por quê |
|---|---|---|
| **Landing Page de Vendas / Institucional / Produto** | `Fase 1 → Fase 2 → Fase 3 → Fase 4 → Fase 5` | Executa o pipeline completo: conversão, humanização, UI/UX, SEO/Schema e blindagem. |
| **Sistema Web / Dashboard / App / Componente de UI** | `Fase 3 → Fase 4 (apenas semântica) → Fase 5 (rigorosa)` | Pula Fases 1 e 2 (não há copy de marketing longo) e parte de Fase 4 (foco em HTML semântico e `noindex` se privado). |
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
  3. Rascunho de títulos, subtítulos, microcopy e CTAs específicos (sem inventar métricas, clientes ou prêmios inexistentes; lacunas devem ser sinalizadas com `[NECESSÁRIO: dado real]`).

### Fase 2 — Revisão Anti-IA (Humanização)
- **Quando executar:** Imediatamente após a Fase 1 (ou ao revisar qualquer texto voltado ao usuário final).
- **Ação obrigatória:** Leia [references/02-humanizer-anti-ai.md](references/02-humanizer-anti-ai.md) agora.
- **Entregável da fase:**
  1. Varredura e eliminação de padrões estruturais de IA ("Não é X, é Y", listas negativas em trio, perguntas retóricas auto-respondidas, fechamentos dramáticos de uma linha, travessões excessivos, palavras-muleta infladas).
  2. Substituição de adjetivos genéricos ("robusto", "inovador", "revolucionário") por mecanismos concretos e linguagem do cliente.
  3. Texto final validado em voz ativa, ritmo variado e pronto para entrar na interface.

### Fase 3 — Design System, Cores, Tipografia e Código UI
- **Quando executar:** Criação ou refatoração de qualquer interface, landing page, dashboard ou componente.
- **Ação obrigatória:** Leia [references/03-design-ui-ux.md](references/03-design-ui-ux.md) agora.
- **Entregável da fase:**
  1. Plano visual breve antes do código: paleta semântica por nicho (4 a 6 hex + tokens CSS `:root`), par tipográfico intencional e conceito de layout responsivo (mobile-first).
  2. Verificação contra clichês visuais de IA (proibido gradiente roxo padrão sem justificativa do briefing, cards repetidos sem hierarquia, emojis como ícones de UI, etiquetas ALL-CAPS decorativas em excesso).
  3. Implementação limpa com contraste WCAG AA (≥ 4.5:1 texto normal, ≥ 3:1 texto grande/UI), foco de teclado visível, alvos de toque ≥ 44×44px, ícones SVG consistentes e suporte a `prefers-reduced-motion`.

### Fase 4 — SEO Técnico, Semântica e Schema Markup
- **Quando executar:** Páginas públicas (completo) ou sistemas/dashboards (apenas HTML semântico, acessibilidade de headings e controle de indexação).
- **Ação obrigatória:** Leia [references/04-seo-schema.md](references/04-seo-schema.md) agora.
- **Entregável da fase:**
  1. HTML5 semântico (`<header>`, `<nav>`, `<main>`, `<article>`, `<section>`, `<footer>`) e hierarquia estrita (`<h1>` único → `<h2>` → `<h3>`).
  2. Para páginas públicas: `<title>` (50–60 chars), `<meta name="description">` (150–160 chars), canonical, Open Graph / Twitter Cards, `alt` descritivo e otimização de Core Web Vitals (`width`/`height` ou `aspect-ratio`, `loading="lazy"` abaixo da dobra, `font-display: swap`).
  3. Para páginas públicas elegíveis: bloco `<script type="application/ld+json">` validado para tipos atualmente suportados (evitando recomendar `FAQPage` ou `HowTo` para rich results descontinuados).
  4. Para áreas autenticadas/internas: `<meta name="robots" content="noindex, nofollow">` quando apropriado.

### Fase 5 — Auditoria Defensiva de Segurança (AppSec) e Caça a Bugs
- **Quando executar:** **SEMPRE** ao final da construção de qualquer código (Fases 1–4 ou 3–4) ou **diretamente** quando a tarefa for auditar segurança / corrigir bugs.
- **Ação obrigatória:** Leia [references/05-security-bughunter.md](references/05-security-bughunter.md) agora.
- **Entregável da fase:**
  1. Revisão ativa contra vulnerabilidades web críticas: XSS (Reflected, Stored, DOM, SVG), SQLi/NoSQLi, CSRF (incluindo JSON via `text/plain` e `SameSite`), SSRF, IDOR/BOLA/BFLA, Open Redirect, Upload inseguro e CORS/`postMessage`.
  2. Varredura obrigatória de segredos e vazamentos no frontend/repositório (chaves de API, tokens, `.env`, `.js.map` em produção).
  3. Validação de cabeçalhos de segurança HTTP e proteção de formulários/APIs.
  4. Se houver bug reportado: execução do **Protocolo Estruturado de Depuração e Correção** (reproduzir → isolar causa raiz → corrigir na origem → checar regressões em rotas irmãs → validar).

---

## Portão Final de Entrega (Pre-Flight Check)

Antes de apresentar o resultado final ao usuário, confirme objetivamente:

- [ ] **Copy & Tom (se aplicável):** Proposta de valor clara em 5 segundos, CTA específico e zero clichês de IA.
- [ ] **UI & Acessibilidade (se aplicável):** Contraste ≥ 4.5:1, sem scroll horizontal em mobile (375px), foco visível e tokens CSS consistentes.
- [ ] **SEO & Semântica:** Um único `<h1>`, landmarks HTML5 corretos, dimensões explícitas em mídias (CLS < 0.1) e JSON-LD válido quando aplicável.
- [ ] **AppSec & Bugs:** Zero `innerHTML`/interpolação SQL insegura, validação server-side de autorização e entrada, zero segredos expostos no client-side, headers recomendados documentados ou aplicados.
- [ ] **Veracidade:** Nenhum dado, depoimento, teste ou comando não executado foi inventado no resultado.
