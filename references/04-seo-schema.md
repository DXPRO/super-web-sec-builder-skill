# Fase 4 — SEO Técnico, Semântica e Schema Markup

> Destilação prática de `seo-audit` e `schema`.
> **Escopo por roteamento:** Em **landing pages e sites públicos**, aplique todas as seções abaixo. Em **sistemas autenticados, dashboards internos ou componentes isolados**, aplique apenas a Seção 1 (HTML5 semântico e hierarquia de headings) e marque áreas privadas com `noindex`.

---

## 1. HTML5 Semântico e Estrutura de Headings

- **Landmarks obrigatórios:** Envolva a página em regiões claras: `<header>`, `<nav aria-label="Principal">`, `<main id="conteudo">`, `<section>`, `<article>` (conteúdo independente) e `<footer>`. Evite "sopa de `<div>`".
- **Hierarquia estrita de títulos:**
  - **Exatamente um `<h1>` por página**, alinhado ao `<title>` e contendo a proposta/tema principal.
  - Nunca pule níveis (`<h1>` → `<h3>` sem `<h2>`).
  - Nunca use tags `<h1>–<h6>` apenas para aumentar tamanho de texto; use classes CSS para estética e tags de heading apenas para estrutura do documento.
- **Imagens e links:**
  - Todo `<img>` informativo deve ter `alt` descritivo e conciso; imagens puramente decorativas usam `alt=""`.
  - Links devem ter texto âncora descritivo (evite *"clique aqui"*).

---

## 2. Meta Tags Essenciais, Canonical e Open Graph

Inclua no `<head>` de toda página pública:

```html
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>[Termo Principal] + [Benefício ou Diferencial] | [Marca]</title>
<meta name="description" content="Descrição única de 140 a 160 caracteres com benefício claro e chamada para ação.">
<link rel="canonical" href="https://seudominio.com/caminho-canonico">

<!-- Open Graph / Social -->
<meta property="og:type" content="website">
<meta property="og:title" content="Título direto para compartilhamento">
<meta property="og:description" content="Resumo claro do valor da página.">
<meta property="og:url" content="https://seudominio.com/caminho-canonico">
<meta property="og:image" content="https://seudominio.com/og-image.jpg">

<!-- Twitter / X -->
<meta name="twitter:card" content="summary_large_image">
<meta name="twitter:title" content="Título direto para compartilhamento">
<meta name="twitter:description" content="Resumo claro do valor da página.">
<meta name="twitter:image" content="https://seudominio.com/og-image.jpg">
```

### Regras de Qualidade On-Page
- **`<title>`:** 50–60 caracteres (palavras-chave no início; marca no fim se não for marca famosa). Cada URL deve ter título único. Nunca use títulos genéricos como `"Home"` ou `"Página Inicial"`.
- **Canonical:** Toda página pública indexável deve ter `<link rel="canonical">` autorreferenciando sua URL exata em `https://`, com consistência de `www` e barra final (`/`).
- **URLs limpas:** Minúsculas, separadas por hífen, sem parâmetros de sessão ou IDs opacos.
- **Páginas privadas / dashboards / staging:** Adicione `<meta name="robots" content="noindex, nofollow">` (ou cabeçalho `X-Robots-Tag: noindex`) e bloqueie no `robots.txt` quando aplicável.
- **Sites multilíngues (`hreflang`):** Se houver múltiplos idiomas, cada versão deve ter canonical para si mesma (nunca apontar `/pt/` para `/en/`) e links recíprocos completos incluindo `x-default`.

---

## 3. Core Web Vitals e Performance de Renderização

Metas de referência do Google:
- **LCP (Largest Contentful Paint) < 2,5s**
- **INP (Interaction to Next Paint) < 200ms**
- **CLS (Cumulative Layout Shift) < 0,1**

Checklist técnico direto no código:
- [ ] **Conteúdo principal no HTML inicial (SSR/SSG/HTML estático):** Não dependa de JavaScript pesado no cliente apenas para renderizar título e texto principal de páginas de SEO.
- [ ] **Reserve espaço de mídia:** Declare `width` e `height` (ou `aspect-ratio` CSS) em `<img>`, `<video>` e `<svg>` para zerar CLS.
- [ ] **Otimize imagens:** Use WebP/AVIF, `srcset`/`sizes` quando responsivo. **Não** coloque `loading="lazy"` na imagem principal do Hero (LCP); use `fetchpriority="high"` na imagem do Hero e `loading="lazy"` nas imagens abaixo da dobra.
- [ ] **Fontes sem texto invisível:** Use `&display=swap` no Google Fonts (ou `font-display: swap` no `@font-face`). Precarregue apenas a fonte crítica principal se necessário.
- [ ] **Scripts de terceiros:** Carregue analytics e widgets com `defer` ou `async`, ou após interação, para não travar a thread principal (INP).

---

## 4. Schema Markup (JSON-LD) Atualizado

Prefira **JSON-LD** no `<head>` (ou fim do `<body>`), refletindo **exatamente** o conteúdo visível na página (nunca marque avaliações, preços ou dados que não estão visíveis para o usuário).

### Atenção à Elegibilidade Atual do Google (Não Recomende Recursos Aposentados)
- **`FAQPage`:** O Google encerrou os rich results de FAQ para sites gerais (e removeu a exceção anterior em 2026). Use `FAQPage` apenas como semântica opcional se algum consumidor exigir, nunca prometendo rich result no Google.
- **`HowTo`:** Rich results aposentados pelo Google desde 2023.
- **`WebSite` / `SearchAction`:** Sitelinks search box aposentado em 2024 (`WebSite` continua válido apenas para identificar o nome do site).

### Tipos Recomendados e Suportados

| Tipo Schema | Onde usar | Propriedades Obrigatórias / Principais |
|---|---|---|
| `Organization` / `WebSite` | Homepage / Institucional | `name`, `url`, `logo`, `sameAs` |
| `SoftwareApplication` | Landing page de SaaS / App | `name`, `applicationCategory`, `operatingSystem`, `offers` (`price`, `priceCurrency`) |
| `Product` | Página de produto / E-commerce | `name`, `image`, `offers` (`price`, `priceCurrency`, `availability`) |
| `LocalBusiness` | Negócio físico / Clínica / Loja | `name`, `address` (`PostalAddress`), `telephone`, `openingHoursSpecification` |
| `Article` / `BlogPosting` | Artigos e posts | `headline`, `image`, `datePublished`, `dateModified`, `author` |
| `BreadcrumbList` | Páginas internas (3+ níveis) | `itemListElement` (`position`, `name`, `item`) |

### Exemplo Combinado (`@graph`) para SaaS / Produto
```html
<script type="application/ld+json">
{
  "@context": "https://schema.org",
  "@graph": [
    {
      "@type": "Organization",
      "@id": "https://seudominio.com/#organization",
      "name": "Nome da Empresa",
      "url": "https://seudominio.com",
      "logo": "https://seudominio.com/logo.png"
    },
    {
      "@type": "SoftwareApplication",
      "name": "Nome do Produto",
      "applicationCategory": "BusinessApplication",
      "operatingSystem": "Web",
      "offers": {
        "@type": "Offer",
        "price": "99.00",
        "priceCurrency": "BRL",
        "availability": "https://schema.org/InStock"
      },
      "publisher": {
        "@id": "https://seudominio.com/#organization"
      }
    }
  ]
}
</script>
```

**Validação final:** Verifique sintaxe JSON válida (sem vírgula sobrando), datas em ISO 8601 (`2026-12-07`), URLs absolutas com `https://` e coerência total entre `dateModified` visível e estruturado (só atualize `dateModified` em edições reais de conteúdo).
