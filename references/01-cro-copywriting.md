# Fase 1 — Estratégia de Conversão (CRO) e Copywriting

> Destilação prática orientada à conversão. Use este guia para definir a arquitetura persuasiva da página e escrever copy clara, específica e verificável.

---

## 1. Diagnóstico Inicial (Antes de Escrever)

Identifique em qual cenário o pedido se encontra para não destruir escolhas boas do usuário:

| Cenário | Entrada recebida | Conduta obrigatória |
|---|---|---|
| **A. Briefing do zero** | Pedido curto ou texto genérico sem posicionamento | Construa o argumento completo a partir do produto/público. Nunca invente números, clientes, prêmios ou depoimentos; marque lacunas como `[NECESSÁRIO: métrica/prova]`. |
| **B. Voz real presente** | Rascunho com opinião, vocabulário próprio ou ângulo claro | Preserve o vocabulário e o posicionamento do autor. Corrija apenas introdução enterrada, trechos vagos, clichês de IA e ordem das seções. |
| **C. Edição pontual** | Pedido específico ("melhore esta headline", "ajuste este CTA") | Altere apenas o alvo pedido e o mínimo ao redor para manter coerência. Devolva o resto intacto. |

Se `.agents/product-marketing.md` (ou `.claude/product-marketing.md`) existir no projeto, leia-o antes de perguntar qualquer detalhe ao usuário.

---

## 2. Princípios Fundamentais de Copywriting

1. **Clareza vence criatividade:** Se o visitante precisa decifrar a frase em mais de 5 segundos, você perdeu a conversão.
2. **Benefício acima de funcionalidade:** Funcionalidade é o que o sistema faz; benefício é o resultado prático na rotina do cliente.
3. **Especificidade verificável:** Troque "Economize tempo no seu fluxo" por "Reduza o fechamento semanal de 4 horas para 15 minutos" (apenas quando o dado for real ou solicitado).
4. **Linguagem do cliente:** Use os termos que o usuário final usa (ex.: "gerenciar notificações", não "configurar webhooks"), a menos que seja uma ferramenta técnica para desenvolvedores.
5. **Uma ideia por seção:** Cada bloco avança um único argumento na narrativa da página.
6. **Voz ativa e honestidade:** Prefira "Geramos relatórios automáticos" a "Relatórios são gerados". Se uma promessa não tiver evidência, proponha a alternativa sustentável e indique qual prova a destravaria (estudo de caso, política de garantia, avaliação real).

### Portão das 3 Perguntas (aplique a cada headline e bloco)
1. **O leitor consegue visualizar uma cena ou objeto concreto?**
2. **A afirmação é falseável (verdadeira ou falsa com base em fatos), e não adjetivo vazio?**
3. **Um concorrente poderia colar essa frase idêntica no site dele?** Se sim, reescreva com o diferencial específico.

### Regra rígida para títulos e microcopy de sites

Aplique a regra universal de copy do `SKILL.md` também quando a tarefa parecer apenas visual. Toda frase nova de interface precisa descrever algo real e orientar a próxima ação sem enfeites:

- **Títulos e subtítulos:** nomeie o produto, a tarefa, o público ou o resultado comprovável. Não inicie com emoji, seta, ícone Unicode ou travessão; não una slogans com `—` ou `–`.
- **Botões e CTAs:** use um verbo claro e o objeto/resultado esperado. Não acrescente emojis, setas, exclamações decorativas ou travessões. Evite rótulos vagos como `Clique aqui`, `Enviar` ou `Saiba mais` quando a ação específica puder ser nomeada.
- **Rótulos, campos e mensagens:** mantenha termos consistentes no fluxo. Diga o que aconteceu e, quando conhecido, o que a pessoa pode fazer em seguida. Não use `Algo deu errado` se a causa e a orientação forem conhecidas.
- **Sem invenção:** não prometa gratuidade, rapidez, segurança, resultados ou funções sem evidência no briefing ou no produto. Quando faltar informação, pergunte ou sinalize `[NECESSÁRIO: dado real]`.
- **Pontuação:** não use `—` nem `–` como pontuação na copy nova. Prefira ponto, vírgula, dois-pontos ou parênteses. Escreva intervalos como `de 14 a 30 dias`; preserve hífen ASCII em palavras compostas, identificadores e URLs.
- **Exceção:** preserve literalmente uma string fornecida pelo usuário ou obrigatória por marca/lei. Não introduza emojis ou travessões porque um template, biblioteca ou texto de exemplo os contém.

| Evite | Prefira, se verdadeiro e coerente com a ação |
|---|---|
| `🚀 Começar agora — grátis →` | `Criar conta grátis` |
| `✨ Saiba mais` | `Ver como funciona` |
| `Enviar` | `Salvar alterações` ou `Solicitar orçamento` |

---

## 3. Anatomia de Conversão (Dobra Principal e Fluxo da Página)

### A. Dobra Principal (Above the Fold)
O visitante deve responder em **5 segundos**: *O que é isso? É para mim? O que eu ganho e qual o próximo passo?*

- **Headline (H1):** Promessa principal específica. Fórmulas de partida:
  - `{Resultado desejado} sem {principal atrito}` (ex.: *"Receba pagamentos recorrentes sem cobrar clientes manualmente"*)
  - `{Categoria} para {público específico}` (ex.: *"Gestão de estoque para clínicas odontológicas"*)
  - `Pare de {dor recorrente}. {Nova ação concreta}.`
- **Subheadline:** 1 a 2 frases que explicam *como* funciona ou para *quem* é, adicionando contexto concreto.
- **CTA Primário:** Verbo de ação + o que o usuário recebe + qualificador se útil.
  - **Evite:** *"Enviar"*, *"Cadastrar"*, *"Saiba mais"*, *"Começar"*.
  - **Prefira:** *"Criar conta grátis"*, *"Gerar meu diagnóstico"*, *"Ver planos para minha equipe"*, *"Agendar demonstração de 15 min"*.
- **Microcopy redutora de atrito junto ao CTA:** *"Teste por 14 dias. Sem cartão de crédito."* (apenas quando verdadeiro).
- **Prova visual / social imediata:** Screenshot real do produto, demonstração interativa ou barra enxuta com logos/avaliações verificadas.

### B. Ordem Recomendada de Seções (Landing Page Completa)

| Ordem | Seção | Função na Conversão |
|---|---|---|
| 1 | **Hero (Dobra Principal)** | Clareza da oferta + CTA primário visível sem rolagem. |
| 2 | **Barra de Prova Social** | Credibilidade rápida (logos reais, volume de clientes datado ou nota verificada). |
| 3 | **Problema / Dor Atual** | Mostra compreensão do cenário atual e do custo de não resolver o problema. |
| 4 | **Como Funciona (3–4 passos)** | Reduz complexidade percebida: `Passo (ação) → Resultado imediato`. |
| 5 | **Benefícios-Chave (3–5 blocos)** | Conecta recursos ao ganho real; evite listas de 10+ recursos sem hierarquia. |
| 6 | **Depoimentos / Casos de Uso** | Citações atribuídas (nome, cargo, empresa, resultado específico). |
| 7 | **Comparativo / Diferenciação** | Seu produto vs. planilha/processo manual ou status quo. |
| 8 | **Oferta / Planos (se aplicável)** | Destaque claro do plano recomendado, economia anual transparente, sem pegadinhas. |
| 9 | **Quebra de Objeções (FAQ)** | Responde dúvidas de preço, prazo de implantação, segurança, suporte e cancelamento. |
| 10 | **CTA Final + Reversão de Risco** | Recaptura o valor central, repete o CTA primário e reforça garantia/cancelamento simples. |

> **Variante Compacta (Tráfego Pago / Anúncios):** `Hero → Prova Social → 3 Benefícios → Depoimento → Como Funciona → CTA Final` (remova navegação dispersiva do topo se o objetivo for uma única conversão).

---

## 4. Otimização de Formulários e Atrito

- **Peça o mínimo necessário:** Cada campo extra reduz a taxa de conclusão. Se o email basta para começar, não peça telefone, CNPJ e cargo na primeira tela.
- **Coerência de vocabulário no fluxo:** O botão *"Publicar"* deve levar a uma confirmação *"Publicado"*; o botão *"Solicitar orçamento"* não deve abrir um formulário titulado *"Fale conosco"*.
- **Consistência com a origem do tráfego:** A headline da landing page deve espelhar exatamente a promessa do anúncio ou link que trouxe o visitante.
- **Estados vazios e erros em copy de UI:** Nunca culpe o usuário nem peça desculpas genéricas. Explique o que falhou e como corrigir em uma linha direta.
