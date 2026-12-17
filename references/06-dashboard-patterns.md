# Padrões de UX para dashboards e sistemas administrativos

Use este guia junto de `03-design-ui-ux.md` ao criar ou refatorar dashboards, consoles operacionais, painéis analíticos e áreas administrativas. Combine-o com `07-design-system.md` quando houver componentes ou tokens compartilhados. A interface melhora a operação; não substitui autorização no servidor.

## 1. Entenda o trabalho antes do layout

Antes de escolher cards ou gráficos, registre:

- **Pessoas e permissões:** quem consulta, quem altera, quem aprova e quais dados cada função/tenant pode acessar.
- **Tarefas prioritárias:** as três ações ou decisões mais frequentes e o caminho mais curto para executá-las.
- **Métricas:** nome, definição, cálculo, fonte, responsável, granularidade, atualização, período de comparação e unidade.
- **Contexto:** fuso horário, moeda, idioma, regras de arredondamento, atraso de ingestão e retenção.

Não invente valores, metas, séries ou variações. Use fixtures identificadas como demonstração; no produto, mostre indisponibilidade ou ausência de dados em vez de simular sucesso.

## 2. Escolha a composição pela tarefa

Distinga o formato do produto antes de estruturar a página:

- **Analítico:** tendências, filtros temporais, comparação e drill-down até a fonte.
- **Operacional:** filas, alertas, itens atrasados e ações com consequência imediata.
- **CRUD/administração:** tabelas, busca, edição, permissões, detalhes e histórico.
- **Executivo:** poucos indicadores estáveis, variação contextualizada e acesso rápido à explicação.

Construa uma hierarquia: navegação global → contexto da página → controles de período/filtro → resumo → detalhe → ações. Não transforme todo conteúdo em cards idênticos. Cada gráfico ou tabela deve responder a uma pergunta de usuário.

## 3. Especifique KPIs, filtros e dados

Para cada KPI, exiba quando relevante o rótulo, valor, período, unidade, comparação, tendência e definição acessível. Uma seta ou cor nunca deve ser a única forma de indicar melhoria ou piora. Informe se o número é parcial, estimado ou atrasado.

Filtros devem indicar escopo, seleção atual e efeito sobre os dados. Preserve filtros ao navegar quando isso ajudar o fluxo. Sincronize parâmetros na URL somente quando forem compartilháveis e não sensíveis. Aplique paginação, limites e ordenação no servidor em conjuntos grandes.

## 4. Modele estados e interações

Defina explicitamente estes estados para a página e para cada componente de dados:

| Estado | Comportamento esperado |
|---|---|
| Carregando | Preserve o espaço e ofereça indicador sem deslocamento excessivo do layout. |
| Vazio | Explique por que não há dados e, se possível, ofereça ação para criar, ampliar o período ou remover filtros. |
| Erro | Informe o que falhou, preserve filtros e ofereça tentar novamente sem apagar contexto. |
| Parcial/desatualizado | Mostre quais dados faltam e o horário da última atualização bem-sucedida. |
| Sem permissão | Não revele dados protegidos; explique a restrição sem confirmar recursos que o usuário não pode ver. |
| Sem resultados | Diferencie ausência real de dados de filtros que excluíram os resultados. |

Ações destrutivas exigem confirmação proporcional e resultado observável. Ações assíncronas comunicam progresso, sucesso, falha e prevenção de envio duplicado. Exponha atualizações dinâmicas de forma compatível com tecnologia assistiva; não anuncie cada ponto de um gráfico.

## 5. Tabelas, gráficos e navegação

- Tabelas precisam de cabeçalhos associados, ordenação anunciada, filtros identificáveis e paginação compreensível. Ofereça detalhes por linha e ações de teclado; não dependa de hover.
- Em mobile, escolha quais colunas ocultar, reformatar ou colocar em detalhes. Evite rolagem horizontal na página inteira. Se uma região de dados precisar rolar, torne-a identificável e operável por teclado.
- Gráficos devem ter título, unidades, período, legenda e resumo do principal achado. Forneça uma representação textual ou tabular para os dados essenciais. Distinga séries por rótulo, padrão ou forma além da cor.
- Use padrões de teclado, nomes acessíveis e foco conforme os exemplos do [W3C ARIA APG](https://www.w3.org/WAI/ARIA/apg/). Não adicione ARIA quando HTML nativo já expressa a semântica.

## 6. Responsividade, desempenho e segurança

Planeje primeiro a tarefa mais importante em viewport estreito; teste navegação, filtros, tabelas, diálogos e foco em larguras pequenas e grandes. Em painéis densos, reduza a quantidade de métricas simultâneas antes de reduzir texto a tamanhos ilegíveis.

Limite consultas, agregações e intervalos ao necessário. Use paginação/virtualização quando medida por dados reais justificar. Evite enviar ao cliente campos que ele não pode visualizar. Filtre exportações no servidor segundo as mesmas permissões da tela. Faça cache por audiência e tenant; nunca reutilize uma resposta privada para um usuário ou organização diferente. `noindex` não protege dados.

## 7. Critérios de aceite

Antes da entrega, confirme que:

- KPIs têm significado, origem, unidade, período e atualização definidos.
- Há estados de carregamento, vazio, erro e dados parciais/desatualizados.
- Filtros, tabela, gráfico e ações funcionam por teclado e têm nomes acessíveis.
- Informação não depende apenas da cor e os pares reais de contraste foram medidos.
- Layout e dados permanecem utilizáveis em mobile, desktop e zoom ampliado.
- Testes negativos demonstram que outro usuário/tenant não consegue ler, alterar nem exportar dados fora de sua permissão.
- Fixtures estão identificadas e nenhum mock é apresentado como dado real.

## Referências

- [W3C ARIA Authoring Practices Guide](https://www.w3.org/WAI/ARIA/apg/)
- [WCAG 2.2 — Contrast Minimum](https://www.w3.org/WAI/WCAG22/Understanding/contrast-minimum.html)
- [OWASP Authorization Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Authorization_Cheat_Sheet.html)
- [OWASP ASVS](https://owasp.org/www-project-application-security-verification-standard/)
