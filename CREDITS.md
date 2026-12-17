# Créditos e Atribuições / Credits & Attribution

Esta skill unificada sintetiza, adapta e reconcilia conceitos de cinco projetos open-source de referência, respeitando integralmente suas respectivas licenças e escopos:

---

## 1. Anthropic Skills (`frontend-design`)
- **Repositório:** [https://github.com/anthropics/skills](https://github.com/anthropics/skills)
- **Módulo utilizado:** `skills/frontend-design`
- **Licença original:** Apache License 2.0
- **Contribuição nesta skill:** Direção estética intencional, processo em duas passagens (plano visual + auto-crítica), combate a padrões genéricos de interfaces geradas por IA e princípios de clareza textual em UI (integrados em `references/03-design-ui-ux.md` e `references/01-cro-copywriting.md`).

## 2. UI/UX Pro Max Skill
- **Repositório:** [https://github.com/nextlevelbuilder/ui-ux-pro-max-skill](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill)
- **Copyright:** Copyright (c) 2024 Next Level Builder
- **Licença original:** MIT License
- **Contribuição nesta skill:** Paletas semânticas de partida por nicho, pares tipográficos do Google Fonts, prioridades de acessibilidade, alvos de toque, responsividade e performance de renderização (destilados em `references/03-design-ui-ux.md`; valide cada par real de contraste no projeto que os utilizar).

## 3. Marketing Skills (`cro`, `copywriting`, `seo-audit`, `schema`)
- **Repositório:** [https://github.com/coreyhaines31/marketingskills](https://github.com/coreyhaines31/marketingskills)
- **Módulos utilizados:** `skills/cro` (antigo `page-cro`), `skills/copywriting`, `skills/seo-audit` e `skills/schema` (antigo `schema-markup`)
- **Copyright:** Copyright (c) 2025 Corey Haines
- **Licença original:** MIT License
- **Contribuição nesta skill:** Diagnóstico inicial de copywriting, estrutura de conversão de landing pages, otimização de formulários, auditoria técnica de SEO, Core Web Vitals e orientações atualizadas sobre JSON-LD e elegibilidade de rich results no Google (integrados em `references/01-cro-copywriting.md` e `references/04-seo-schema.md`).

## 4. Humanizer
- **Repositório:** [https://github.com/blader/humanizer](https://github.com/blader/humanizer)
- **Copyright:** Copyright (c) 2025 Siqi Chen
- **Licença original:** MIT License
- **Contribuição nesta skill:** Taxonomia objetiva de padrões estruturais de escrita gerada por IA (contrastes encenados, fechamentos de uma linha, tríades forçadas, travessões em excesso, vocabulário inflado e linguagem promocional vazia), adaptada para o português e para copy de interfaces em `references/02-humanizer-anti-ai.md`.

## 5. Claude-BugHunter
- **Repositório:** [https://github.com/elementalsouls/Claude-BugHunter](https://github.com/elementalsouls/Claude-BugHunter)
- **Copyright:** Copyright (c) 2026 Sachin Sharma
- **Licença original:** Dual-licensed — código sob MIT License e conteúdo/documentação de skills sob Creative Commons Attribution 4.0 International (CC BY 4.0).
- **Módulos utilizados (apenas AppSec defensivo e engenharia de bugs):** Conceitos extraídos de `hunt-xss`, `hunt-sqli`, `hunt-csrf`, `hunt-ssrf`, `hunt-idor`, `hunt-open-redirect`, `hunt-file-upload`, `hunt-source-leak`, `hunt-spa-api`, `hunt-dom`, `hunt-cors`, `regression-hunting`, `triage-validation` (layer-ordering trap) e catálogo de padrões de segredos (`secret-patterns.md`).
- **Módulos descartados intencionalmente:** Reconhecimento externo ofensivo, OSINT de pessoas, pipelines de submissão em plataformas de bug bounty (HackerOne/Bugcrowd) e exploração de infraestrutura corporativa/AD.
- **Contribuição nesta skill:** Tradução das classes reais de vulnerabilidades web, varredura de segredos/source maps e validação de ordenação de camadas para um checklist puramente defensivo de código próprio e depuração estruturada em `references/05-security-bughunter.md`.

## Referência opcional de template (não incorporada como código)

- **Repositório:** [https://github.com/themeselection/materio-mui-nextjs-admin-template-free](https://github.com/themeselection/materio-mui-nextjs-admin-template-free)
- **Uso nesta skill:** Referência opcional para estudar padrões de dashboard Next.js/React/MUI e orientar avaliação de templates em `references/08-template-reuse.md`. Nenhum código, asset ou componente do template foi copiado para esta skill.
- **Licença e atribuição upstream:** O README do projeto informa MIT e pede atribuição à ThemeSelection no rodapé de aplicações que reutilizem o material. Se um projeto consumidor copiar código/assets, mantenha o aviso de licença e siga a atribuição do upstream.

---

## Nota sobre Adaptações / Modifications Notice

Todo o material foi reorganizado, traduzido para o português do Brasil (com documentação bilíngue no README), deduplicado e adaptado para operar sob uma arquitetura unificada de **Progressive Disclosure** agnóstica de framework.
