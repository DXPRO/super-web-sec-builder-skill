<div align="center">

<a href="#portugues-pt-br">
  <img src="./assets/readme-dashboard-preview.png" alt="Preview estático de um dashboard com visão geral das cinco fases, oito guias, módulos especializados e critérios de qualidade da skill" width="100%">
</a>

<br>
<br>

<p>
  <a href="#instalacao-rapida"><img src="https://img.shields.io/badge/Instalar_agora-npx_skills_add-22C55E?style=for-the-badge" alt="Instalar com npx skills add"></a>
  <a href="#por-dentro-das-5-fases"><img src="https://img.shields.io/badge/Arquitetura-5_Fases_Sob_Demanda-0369A1?style=for-the-badge" alt="Arquitetura em 5 Fases"></a>
  <a href="#english-en"><img src="https://img.shields.io/badge/Language-English_Version-1E293B?style=for-the-badge" alt="English Version"></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/License-MIT_%2B_Apache_2.0_%2B_CC_BY_4.0-475569?style=for-the-badge" alt="Licença"></a>
</p>

<p>
  <a href="#portugues-pt-br"><strong>Português (PT-BR)</strong></a> &nbsp;|&nbsp;
  <a href="#english-en"><strong>English (EN)</strong></a> &nbsp;|&nbsp;
  <a href="SKILL.md"><strong>Orquestrador (<code>SKILL.md</code>)</strong></a> &nbsp;|&nbsp;
  <a href="CREDITS.md"><strong>Créditos (5 Repositórios)</strong></a>
</p>

</div>

---

<a id="portugues-pt-br"></a>

## Painel de apresentação

O preview acima aplica os padrões de hierarquia, KPIs contextualizados, módulos sob demanda e portões de qualidade descritos nesta skill. A composição é estática; os números representam a estrutura documentada do repositório, não telemetria ou testes executados.

O **`super-web-sec-builder`** combina um orquestrador leve ([`SKILL.md`](SKILL.md)), cinco manuais centrais e três módulos especializados em `references/`. O agente carrega os guias necessários para a tarefa em vez de abrir tudo de uma vez.

<p align="center">
  <a href="SKILL.md"><strong>Orquestrador</strong></a> &nbsp;·&nbsp;
  <a href="references/06-dashboard-patterns.md"><strong>Dashboards</strong></a> &nbsp;·&nbsp;
  <a href="references/07-design-system.md"><strong>Design System</strong></a> &nbsp;·&nbsp;
  <a href="references/08-template-reuse.md"><strong>Reuso de templates</strong></a>
</p>

<p align="center"><sub><a href="assets/readme-dashboard-preview.html">Ver a fonte HTML do preview</a></sub></p>

---

<a id="instalacao-rapida"></a>

## Instale em 10 segundos

### Opção 1 — CLI universal (`skills.sh` / Antigravity / Claude Code / Cursor)
```bash
npx skills add DXPRO/super-web-sec-builder-skill
```

### Opção 2 — Pasta local do projeto no Antigravity
```bash
git clone https://github.com/DXPRO/super-web-sec-builder-skill.git .agent/skills/super-web-sec-builder
```

> Compatível com **HTML/CSS/JS puro, PHP, Tailwind CSS, React, Next.js e Vue**. O agente detecta o stack do seu projeto antes de propor código.

---

## Como funciona o Roteamento Inteligente

<p align="center">
  <img src="./assets/routing-flow.svg" alt="Fluxograma da Matriz de Roteamento por Tipo de Tarefa" width="100%">
</p>

Antes de abrir qualquer guia, o agente classifica o pedido para não desperdiçar janela de contexto:

| Tipo de Tarefa | Fases Executadas | O que é pulado |
|---|---|---|
| **Landing Page de Vendas / Produto** | `Fase 1 → 2 → 3 → 4 → 5` | Nada. Pipeline completo da oferta à segurança. |
| **Sistema Web / Dashboard / Design System / Componente** | `Fase 3 → 4 (semântica e acessibilidade) → 5` | Pula copywriting de vendas e Schema comercial. `noindex` reduz indexação, não controla acesso. |
| **Auditoria de Segurança ou Bug Fix** | `Fase 5` (direto) | Pula Fases 1 a 4 e vai direto para código e AppSec. |
| **Revisão de Copy / Artigo Público** | `Fase 1 → 2` (+ `Fase 4`) | Foca em conversão, remoção de clichês e meta tags. |

---

<a id="por-dentro-das-5-fases"></a>

## Por dentro das 5 fases (o que você recebe na entrega)

Clique em qualquer fase abaixo para inspecionar as regras exatas aplicadas ao seu projeto:

<details open>
<summary><strong>Fase 1 — Estratégia, CRO e Copywriting</strong> (<code>references/01-cro-copywriting.md</code>)</summary>

<br>

- **Diagnóstico em 3 cenários:** diferencia briefing do zero, texto com voz autoral já existente e edição pontual antes de alterar uma linha.
- **Regra dos 5 segundos na dobra principal:** H1 com promessa concreta, subheadline de contexto, CTA orientado ao ganho (*"Criar conta grátis"*, nunca *"Enviar"*) e microcopy redutora de atrito.
- **UI copy sem enfeites:** títulos, botões e mensagens não recebem emojis, setas decorativas ou travessões; rótulos descrevem a ação real.
- **Portão das 3 perguntas:** toda frase precisa ser visualizável, falseável por fatos e incapaz de servir intacta no site do concorrente.
- **Proibição de prova social inventada:** lacunas reais são sinalizadas com `[NECESSÁRIO: dado real]` em vez de números fictícios.

</details>

<details>
<summary><strong>Fase 2 — Revisão Anti-IA (Humanização)</strong> (<code>references/02-humanizer-anti-ai.md</code>)</summary>

<br>

- **Corte imediato de estruturas de LLM:** remove *"Não é X, é Y"*, listas negativas em trio (*"Sem X, sem Y, sem Z"*), perguntas auto-respondidas (*"O resultado?..."*), fechamentos de uma linha e pontuação estilística com travessões.
- **Varredura obrigatória da UI:** sem emojis ou setas decorativas em textos de interface; sem travessão ou meia-risca na copy nova.
- **Substituição por mecanismo real:** troca adjetivos vazios (*robusto, inovador, disruptivo, contínuo*) por tempo, ação e dado concreto.
- **Ritmo natural:** varia o tamanho das seções e frases em voz ativa.

</details>

<details>
<summary><strong>Fase 3 — Design System, Cores, Tipografia e UI</strong> (<code>references/03-design-ui-ux.md</code>)</summary>

<br>

- **Regra das Duas Passagens:** o agente cria um plano visual (paleta + tipografia + layout) e executa uma autocrítica antes de escrever HTML/CSS.
- **Combate a visuais genéricos:** proíbe gradiente roxo padrão sem motivo no briefing, kit idêntico de cards SaaS, eyebrow `ALL-CAPS` em todo título e uso de emojis como ícones.
- **Paletas de partida e tokens:** 13 combinações iniciais por nicho, tokens CSS `:root` e 10 pares do Google Fonts. Cada par real de foreground/background deve ser medido antes de declarar conformidade WCAG.
- **Dashboards e design systems:** padrões de KPIs, filtros, tabelas, gráficos, estados de dados e responsividade em [`06-dashboard-patterns.md`](references/06-dashboard-patterns.md); tokens, componentes e governança em [`07-design-system.md`](references/07-design-system.md).
- **Reaproveitamento de templates:** [`08-template-reuse.md`](references/08-template-reuse.md) cobre pesquisa, compatibilidade, dependências, licença e adaptação de inspiração Next.js/React para PHP ou HTML/CSS/JS.
- **Acessibilidade e toque:** texto normal `≥ 4.5:1`, texto grande `≥ 3:1`, foco visível, formulários com `<label>` real e respeito a `prefers-reduced-motion`.

</details>

<details>
<summary><strong>Fase 4 — SEO Técnico, Semântica e Schema Markup</strong> (<code>references/04-seo-schema.md</code>)</summary>

<br>

- **HTML5 semântico estrito:** `<header>`, `<nav>`, `<main>`, `<section>`, `<article>`, `<footer>` e exatamente um `<h1>` por página sem pular níveis.
- **Metadados e Core Web Vitals:** `<title>` (50–60 chars), `<meta description>`, canonical, Open Graph, `fetchpriority="high"` na imagem do hero, `width`/`height` reservados (`CLS < 0,1`) e `noindex` em painéis autenticados quando apropriado. `noindex` não substitui autenticação/autorização.
- **JSON-LD atualizado:** usa `@graph` com `Organization`, `SoftwareApplication`, `Product`, `Article`, `LocalBusiness` e `BreadcrumbList`, alertando sobre recursos aposentados no Google (`FAQPage`, `HowTo` e `SearchAction`).

</details>

<details>
<summary><strong>Fase 5 — Auditoria Defensiva (AppSec) e Caça a Bugs</strong> (<code>references/05-security-bughunter.md</code>)</summary>

<br>

- **Blindagem contra falhas web críticas:** XSS (DOM, SVG, `innerHTML`), SQLi/NoSQLi, CSRF (inclusive `text/plain` em APIs JSON), IDOR/BOLA/BFLA com escopo de `userId`/`tenantId`, SSRF (bloqueio de `169.254.169.254` e redirecionamentos), Open Redirect, Upload (magic bytes e Zip Slip), CORS e `postMessage`.
- **Varredura de segredos e build:** checagem regex contra chaves AWS, Stripe, Anthropic/OpenAI, GitHub PATs e bloqueio de `.js.map` e `.env` em produção.
- **Verificação de segurança:** inclui autenticação, sessão, autorização, privacidade, dependências, escopo de testes, resultados positivos/negativos e referência versionada ao OWASP ASVS. Cabeçalhos HTTP devem ser adaptados e testados para o deployment real.
- **Protocolo estruturado de depuração:** reprodução mínima, checagem da *Layer Ordering Trap* (erro 400 de parser vs auth) e busca de regressões em rotas irmãs (`/v1` vs `/v2`, outros verbos HTTP).

</details>

---

## Exemplos Prontos para Testar Agora

<table>
  <thead>
    <tr>
      <th>Objetivo</th>
      <th>Prompt de Exemplo</th>
      <th>Caminho Executado</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><strong>Landing Page</strong></td>
      <td><em>"Crie uma landing page de vendas para um SaaS de controle financeiro para clínicas em HTML, CSS e JS puro usando a skill <code>super-web-sec-builder</code>."</em></td>
      <td><code>F1 → F2 → F3 → F4 → F5</code></td>
    </tr>
    <tr>
      <td><strong>Dashboard PHP (teste dos módulos 06–08)</strong></td>
      <td><em>"Crie um dashboard responsivo de pedidos em PHP com HTML/CSS/JS puro, usando Materio apenas como referência visual. Inclua KPIs definidos, filtros, tabela paginada, estados de carregamento/vazio/erro, versão mobile e autorização no servidor. Identifique dados fictícios como demonstração."</em></td>
      <td><code>F3 → F4 → F5</code></td>
    </tr>
    <tr>
      <td><strong>Auditoria / Bug Fix</strong></td>
      <td><em>"Use a Fase 5 da skill <code>super-web-sec-builder</code> para revisar minhas rotas de API contra IDOR, SQLi e exposição de segredos."</em></td>
      <td><code>Fase 5 (direto)</code></td>
    </tr>
  </tbody>
</table>

---

## Perguntas Frequentes (FAQ)

<details>
<summary><strong>Esta skill funciona sem Python ou ferramentas externas?</strong></summary>
<p>Sim. A skill tem 5 manuais centrais e 3 módulos especializados em Markdown em <code>references/</code>. Não há dependência de scripts externos; as combinações de cores são pontos de partida e precisam de medição de contraste no contexto real.</p>
</details>

<details>
<summary><strong>Ela funciona apenas com React ou Tailwind?</strong></summary>
<p>Não. Todas as regras usam HTML semântico, CSS Custom Properties (<code>:root</code>) e boas práticas universais de backend/frontend, funcionando igualmente em HTML/CSS/JS puro, PHP, Laravel, Next.js, Vue ou Svelte.</p>
</details>

<details>
<summary><strong>Os módulos ofensivos do Claude-BugHunter foram incluídos?</strong></summary>
<p>Não. Módulos de OSINT de pessoas, pipelines de bug bounty (HackerOne/Bugcrowd) e ataque a infraestrutura corporativa foram descartados. Apenas padrões defensivos de revisão de código próprio, detecção de vazamento de segredos e correção de bugs foram adaptados para a Fase 5.</p>
</details>

---

<a id="english-en"></a>

## English Version (`EN`)

A single, framework-agnostic **Agent Skill** built with **Progressive Disclosure** so coding agents ship fast, accessible, human-sounding, and security-hardened web pages and applications without bloating the context window.

### Quick Install

```bash
# Universal skills CLI (Antigravity, Claude Code, Cursor, Codex)
npx skills add DXPRO/super-web-sec-builder-skill

# Or clone directly into Antigravity's workspace skills directory
git clone https://github.com/DXPRO/super-web-sec-builder-skill.git .agent/skills/super-web-sec-builder
```

### Architecture & Smart Routing

[`SKILL.md`](SKILL.md) is a concise orchestrator that routes each request and loads the matching guide in `references/` only when that phase runs. Five core guides cover the phases; three optional modules add dashboard, design-system, and template-reuse workflows:

| Task Type | Executed Phases | What Gets Skipped |
|---|---|---|
| **Sales / Product Landing Page** | `Phase 1 → 2 → 3 → 4 → 5` | Nothing — full pipeline from offer clarity to AppSec audit. |
| **Web App / Dashboard / Design System / UI Component** | `Phase 3 → 4 (semantics and accessibility) → 5` | Skips marketing copywriting and commercial Schema. `noindex` does not enforce access control. |
| **Security Audit or Bug Fix** | `Phase 5` (direct) | Skips Phases 1–4 and jumps straight to code hardening and root-cause debugging. |
| **Copy / Article Review** | `Phase 1 → 2` (+ `Phase 4` if public) | Focuses on conversion structure, AI-tell removal, and metadata. |

### What Each Phase Delivers

1. **Phase 1 — Strategy, CRO & Copywriting** ([`references/01-cro-copywriting.md`](references/01-cro-copywriting.md)): Situation diagnosis, 5-second above-the-fold clarity, specific and truthful CTAs, and a strict UI-copy rule against emojis, decorative arrows, and dash punctuation.
2. **Phase 2 — Anti-AI Humanizer Review** ([`references/02-humanizer-anti-ai.md`](references/02-humanizer-anti-ai.md)): Objective checks for LLM habits, including staged contrasts, forced triads, self-answered questions, stylistic em/en dashes, decorative emoji, and empty hype.
3. **Phase 3 — Design System, Dashboards & UI** ([`references/03-design-ui-ux.md`](references/03-design-ui-ux.md)): Two-pass visual planning, anti-slop rules, starter color palettes requiring pair-by-pair contrast checks, and accessible interaction/layout rules. Optional guides: dashboards ([`06-dashboard-patterns.md`](references/06-dashboard-patterns.md)), design systems ([`07-design-system.md`](references/07-design-system.md)), and template reuse ([`08-template-reuse.md`](references/08-template-reuse.md)).
4. **Phase 4 — Technical SEO & Schema Markup** ([`references/04-seo-schema.md`](references/04-seo-schema.md)): Semantic HTML5 landmarks, single `<h1>` hierarchy, Core Web Vitals (`LCP`, `INP`, `CLS`), and up-to-date JSON-LD (`@graph`) avoiding retired Google rich-result types.
5. **Phase 5 — Defensive AppSec & Bug Hunting** ([`references/05-security-bughunter.md`](references/05-security-bughunter.md)): Risk review, auth/session/authorization, dependency and secret checks, scoped testing, ASVS-based verification, framework-specific notes, and structured root-cause debugging.

---

<div align="center">

### Pronto para usar no próximo projeto?

```bash
npx skills add DXPRO/super-web-sec-builder-skill
```

[Ver Orquestrador (`SKILL.md`)](SKILL.md) &nbsp;•&nbsp; [Atribuições Originais (`CREDITS.md`)](CREDITS.md) &nbsp;•&nbsp; [Licenças (`LICENSE`)](LICENSE)

</div>
