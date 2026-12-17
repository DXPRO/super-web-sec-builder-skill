# Fase 2 — Revisão Anti-IA (Humanização de Texto)

> Checklist objetivo para eliminar marcas estruturais de escrita gerada por LLMs sem perder precisão nem informações reais.

---

## 1. Como Trabalhar nesta Fase

1. **Marque os sinais primeiro:** Leia o texto completo (inclusive blocos de card, subtítulos e FAQ) identificando primeiro os padrões estruturais (§2) e depois o vocabulário (§3).
2. **Reescreva a partir dos fatos:** Trocar uma palavra banida por sinônimo cria outro cacoete. Volte ao mecanismo real, ao número ou à ação do usuário.
3. **Preserve fatos e registro:** Nunca apague nomes, números, datas, requisitos técnicos ou escopo. Se faltar um dado concreto para substituir um adjetivo vago, marque `[NECESSÁRIO: dado]` em vez de inventar.
4. **Respeite texto informal ou técnico:** Comentários casuais humanos podem ter fragmentos naturais; documentação técnica deve permanecer direta e neutra.

---

## 2. Padrões Estruturais Proibidos (Atue na 1ª ocorrência)

### §1. Contraste encenado ("Não é X, é Y") — BANIDO
- **O que observar:** *"Não se trata apenas de X, mas de Y"*; *"Não é sobre X. É sobre Y."*; *"Menos X, mais Y"*; *"Isso não significa X. Significa Y."* (ou o mesmo padrão quebrado em duas frases).
- **Por que falha:** Cria um espantalho que ninguém afirmou apenas para dar peso artificial à segunda metade.
- **Correção:** Diga **Y** diretamente com a razão concreta.
  - *Antes:* "Não é apenas um editor de planilhas, é o motor de decisão da sua equipe."
  - *Depois:* "O sistema consolida os dados do ERP e gera a projeção de caixa em 10 segundos."

### §2. Fechamentos dramáticos e fragmentos em série — BANIDO
- **O que observar:** Parágrafo de uma linha repetindo a ideia anterior (*"E é isso que faz a diferença."*, *"Simples assim."*, *"O resultado fala por si."*); sequência de fragmentos (*"Sem fricção. Sem burocracia. Só resultado."*).
- **Correção:** Corte a frase de efeito. Termine no último fato concreto ou junte os fragmentos em uma oração útil que explique o que acontece.

### §3. Listas negativas em trio ("Sem X, sem Y, sem Z") — BANIDO
- **O que observar:** *"Sem reuniões longas, sem planilhas quebradas, sem espera por TI."*
- **Correção:** Descreva o que **acontece** na ordem real. Se uma ausência for diferencial real junto ao CTA (*"Sem cartão de crédito"*), use uma única vez de forma seca.

### §4. Pergunta retórica auto-respondida e revelação com dois-pontos — BANIDO
- **O que observar:** *"O resultado? 3x mais rápido."*; *"O segredo: consistência."*; *"Por que isso importa? Porque..."*
- **Exceção permitida:** Perguntas reais de FAQ ou dúvidas genuínas na voz do usuário (*"Precisa exportar os dados antes?"*).
- **Correção:** Delete a pergunta-rótulo e entregue a afirmação direta.

### §5. Aberturas de palco e preenchimento — BANIDO
- **O que observar:** *"No mundo acelerado de hoje..."*, *"Seja você um freelancer ou uma multinacional..."*, *"Vamos mergulhar em..."*, *"Aqui está o que você precisa saber:"*, *"A verdade é que..."*, *"Em suma / Em última análise..."*.
- **Correção:** Comece imediatamente pelo problema do leitor ou pelo fato principal.

### §6. Cauda empilhada após vírgula — BANIDO
- **O que observar:** Afirmação completa seguida de vírgula e vários gerúndios ou adendos (*"...automatiza suas notas fiscais, garantindo tranquilidade, reduzindo erros e impulsionando seu crescimento."*).
- **Correção:** Encerre a frase na afirmação principal. Se o segundo ponto importar, crie uma frase curta separada com um fato novo.

### §7. Travessões (— / –) como pontuação estilística — BANIDOS por padrão
- **Regra rígida:** Não use `—` (travessão) nem `–` (meia-risca) como pontuação em nenhuma copy nova de site ou aplicação, incluindo títulos, subtítulos, parágrafos, anúncios, CTAs, botões, navegação, rótulos, placeholders, erros, toasts e mensagens de sucesso.
- Substitua por ponto, vírgula, dois-pontos ou parênteses. Escreva intervalos em português (`de 14 a 30 dias`) em vez de usar meia-risca.
- Preserve hífen ASCII (`-`) em palavras compostas, nomes oficiais, identificadores, código e URLs. Preserve também strings exatas fornecidas pelo usuário ou impostas por texto legal/marca; não as replique como estilo para conteúdo novo.
- **Exceção de preferência:** use travessão somente se o usuário pedir explicitamente aquela convenção editorial. A exceção cobre apenas o escopo pedido, não o restante da interface.

---

## 3. Padrões de Ritmo e Formatação (Limitar ou Corrigir)

- **Tríades reflexivas (máx. 1 por seção):** Evite colocar tudo em blocos de três (*"Rápido, seguro e escalável"*). Se o produto tem dois diferenciais fortes ou quatro passos reais, use 2 ou 4 — não force 3.
- **Ritmo uniforme:** Se toda seção tem exatamente 1 título, 2 frases e 3 bullets de mesmo tamanho, o texto parece gerado em série. Varie o tamanho das frases e dedique mais espaço ao ponto mais importante.
- **Evitar verbos simples (*ser*, *estar*, *ter*):** Troque *"atua como um hub central"*, *"ergue-se como um pilar"*, *"ostenta uma biblioteca de"* por *"é"*, *"tem"* ou o verbo da ação real (*"reúne"*, *"calcula"*).
- **Negrito decorativo em toda lista:** Evite listar tudo no formato `- **Recurso X:** Descrição genérica.` em todas as seções. Use prosa limpa ou bullets com o benefício direto.
- **Emojis, pictogramas e setas decorativas:** Não acrescente emojis nem símbolos Unicode decorativos (`🚀`, `✨`, `✅`, `→`) em nenhum texto de interface, inclusive títulos, links, botões, navegação, labels, estados e mensagens. Se um ícone cumprir função, use SVG ou ícone da biblioteca do projeto, com nome acessível quando necessário; nunca substitua a label textual por emoji.
- **Aforismos vazios ("sabedoria de LinkedIn"):** Corte frases como *"Velocidade é uma funcionalidade"* ou *"Boas ferramentas saem do caminho"*. Diga o tempo de resposta ou o passo que foi eliminado.

---

## 4. Vocabulário Suspeito (Substitua pelo Fato)

Evite ou elimine estas palavras quando aparecerem sem prova concreta:

- **Verbos inflados:** *potencializar, alavancar, desbloquear, revolucionar, transformar, elevar, otimizar, capacitar, fomentar, destacar, sublinhar, mergulhar (no assunto).*
- **Adjetivos/Substantivos vazios:** *robusto, contínuo/sem atritos (seamless), inovador, disruptivo, holístico, abrangente, meticuloso, intrincado, crucial, fundamental, vibrante, ecossistema, jornada, cenário em constante evolução, divisor de águas (game-changer).*
- **Intensificadores vazios:** *verdadeiramente, genuinamente, incrivelmente, profundamente, simplesmente, literalmente.*
- **Fontes vagas:** *"especialistas concordam"*, *"líderes de mercado confiam"*, *"estudos mostram"* — cite a fonte real ou remova.

---

## 5. Autoverificação Rápida (Antes de Avançar para a Fase 3)

- [ ] Busque por `"não é"`, `"não apenas"`, `"sem "`, `"?"`, `":"` e `"—"` nas headlines e subtítulos; elimine contrastes encenados e revelações artificiais.
- [ ] Revise todo o texto que será exibido: `title`, `h1`–`h6`, links, botões, labels, placeholders, `aria-label`, alertas, erros, toasts e mensagens. Remova emojis/pictogramas e setas decorativas e confira que nenhum `—` ou `–` estilístico foi introduzido.
- [ ] Confirme que labels de ação nomeiam a ação real e que nenhum benefício, prazo, preço ou resultado foi inventado. Preserve hífens em palavras compostas e conteúdo exato fornecido pelo usuário.
- [ ] Leia frases com mais de 20 palavras: corte gerúndios empilhados no final.
- [ ] Aplique o **Teste da Troca**: se uma frase servir igualmente para o principal concorrente sem mudar uma palavra, reescreva com um fato único do produto.
- [ ] Leia o texto em voz alta: qualquer trecho que soe como comunicado de imprensa ou post genérico de rede social deve ser simplificado.
