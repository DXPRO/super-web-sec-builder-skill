# Fase 3 — Design System, Cores, Tipografia e Código UI

> Fusão operacional das diretrizes de direção estética intencional (`frontend-design`) com tokens, paletas por nicho, tipografia e acessibilidade WCAG (`ui-ux-pro-max`).

---

## 1. Regra das Duas Passagens (Obrigatória Antes do Código)

Nunca comece escrevendo HTML/CSS direto. Faça primeiro um **Plano Visual Compacto** (4 a 8 linhas internas ou no raciocínio) ancorado no assunto real do produto:

1. **Paleta (4–6 hex nominais):** Fundo, superfície/card, texto principal, texto secundário, cor primária e acento de CTA.
2. **Tipografia (1 ou 2 famílias):** Fonte de destaque/título + fonte de corpo (+ mono apenas se houver dados/código).
3. **Conceito de Layout:** Alinhamento dominante (esquerda para leitura/SaaS, assimétrico/editorial, ou grid denso para dashboards) e foco visual único da dobra principal.
4. **Auto-crítica anti-genérico:** Pergunte: *"Este plano sairia igual para qualquer outro pedido?"* Se sim, troque a parte genérica antes de codar.

### Clichês Visuais de IA Proibidos (a menos que o briefing peça expressamente)
- **Gradientes roxo/indigo padrão** (`#6366F1 → #8B5CF6` ou fundo escuro com glow roxo genérico) aplicados por reflexo em SaaS ou IA que não têm essa identidade.
- **Paleta "creme + terracota" (`#F4F1EA` + `#D97757`)** usada por padrão em qualquer página editorial.
- **Kit SaaS de cards idênticos:** todo conteúdo picotado em caixas iguais com o mesmo `border-radius`, a mesma sombra cinza suave `rgba(0,0,0,.1)` e ícones em caixinhas coloridas repetidas.
- **Cromo de template automático:** eyebrow em `ALL-CAPS` com tracking largo acima de *todo* título, meta strings separadas por `·`, marcadores numéricos `01 / 02 / 03` em itens que não são sequência real, ou `→` colado em todo botão.
- **Animações genéricas:** *fade-and-slide-up* em toda seção no scroll. Prefira um único momento coreografado na carga ou micro-interações que respondem à ação do usuário (`hover`, `focus`, `expanded`).
- **Emojis como ícones de UI:** Nunca use 🚀 ⚙️ 📊 como ícones estruturais. Use ícones vetoriais SVG consistentes (ex.: Lucide, Heroicons, Phosphor) com `width`/`height` explícitos e `aria-hidden="true"` quando decorativos.

---

## 2. Paletas de Partida por Nicho

Use variáveis CSS (`:root`) para desacoplar o design do framework (funciona em CSS puro, PHP, Tailwind v4 `@theme`, React, etc.). Contraste mínimo obrigatório: **4.5:1** para texto normal, **3:1** para texto grande (≥18pt/24px ou ≥14pt negrito) e bordas/ícones funcionais.

| Nicho / Domínio | Primária | Texto s/ Primária | Acento (CTA) | Fundo | Superfície (Card) | Texto Principal | Texto Muted | Borda |
|---|---|---|---|---|---|---|---|---|
| **SaaS B2B / Corporativo** | `#0F172A` | `#FFFFFF` | `#0369A1` | `#F8FAFC` | `#FFFFFF` | `#020617` | `#475569` | `#E2E8F0` |
| **SaaS Produto / Geral** | `#2563EB` | `#FFFFFF` | `#EA580C` | `#F8FAFC` | `#FFFFFF` | `#1E293B` | `#475569` | `#E2E8F0` |
| **Fintech / Financeiro (Dark)** | `#0F172A` | `#FFFFFF` | `#22C55E` | `#020617` | `#0E1223` | `#F8FAFC` | `#94A3B8` | `#334155` |
| **Fintech / Banco (Light)** | `#1E3A8A` | `#FFFFFF` | `#B45309` | `#F8FAFC` | `#FFFFFF` | `#0F172A` | `#475569` | `#CBD5E1` |
| **Analytics / Dashboard** | `#1E40AF` | `#FFFFFF` | `#D97706` | `#F8FAFC` | `#FFFFFF` | `#1E293B` | `#475569` | `#DBEAFE` |
| **DevTools / API / CLI (Dark)** | `#1E293B` | `#FFFFFF` | `#22C55E` | `#0F172A` | `#1B2336` | `#F8FAFC` | `#94A3B8` | `#475569` |
| **Saúde / Clínica / Telemedicina** | `#0891B2` | `#000000` | `#059669` | `#F0FDFA` | `#FFFFFF` | `#134E4A` | `#475569` | `#CCFBF1` |
| **E-commerce (Conversão)** | `#059669` | `#000000` | `#EA580C` | `#ECFDF5` | `#FFFFFF` | `#064E3B` | `#475569` | `#A7F3D0` |
| **Luxo / Editorial / Arquitetura** | `#1C1917` | `#FFFFFF` | `#A16207` | `#FAFAF9` | `#FFFFFF` | `#0C0A09` | `#475569` | `#D6D3D1` |
| **Educação / LMS / Cursos** | `#0D9488` | `#000000` | `#EA580C` | `#F0FDFA` | `#FFFFFF` | `#134E4A` | `#475569` | `#99F6E4` |
| **Imobiliário / Serviços Locais** | `#0F766E` | `#FFFFFF` | `#0369A1` | `#F0FDFA` | `#FFFFFF` | `#134E4A` | `#475569` | `#99F6E4` |
| **Jurídico / Governamental** | `#1E3A8A` | `#FFFFFF` | `#B45309` | `#F8FAFC` | `#FFFFFF` | `#0F172A` | `#475569` | `#CBD5E1` |
| **Gastronomia / Restaurante** | `#92400E` | `#FFFFFF` | `#DC2626` | `#FFFBEB` | `#FFFFFF` | `#450A0A` | `#475569` | `#FDE68A` |

> **As combinações abaixo são sementes de design, não paletas automaticamente conformes.** Valide o par real entre cada foreground e background em estados normal, hover, focus, pressed e disabled, nos temas claro/escuro. Ex.: branco em `#EA580C` tem contraste 3.56:1; branco em `#D97706`, 3.19:1; ambos ficam abaixo de 4.5:1 para texto normal. Escolha a cor de texto adequada ou altere o fundo antes de aprovar o par.
>
> **Cor semântica de erro/perigo padrão:** `#DC2626` (light) / `#EF4444` (dark). Nunca transmita erro, sucesso ou status **apenas pela cor** — combine ícone/texto ou label explícito. Calcule contraste para os pares concretos; não infira conformidade pelo nome da paleta.

Limiares de referência da [WCAG 2.2, critério 1.4.3](https://www.w3.org/WAI/WCAG22/Understanding/contrast-minimum.html): **4.5:1** para texto normal e **3:1** para texto grande. O limiar menor aplica-se somente quando a definição de texto grande é atendida. Para gráficos, controles, foco e componentes não textuais, aplique o critério WCAG pertinente em vez de reutilizar automaticamente o limiar de texto.

### Template Universal de Tokens CSS (Agnóstico de Framework)
```css
:root {
  --color-bg: #F8FAFC;
  --color-surface: #FFFFFF;
  --color-text: #0F172A;
  --color-text-muted: #475569;
  --color-primary: #0F172A;
  --color-on-primary: #FFFFFF;
  --color-accent: #0369A1;
  --color-on-accent: #FFFFFF;
  --color-border: #E2E8F0;
  --color-danger: #DC2626;
  --font-heading: 'Space Grotesk', system-ui, sans-serif;
  --font-body: 'DM Sans', system-ui, sans-serif;
  --radius-sm: 0.375rem;
  --radius-md: 0.75rem;
  --space-section: clamp(3.5rem, 6vw, 6rem);
}
```

---

## 3. Pares Tipográficos Curados (Google Fonts)

Escolha **no máximo 2 famílias** (ou 1 família com variação intencional de pesos). Mantenha linhas de leitura entre **55 e 75 caracteres** (`max-width: 68ch`), corpo mínimo **16px** (evita zoom automático no iOS) e `line-height` de **1.5 a 1.7** no corpo (1.05–1.2 em títulos).

| Estilo / Nicho | Título (Heading) | Corpo (Body) | Uso Recomendado |
|---|---|---|---|
| **Tech / SaaS Moderno** | `Space Grotesk` (500–700) | `DM Sans` (400–500) | Startups, ferramentas SaaS, IA aplicada |
| **SaaS Amigável / Produto** | `Plus Jakarta Sans` (600–700) | `Plus Jakarta Sans` (400–500) | Web apps, dashboards B2B, produtividade |
| **Corporativo / Acessível** | `Lexend` (500–700) | `Source Sans 3` (400–600) | Governo, saúde, finanças, leitura crítica |
| **Financeiro / Dados** | `IBM Plex Sans` (500–700) | `IBM Plex Sans` (400–500) | Bancos, ERPs, painéis com tabelas numéricas |
| **Editorial / Luxo** | `Playfair Display` (500–700) | `Inter` ou `Source Serif 4` | Marcas premium, arquitetura, revistas |
| **Jurídico / Institucional** | `EB Garamond` (500–700) | `Lato` (400–700) | Escritórios, consultorias, contratos |
| **Developer / Técnico** | `JetBrains Mono` (500–600) | `IBM Plex Sans` (400–500) | Docs técnicas, APIs, segurança, CLI |
| **E-commerce / Varejo** | `Outfit` (500–700) | `Work Sans` (400–500) | Lojas modernas, landing pages de produto |
| **Saúde / Bem-estar** | `Lora` (500–700) | `Raleway` ou `Figtree` | Clínicas, psicologia, bem-estar |
| **Máxima Legibilidade (WCAG)** | `Atkinson Hyperlegible` | `Atkinson Hyperlegible` | Acessibilidade prioritária, baixa visão |

> Use `font-variant-numeric: tabular-nums` em preços, métricas, tabelas e contadores para impedir saltos visuais ao atualizar números.

Para dashboards, leia também [Padrões de UX para dashboards](06-dashboard-patterns.md). Para tokens, temas e componentes compartilhados, leia [Construção de design systems](07-design-system.md). Para avaliar ou adaptar starters externos, leia [Descoberta e reutilização de templates](08-template-reuse.md).

---

## 4. Regras Prioritárias de UI/UX e Responsividade

1. **Acessibilidade (Crítico):**
   - Foco de teclado sempre visível (`:focus-visible { outline: 2px solid var(--color-accent); outline-offset: 2px; }`). Nunca remova `outline` sem substituto visível.
   - Botões só de ícone exigem `aria-label` claro. Links de "Pular para o conteúdo principal" (`skip-link`) em páginas com navegação longa.
   - Modais devem capturar foco (`Tab` preso dentro), fechar com `Escape` e devolver o foco ao gatilho ao fechar.
2. **Toque e Interação (Crítico):**
   - Alvo clicável mínimo **44×44px** em mobile (e nunca abaixo de 24×24px no desktop). Espaçamento mínimo de **8px** entre alvos adjacentes.
   - Nunca dependa apenas de `:hover` para exibir ações ou informações críticas (toque não tem hover).
   - Botões assíncronos devem mostrar estado de carregamento (`disabled` + `aria-busy="true"` apenas durante a requisição em curso — nunca desabilite o botão de submit antes do clique só por validação).
3. **Layout Responsivo (Alto):**
   - Mobile-first (`375px` → `768px` → `1024px` → `1440px`). **Zero scroll horizontal** no viewport.
   - Prefira `min-height: 100dvh` em vez de `100vh` em mobile.
   - Em flex/grid com URLs ou textos imprevisíveis, aplique `min-width: 0` no filho flexível e `overflow-wrap: anywhere` para não quebrar o layout.
   - Dashboards densos (≥1024px): use sidebar lateral + área principal fluida; em telas pequenas, colapse em gaveta ou navegação inferior (máx. 5 itens).
4. **Formulários (Alto):**
   - Todo `<input>` precisa de `<label for="...">` visível (placeholder nunca substitui label).
   - Use `type="email"`, `type="tel"`, `autocomplete="..."` apropriados. Nunca bloqueie colar (`paste`) em senhas ou códigos OTP.
   - Valide no `blur` ou no submit; nunca antes do usuário terminar de digitar. Exiba erro específico abaixo do campo conectado via `aria-describedby` e limpe o erro assim que corrigido.
5. **Performance Visual e Movimento (Alto):**
   - Anime apenas `transform` e `opacity` (nunca `width`, `height`, `top`, `left`).
   - Inclua sempre `@media (prefers-reduced-motion: reduce)` desabilitando animações decorativas, parallax e auto-rotação.
   - Reserve espaço para imagens/vídeos (`width`, `height` ou `aspect-ratio`) para zerar CLS.
