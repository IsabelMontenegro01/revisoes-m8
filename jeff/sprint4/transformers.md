# Estudo: Transformer, GPT e LLMs

## 1. Transformer: visão geral

### 1.1 Por que surgiu o Transformer?

&emsp;Antes dos Transformers, as principais arquiteturas de processamento de linguagem natural eram as **RNNs (Redes Neurais Recorrentes)**, incluindo **LSTM** e **GRU**. Elas processavam a sequência de forma recorrente, um elemento por vez, guardando informações dos elementos anteriores em um estado interno.

&emsp;Isso trazia três limitações:

- **Processamento sequencial:** era difícil processar todos os elementos ao mesmo tempo;
- **Dependência de informações anteriores:** a informação precisava ser passada de um elemento para o próximo;
- **Dificuldade com dependências distantes:** mesmo com LSTM e GRU, relações entre palavras muito distantes eram difíceis de preservar.

&emsp;O Transformer resolve essas limitações com o mecanismo de **atenção (*Attention*)**. Sua principal inovação é permitir que cada palavra analise **diretamente** as outras palavras da sequência, identificando quais são relevantes para o seu contexto.

&emsp;**Ideia central:** em vez de depender de uma cadeia de estados recorrentes, o Transformer usa atenção para relacionar diretamente os elementos da sequência.

### 1.2 Abstração do funcionamento

&emsp;Considere a frase: *"Maria entregou o livro para Ana porque ela precisava estudar."*

&emsp;Para interpretar "ela", o modelo precisa descobrir a qual pessoa o pronome se refere. Com a atenção, ele atribui diferentes níveis de importância a cada palavra da frase. Assim, uma palavra nunca é interpretada isoladamente: **sua representação é enriquecida pelas informações relevantes do restante do contexto**.

## 2. Embeddings e representação das palavras

&emsp;Antes de ser processada, cada palavra precisa virar número. Isso é feito pelos **embeddings**: cada **token** (palavra ou parte de palavra) é convertido em um vetor numérico que representa características aprendidas no treinamento.

- "gato" → vetor numérico;
- "cachorro" → outro vetor numérico;
- "carro" → outro vetor numérico.

&emsp;Palavras que aparecem em contextos semelhantes tendem a ter representações próximas.

&emsp;**Por que isso é necessário?** Redes neurais trabalham com números, não com palavras. Os embeddings transformam tokens em algo que pode ser processado matematicamente.

&emsp;**O problema:** o embedding representa **o que** é o token, mas não **onde** ele está na frase. Por isso, o Transformer precisa da codificação posicional.

## 3. Codificação posicional (Positional Encoding)

### 3.1 Por que precisamos representar a posição?

&emsp;O mecanismo de atenção, sozinho, **não tem noção de ordem** das palavras. Compare:

- "O cachorro mordeu o homem.";
- "O homem mordeu o cachorro."

&emsp;As palavras são praticamente as mesmas, mas o significado é completamente diferente. A solução original é a **codificação posicional**, somada ao embedding de cada token:

**Representação inicial = Embedding + Positional Encoding**

&emsp;Assim, cada token carrega duas informações:

- **O que é:** informação semântica, dada pelo embedding;
- **Onde está:** informação de posição, dada pela codificação posicional.

### 3.2 Por que utilizar seno e cosseno?

&emsp;A arquitetura original usa **funções senoidais** (seno e cosseno com diferentes frequências) para criar padrões numéricos distintos para cada posição.

- **Senoides que variam rápido:** representam diferenças de posição mais locais;
- **Senoides que variam devagar:** representam padrões que mudam ao longo de posições maiores;
- **A combinação das frequências:** cria uma representação que diferencia cada índice da sequência.

### 3.3 O que significa utilizar diferentes frequências?

&emsp;Imagine duas ondas: uma completa vários ciclos rapidamente, a outra demora muito mais para completar um. Cada posição da sequência recebe valores retirados dessas ondas. Combinando várias senoides e cossenoides, o modelo cria uma **assinatura numérica para cada posição**, sem precisar aprender um vetor separado para cada índice.

&emsp;**Atenção:** a senoide **não** representa o significado da palavra. Ela representa apenas sua **posição** na sequência.

### 3.4 Relação com harmonização

&emsp;Pense em uma música: uma nota isolada tem uma frequência, mas a combinação de várias frequências produz uma estrutura mais rica. No Transformer acontece algo parecido: diferentes ondas se combinam para formar a representação posicional, e essa combinação permite distinguir posições e representar a distância entre elas.

&emsp;Não é preciso entender a teoria física de harmônicos. O importante é: **a combinação de frequências diferentes gera uma representação posicional mais rica do que uma única onda**. (A harmonização é uma analogia; as senoides não são necessariamente harmônicos musicais entre si.)

### 3.5 O que acontece depois?

&emsp;O vetor resultante (embedding + codificação posicional) segue para as camadas do Transformer, que passam a trabalhar com a informação da palavra **e** de sua localização.

## 4. Attention: mecanismo de atenção

### 4.1 O que é Attention?

&emsp;**Atenção** é o mecanismo que permite ao modelo identificar quais palavras são mais relevantes para interpretar um determinado token. Em vez de tratar todas igualmente, o modelo atribui **pesos diferentes** a cada informação.

&emsp;No exemplo *"Maria entregou o livro para Ana porque ela precisava estudar"*, ao processar "ela", o modelo pode dar mais atenção a "Ana" do que a "livro". Assim, a representação de cada token passa a incorporar informações de outros tokens.

### 4.2 Self-Attention

&emsp;**Self-Attention** é quando uma palavra direciona sua atenção para outras palavras **da mesma sequência**. O termo *self* indica justamente isso: a atenção acontece dentro da própria entrada.

&emsp;**A vantagem:** uma palavra pode se relacionar diretamente com outra muito distante, sem que a informação precise passar por todos os elementos intermediários, como acontecia nas RNNs.

### 4.3 Query, Key e Value (Q, K e V)

&emsp;Para fazer a atenção, a representação de cada token é transformada em três vetores:

| Vetor | Função | Analogia da biblioteca |
|---|---|---|
| **Query (Q)** | O que o token está procurando | O assunto que você procura |
| **Key (K)** | As características que indicam se aquele token é relevante para uma consulta | As informações que identificam o conteúdo de cada livro |
| **Value (V)** | A informação que será usada se o token receber atenção | O conteúdo do livro que você efetivamente consulta |

&emsp;O modelo compara a **Query** de um token com as **Keys** dos outros para decidir o que merece mais atenção e, depois, usa os **Values** correspondentes para construir uma representação enriquecida.

&emsp;**Não é preciso decorar como as matrizes Q, K e V são calculadas.** O importante é entender a função de cada uma.

### 4.4 Como os pesos de atenção são calculados?

&emsp;O modelo compara Q e K por meio do **produto escalar**: quanto maior a compatibilidade entre os vetores, maior tende a ser o peso. Depois, a função **Softmax** transforma essas pontuações em pesos normalizados, que definem quanto cada Value contribui para o resultado.

1. Gerar Q, K e V;
2. Comparar a Q com as K dos outros tokens;
3. Calcular os pesos de atenção com Softmax;
4. Multiplicar os pesos pelos respectivos V;
5. Somar as informações ponderadas para gerar a nova representação.

&emsp;O modelo **não copia** as informações das outras palavras: ele as **combina de acordo com a relevância** de cada uma.

### 4.5 Multi-Head Attention

&emsp;Se uma atenção já relaciona as palavras, por que usar várias? Porque **diferentes relações podem ser importantes ao mesmo tempo**.

&emsp;O **Multi-Head Attention** usa várias cabeças de atenção (*attention heads*) em paralelo, cada uma com seus próprios parâmetros. Diferentes cabeças podem aprender a observar:

- relações entre pronomes e seus referentes;
- relações entre verbos e sujeitos;
- relações entre palavras semanticamente próximas;
- informações relevantes em diferentes partes da frase.

&emsp;Os resultados das cabeças são **concatenados** e passam por uma transformação que gera uma representação conjunta.

&emsp;**Ideia para guardar:** cada cabeça analisa um padrão de relacionamento diferente, e a combinação captura vários aspectos do contexto simultaneamente.

## 5. Transformer Block: estrutura interna

&emsp;O Transformer não é só atenção. Seus componentes se organizam no **Transformer Block**, que contém:

1. Multi-Head Attention;
2. Feedforward Neural Network;
3. Residual Connections;
4. Layer Normalization.

### 5.1 Feedforward Neural Network

&emsp;Depois que a atenção combina as informações dos tokens, cada representação passa por uma rede **Feedforward**, que transforma e processa a informação de cada token, extraindo características mais complexas.

| Componente | O que faz |
|---|---|
| **Attention** | Permite que os tokens **troquem informações entre si** |
| **Feedforward** | Processa **individualmente** a representação de cada token |

### 5.2 Residual Connections

&emsp;As **conexões residuais** preservam a informação original. Em vez de substituir a entrada pelo resultado da camada, o modelo **soma** os dois:

**Saída = Entrada + Transformação**

&emsp;Isso preserva informações e facilita o treinamento de redes profundas, reduzindo problemas no fluxo do gradiente.

&emsp;**Abstração:** o modelo não precisa descartar o que já sabia para incorporar algo novo; ele mantém a representação anterior e adiciona o resultado do processamento.

### 5.3 Layer Normalization

&emsp;A **Layer Normalization** normaliza os valores da representação de cada token, mantendo a escala das ativações mais estável. Isso torna o aprendizado mais estável e eficiente. Não é preciso aprofundar o cálculo.

### 5.4 Como os componentes trabalham juntos?

&emsp;O fluxo simplificado de um bloco é:

1. Recebe a representação dos tokens;
2. Aplica Layer Normalization;
3. Executa o Multi-Head Attention para incorporar o contexto relevante;
4. Soma o resultado à representação anterior (conexão residual);
5. Aplica Layer Normalization novamente;
6. Executa a rede Feedforward;
7. Soma novamente o resultado à representação anterior.

&emsp;**Por que empilhar vários blocos?** Cada camada transforma progressivamente as representações, permitindo aprender relações e padrões cada vez mais complexos.

## 6. Masking: impedindo o acesso ao futuro

&emsp;Nos modelos GPT, o texto é gerado da esquerda para a direita, **um token por vez**. Na frase *"O cachorro correu pelo parque."*, ao prever "correu", o modelo não pode usar "pelo parque", porque essas palavras ainda não foram geradas.

&emsp;Para isso existe a **máscara causal (*Causal Mask*)**, que impede um token de acessar posições futuras:

| Token sendo processado | Pode acessar |
|---|---|
| O | O |
| cachorro | O, cachorro |
| correu | O, cachorro, correu |
| pelo | O, cachorro, correu, pelo |

&emsp;**Por que isso é importante?** Sem a máscara, o modelo "colaria" a resposta no treinamento, pois veria os tokens futuros. A máscara garante que o treinamento siga o mesmo princípio da geração de texto.

## 7. Arquitetura GPT e Large Language Models (LLMs)

### 7.1 O que é GPT?

&emsp;**GPT** significa *Generative Pre-trained Transformer*:

- **Generative:** gera texto;
- **Pre-trained:** passa por um treinamento prévio com grandes volumes de dados;
- **Transformer:** usa a arquitetura Transformer.

&emsp;O GPT é um **Decoder-only Transformer**: usa só a parte *decoder* da arquitetura original. Seu objetivo é **prever o próximo token** com base nos anteriores.

&emsp;Para a entrada *"Hoje está fazendo"*, o modelo calcula as probabilidades dos próximos tokens:

| Próximo token | Probabilidade ilustrativa |
|---|---:|
| sol | 45% |
| frio | 30% |
| calor | 15% |
| chuva | 10% |

&emsp;Ele escolhe um token, adiciona-o à sequência e usa a sequência atualizada para prever o próximo, até completar o texto.

### 7.2 Como o GPT funciona?

1. **Entrada:** o texto é dividido em tokens;
2. **Embedding:** cada token vira um vetor numérico;
3. **Positional Encoding:** a posição é incorporada à representação;
4. **Transformer Blocks:** atenção e Feedforward processam o contexto;
5. **Language Modeling Head:** transforma a representação final em pontuações para os possíveis próximos tokens;
6. **Softmax:** converte as pontuações em probabilidades;
7. **Decoding:** seleciona o próximo token;
8. **Repetição:** o token escolhido entra na sequência para a próxima previsão.

### 7.3 O que é Language Modeling Head?

&emsp;É a parte final que transforma a representação do Transformer em uma **distribuição de probabilidades sobre o vocabulário**, em duas etapas:

- **Logits:** pontuações atribuídas a cada token possível do vocabulário; quanto maior o logit, maior tende a ser a probabilidade;
- **Softmax:** transforma os logits em probabilidades cuja soma é 1 (ex.: sol 0,45; frio 0,30; calor 0,15; chuva 0,10).

## 8. Decoding: como o modelo escolhe o próximo token?

&emsp;**Decoding** é o processo de selecionar o próximo token a partir das probabilidades calculadas. Há diferentes estratégias.

### 8.1 Greedy Decoding

&emsp;Sempre escolhe o token **mais provável**. No exemplo, sempre "sol".

- **Vantagem:** simples e previsível;
- **Desvantagem:** pode gerar textos repetitivos e pouco criativos, pois ignora a diversidade das alternativas.

### 8.2 Random Sampling

&emsp;**Sorteia** o próximo token de acordo com as probabilidades: "sol" tem 45% de chance, "frio" 30%, "calor" 15% e "chuva" 10%. Qualquer um pode sair, mas os mais prováveis têm mais chance.

&emsp;**Diferença para o Greedy:** o Greedy fica sempre com o maior; o Random Sampling considera toda a distribuição.

### 8.3 Temperature Sampling

&emsp;A **temperatura** controla o grau de aleatoriedade, modificando a distribuição de probabilidades antes do sorteio.

| Temperatura | Efeito | Resultado |
|---|---|---|
| **Baixa (T < 1)** | Concentra a probabilidade nos tokens mais prováveis | Respostas mais conservadoras e previsíveis |
| **Igual a 1** | Mantém a distribuição original do Softmax | Probabilidades sem alteração |
| **Alta (T > 1)** | Distribui melhor a probabilidade entre os tokens | Respostas mais variadas e imprevisíveis |

&emsp;**Importante:** temperatura baixa **não** é o mesmo que Greedy; o modelo ainda sorteia, só que com a probabilidade mais concentrada nas opções principais. Além disso, a temperatura **não altera o conhecimento** do modelo, apenas a forma como ele escolhe os tokens.

### 8.4 Comparação entre os métodos

| Método | Como escolhe | Característica |
|---|---|---|
| Greedy | Sempre o token mais provável | Determinístico |
| Random Sampling | Sorteia conforme as probabilidades | Introduz aleatoriedade |
| Temperature Sampling | Ajusta as probabilidades e depois sorteia | Controla a diversidade |

## 9. Pretraining: como os LLMs aprendem?

&emsp;O **Pretraining** é a etapa inicial de treinamento: o modelo é exposto a enormes quantidades de texto e aprende a **prever o próximo token** a partir do contexto.

&emsp;Para a entrada *"O Brasil é um país da"*, a resposta esperada é *"América"*. O modelo compara sua previsão com o token correto e mede o erro com a **Cross-Entropy Loss**. Esse erro ajusta os pesos da rede por meio do **Backpropagation** e da otimização. O processo se repete bilhões ou trilhões de vezes, e o modelo aprende padrões da linguagem, relações entre palavras e informações presentes nos dados.

&emsp;**Ideia central:** o modelo não recebe regras gramaticais para decorar. Ele aprende **padrões estatísticos a partir de exemplos**.

### 9.1 Relação entre Pretraining e geração de texto

- **Pretraining:** o modelo aprende padrões linguísticos a partir de grandes conjuntos de dados;
- **Decoding:** o modelo usa o que aprendeu para gerar texto, escolhendo tokens a partir das probabilidades.

&emsp;Ou seja, o **treinamento ensina a prever**, e o **decoding define como as previsões são escolhidas** na geração.

## 10. Como todos os conceitos se conectam?

&emsp;Esta é a visão geral mais importante, sem precisar decorar cada operação matemática:

1. **Tokenização:** divide o texto em tokens;
2. **Embedding:** transforma cada token em representação numérica;
3. **Codificação posicional:** adiciona a posição de cada token (com senoides, na arquitetura original);
4. **Self-Attention:** identifica quais tokens são relevantes para interpretar cada palavra;
5. **Multi-Head Attention:** analisa diferentes tipos de relação ao mesmo tempo;
6. **Feedforward:** transforma as representações individuais;
7. **Residual Connections e Layer Normalization:** preservam informações e estabilizam o processamento;
8. **Repetição dos blocos:** aprofunda as representações;
9. **Language Modeling Head e Softmax:** calculam as probabilidades do próximo token;
10. **Decoding:** seleciona o próximo token e repete o processo.

## 11. Relações que você não deve confundir

| Par | Diferença |
|---|---|
| **Self-Attention × Multi-Head Attention** | Self-Attention é o mecanismo que relaciona os tokens; Multi-Head executa várias atenções em paralelo para analisar relações diferentes |
| **Attention × Feedforward** | Attention troca informações entre os tokens; Feedforward transforma cada representação individualmente |
| **Embedding × Positional Encoding** | Embedding representa o token; Positional Encoding representa sua posição |
| **Pretraining × Decoding** | Pretraining ensina o modelo a prever tokens; Decoding define como os tokens são escolhidos para gerar texto |
| **Greedy × Random Sampling** | Greedy sempre escolhe o mais provável; Random Sampling sorteia conforme as probabilidades |

### Sequência mental para memorizar

**RNN (limitações) → Transformer (atenção) → tokens → embedding (o quê) + positional encoding (onde, senoides) → self-attention (Q, K, V) → multi-head → bloco (feedforward, residual, layer norm) → máscara causal → GPT (prever o próximo token) → logits e softmax → decoding (greedy, sampling, temperatura) → pretraining (cross-entropy e backpropagation).**