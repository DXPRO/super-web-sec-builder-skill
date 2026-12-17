# Construção de design systems

Leia este guia ao criar ou evoluir um sistema de componentes compartilhado. Não construa uma biblioteca maior que a necessidade do produto. Primeiro reutilize o design system e os componentes existentes no projeto.

## 1. Inventarie e planeje

Antes de criar tokens ou componentes, identifique framework, CSS existente, marca, temas, estados de acessibilidade, telas e equipes consumidoras. Marque decisões como requisito, preferência ou hipótese. Entregue um mapa visual e um inventário curto para revisão antes de alterar muitos componentes.

## 2. Organize tokens em camadas

Use nomes estáveis que expressem função, não aparência temporária:

1. **Primitivos:** cores-base, unidades, tamanhos e pesos.
2. **Semânticos:** `surface`, `text-primary`, `text-muted`, `border`, `action-primary`, `danger`, `success`, `focus-ring`.
3. **De componente:** altura de campo, padding de botão, largura de sidebar, somente quando um componente realmente precisar de decisão própria.

Defina também escalas coerentes para tipografia, line-height, espaçamento, breakpoints, raios, bordas, elevação, camadas (`z-index`) e movimento. Registre unidade e regra de uso. Evite tokens com valores isolados ou uma variável por elemento da tela.

## 3. Temas e contraste

Crie temas claro/escuro por substituição de tokens semânticos; não inverta cores mecanicamente. Inclua estados hover, focus, pressed, disabled, error, success e warning. Não transmita estado apenas pela cor.

As paletas existentes em `03-design-ui-ux.md` são sementes de design, não uma declaração automática de conformidade. Calcule e teste cada par de texto/fundo efetivamente usado, incluindo botões, links, estados, bordas e componentes gráficos. A WCAG 2.2 estabelece 4.5:1 para texto normal e 3:1 para texto grande; avalie componentes não textuais segundo o critério aplicável. Não arredonde um valor abaixo do limite para declará-lo aprovado. Guarde os pares testados e o resultado no projeto.

Considere alto contraste do sistema, zoom, redução de movimento, idiomas longos e RTL quando o produto exigir. Use fontes externas apenas se forem necessárias; avalie self-hosting, privacidade e impacto de carregamento.

## 4. Mapeie para o stack detectado

Mantenha uma fonte de verdade para os valores e adapte-a ao ambiente existente:

- **CSS/HTML/PHP:** propriedades CSS customizadas e atributos semânticos.
- **Tailwind:** `theme`/tokens e variantes sem duplicar valores em classes arbitrárias.
- **React/MUI:** tema MUI e overrides centralizados; não aplique simultaneamente MUI e Tailwind à mesma camada sem uma convenção explícita.
- **Outros frameworks:** use mecanismo nativo equivalente e mantenha os tokens independentes da implementação.

Não migre o stack apenas para adotar tokens. Evite substituir componentes e estilos fora do escopo da tarefa.

## 5. Catalogue componentes e contratos

Escolha componentes guiados pelo produto: botão, campo, seleção, navegação, tabela, badge de status, diálogo, alerta, toast, paginação, cartão de KPI ou visualização de dados. Para cada componente, documente:

- quando usar e quando não usar;
- API, variantes, conteúdo e restrições;
- dimensões e comportamento responsivo;
- estados, validação, foco e interação por teclado;
- rótulos, mensagens e comportamento em tecnologias assistivas;
- exemplos aprovados e casos de erro/vazio/carregamento.

Não esconda regras de negócio dentro de componentes visuais genéricos. Mantenha componentes de dados com contratos claros, como período, unidade, origem e atualização.

## 6. Documentação e testes

Para React ou stacks compatíveis, considere [Storybook](https://storybook.js.org/docs) para demonstrar componentes e estados isoladamente, gerar documentação e exercitar interações. Não o torne obrigatório em projetos pequenos, PHP ou HTML simples; nesses casos, mantenha uma página de demonstração ou exemplos no próprio projeto.

Automatize verificações proporcionais ao stack: contraste nos pares aprovados, testes unitários de variantes, testes de interação/teclado, testes de acessibilidade e snapshots visuais onde reduzam regressões. Automatização complementa — não substitui — revisão com teclado, zoom e leitor de tela.

## 7. Governança mínima

Registre proprietário, ponto de entrada e convenções de contribuição. Explique como adicionar token/componente, aprovar alteração de marca, revisar acessibilidade, marcar deprecated e remover uso obsoleto. Versione apenas quando houver consumidores que precisem de compatibilidade; não crie processo de publicação sem necessidade.

## Critérios de aceite

- Tokens têm nomes semânticos e não duplicam o sistema existente.
- Pelo menos um tema e seus estados foram testados nos componentes afetados.
- Cada componente novo documenta API, variantes, estados e acessibilidade.
- Valores de contraste estão calculados nos pares concretos, sem alegações genéricas de “paleta WCAG”.
- Há teste ou exemplo reproduzível para as interações afetadas.

## Referências

- [W3C ARIA Authoring Practices Guide](https://www.w3.org/WAI/ARIA/apg/)
- [WCAG 2.2 — Contrast Minimum](https://www.w3.org/WAI/WCAG22/Understanding/contrast-minimum.html)
- [Storybook Documentation](https://storybook.js.org/docs)
