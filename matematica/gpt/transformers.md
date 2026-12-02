# Estudo: Representações Vetoriais e Mecanismo de Atenção

## 1. Contexto

&emsp;Este resumo trata de dois temas ligados: como transformar palavras em números (representações vetoriais) e como fazer esses números "conversarem" entre si para capturar contexto (mecanismo de atenção).

&emsp;A referência central é o artigo *"Attention is All You Need"*, apresentado em 2017 na 31ª Conferência sobre Sistemas de Processamento de Informação Neural (NeurIPS), em Long Beach, Califórnia. Seus oito autores são Ashish Vaswani, Noam Shazeer, Niki Parmar, Jakob Uszkoreit, Llion Jones, Aidan N. Gomez, Łukasz Kaiser e Illia Polosukhin. Esse artigo introduziu a arquitetura **Transformer**, base de modelos como BERT e da família GPT.

## 2. Word Embeddings

&emsp;Para uma rede neural processar texto, cada palavra precisa ser convertida em um vetor numérico, chamado *word embedding*.

### 2.1 Construindo eixos semânticos

&emsp;Considere alimentos posicionados em um plano com dois eixos:

- **Eixo 1:** Processado ↔ Natural;
- **Eixo 2:** Doce ↔ Salgado.

&emsp;Cada alimento recebe coordenadas, como `(3,3)`, `(-2,1)`, `(3,-3)`. Alimentos com características parecidas ficam próximos no plano. Por exemplo, **mel** e **queijo** ocupam posições diferentes porque diferem principalmente no eixo doce–salgado.

### 2.2 Aumentando a dimensão

&emsp;Dois eixos não bastam para distinguir todos os significados. Por isso, adicionam-se novas dimensões:

- **Dimensão 2:** Processado–Natural e Doce–Salgado;
- **Dimensão 3:** acrescenta Animal–Vegetal;
- **Dimensão N:** acrescenta Sólido–Líquido e tantos outros eixos quantos forem necessários.

&emsp;Em modelos reais, a dimensão do embedding é muito alta (o GPT-3, por exemplo, usa 12.288 dimensões), e os eixos **não são definidos manualmente**: eles são aprendidos durante o treinamento e nem sempre têm interpretação humana direta.

### 2.3 Por que embeddings densos?

&emsp;Abordagens simples, como numerar palavras ou usar *one-hot encoding*, geram vetores esparsos e ortogonais entre si. Nelas, todas as palavras ficam à mesma distância umas das outras e nenhuma relação semântica é capturada.

&emsp;Os *word embeddings* resolvem isso ao mapear cada palavra para um vetor **denso** e de menor dimensão, aproximando palavras de significado semelhante. Eles podem ser treinados do zero ou importados de modelos pré-treinados, como Word2Vec, GloVe, FastText e BERT.

### 2.4 Embedding estático versus contexto

&emsp;O embedding inicial funciona como uma tabela de consulta: a mesma palavra recebe sempre o mesmo vetor, independentemente da frase. Isso é um problema para palavras polissêmicas (por exemplo, "manga" de camisa ou "manga" fruta). O papel do mecanismo de atenção é justamente **ajustar esses vetores de acordo com o contexto**.

## 3. Tokens e tokenização

### 3.1 O que é um token

&emsp;Antes de gerar embeddings, o texto é dividido em **tokens**, que podem ser palavras inteiras, partes de palavras ou sinais. Considere a frase:

> *Os alunos do Inteli são os futuros líderes brasileiros em Tecnologia*

&emsp;Ela é dividida em 12 tokens (posições 0 a 11), cada um associado a um vetor de embedding. Ferramentas como o tokenizador da OpenAI (platform.openai.com/tokenizer) mostram como um texto real é dividido.

### 3.2 Exemplo de embedding com eixos interpretáveis

&emsp;Para ilustrar, cada token da frase recebe um vetor de duas dimensões:

- **Eixo horizontal (Foco Semântico):** Função (−1) ↔ Conteúdo (+1);
- **Eixo vertical (Especificidade do Contexto):** Universal (−1) ↔ Específico (+1).

| Grupo | Tokens | Vetores aproximados | Interpretação |
|---|---|---|---|
| Palavras de função | Os, do, são, em | (−1; −0,5) a (−1; −0,8) | Gramaticais e universais |
| Conteúdo específico | Inteli, brasileiros, Tecnologia | (1; 1), (1; 0,9), (1; 0,8) | Carregam significado e são específicas |
| Conteúdo geral | líderes, alunos, futuros | (1; −0,8), (1; −0,9), (1; −1) | Carregam significado, mas são mais genéricas |

&emsp;Palavras de mesma natureza se agrupam no mesmo quadrante. É exatamente essa organização geométrica que permite comparar palavras por meio de operações vetoriais.

### 3.3 Custo por token

&emsp;Como os modelos cobram e processam por token, até palavras como "por favor" e "obrigado" têm custo. Estima-se que seria preciso dizer "obrigado" cerca de 200.000 vezes para custar US$ 1 no GPT-4o. Individualmente é pouco, mas em escala global o custo energético se acumula.

## 4. Do RNN/LSTM ao Transformer

### 4.1 Limitações dos modelos sequenciais

&emsp;Modelos *Seq2Seq* tradicionais usam redes recorrentes (como LSTM), que processam um token por vez e acumulam a memória em um estado oculto. Isso traz três problemas:

1. **Viés de contexto próximo:** palavras do início da frase perdem peso em relação às últimas;
2. **Contexto de tamanho fixo:** toda a frase é comprimida em um estado oculto de tamanho fixo;
3. **Processamento sequencial:** cada token depende do anterior, o que impede a paralelização eficiente em GPUs.

### 4.2 A proposta do Transformer

&emsp;O Transformer elimina a recorrência e usa a **autoatenção** (*self-attention*): todas as palavras da frase são comparadas com todas as outras **ao mesmo tempo**. Isso captura relações de longo alcance e permite processamento massivamente paralelo.

&emsp;A arquitetura original tem um **Encoder** e um **Decoder**, cada um com 6 camadas, compostas por autoatenção, redes *feed-forward*, conexões residuais e codificação posicional.

## 5. Mecanismo de autoatenção: a matemática passo a passo

### 5.1 Exemplo base: vestuário e esportes

&emsp;Para entender a atenção, considere um exemplo pequeno em que cada palavra é um vetor em duas dimensões: **Vestuário** (eixo x) e **Esportes** (eixo y).

| Palavra | Vestuário | Esportes |
|---|---:|---:|
| Futebol | 0 | 1 |
| Bermuda | 1 | 0 |
| Camiseta | 1 | 0 |
| Boné | 0,8 | 0 |
| Relógio | 0,5 | 0 |
| Tênis | 0,5 | 0,5 |

&emsp;Empilhando esses vetores, obtém-se a matriz de embeddings **E**, de dimensão **6 × 2** (6 tokens, 2 dimensões). A palavra **Tênis** é ambígua: ela é ao mesmo tempo vestuário e esporte.

### 5.2 Query, Key e Value

&emsp;Cada token desempenha três papéis:

- **Query (Q):** a "pergunta" que o token faz ao contexto: *com quem eu me relaciono?*
- **Key (K):** o "perfil" que o token oferece para ser comparado com as perguntas;
- **Value (V):** a informação que o token entrega quando é considerado relevante.

&emsp;Neste exemplo simplificado, **Q = K = V = E**. Em modelos reais, cada um é obtido multiplicando o embedding por uma matriz aprendida: \(Q = EW_Q\), \(K = EW_K\), \(V = EW_V\).

### 5.3 Passo 1: produto escalar \(Q \cdot K^T\)

&emsp;Multiplica-se **Q (6 × 2)** por **Kᵀ (2 × 6)**, obtendo uma matriz **6 × 6**. Cada célula `(i, j)` é o produto escalar entre o token *i* e o token *j*, que mede o **alinhamento** entre eles: quanto maior o valor, mais os vetores apontam na mesma direção.

&emsp;No exemplo, Bermuda · Camiseta = 1 (mesma direção), enquanto Futebol · Bermuda = 0 (perpendiculares, sem relação). Tênis tem alinhamento 0,5 com Futebol **e** com Bermuda.

### 5.4 Passo 2: escala por \(\sqrt{d_k}\)

&emsp;Divide-se a matriz por \(\sqrt{d_k}\), em que \(d_k\) é a dimensão das chaves (aqui, \(d = 2\), então \(\sqrt{2} \approx 1{,}41\)). Assim, um valor 1 vira ≈ 0,71.

&emsp;O motivo: em dimensões altas, os produtos escalares crescem muito, empurrando a softmax para regiões saturadas, com gradientes muito pequenos. A escala mantém os valores em uma faixa estável.

### 5.5 Passo 3: Softmax

&emsp;Aplica-se a softmax a cada linha da matriz escalada. Cada linha passa a ser uma distribuição de probabilidades (valores entre 0 e 1 que somam 1), chamada de **padrão de atenção**. Ela indica **quanto cada token deve "prestar atenção" em cada outro token**.

&emsp;Exemplo (linha de Futebol): ≈ 0,27 em si mesmo, ≈ 0,19 em Tênis e ≈ 0,13 em cada peça de vestuário. Ou seja, Futebol presta mais atenção a Tênis do que a Bermuda.

### 5.6 Passo 4: multiplicação por V

&emsp;Multiplica-se a matriz de atenção **(6 × 6)** por **V (6 × 2)**, obtendo uma nova matriz **6 × 2**: os **embeddings contextualizados**. Cada novo vetor é uma média ponderada dos vetores de todos os tokens, com pesos dados pela atenção.

### 5.7 A fórmula completa

&emsp;Todo o processo é resumido na equação do artigo original (*Scaled Dot-Product Attention*):

\[
\text{Attention}(Q,K,V) = \text{softmax}\left(\frac{QK^T}{\sqrt{d_k}}\right)V
\]

### 5.8 O resultado geométrico

| Palavra | Antes | Depois da atenção |
|---|---|---|
| Futebol | (0; 1) | (0,538; 0,368) |
| Bermuda | (1; 0) | (0,713; 0,177) |
| Camiseta | (1; 0) | (0,713; 0,177) |
| Boné | (0,8; 0) | (0,698; 0,190) |
| Relógio | (0,5; 0) | (0,675; 0,211) |
| Tênis | (0,5; 0,5) | (0,635; 0,260) |

&emsp;Depois da atenção, todos os vetores se aproximam uns dos outros: cada palavra "absorve" um pouco do contexto da frase. Futebol, que estava puramente no eixo de esportes, se inclina para vestuário porque está em uma frase cheia de roupas. As palavras de vestuário ganham um pouco de componente esportivo. Esse é o efeito central da atenção: **o significado de cada palavra passa a depender das palavras ao seu redor**.

### 5.9 Pontos de atenção sobre a matriz

- **Custo quadrático:** a matriz de atenção tem tamanho N × N, então o custo cresce com o quadrado do comprimento do contexto (\(O(N^2)\)).
- **Mascaramento:** em modelos que geram texto (como o GPT), um token não pode olhar para tokens futuros. Essas posições recebem \(-\infty\) antes da softmax, o que as zera.
- **Atenção multi-cabeça:** vários conjuntos de \(W_Q, W_K, W_V\) rodam em paralelo, cada um capturando um tipo de relação (gramatical, semântica etc.). O GPT-3, por exemplo, usa 96 cabeças por bloco e 96 camadas.
- **Atenção cruzada:** em tradução, as queries vêm de uma sequência (ex.: idioma de destino) e as keys/values de outra (idioma de origem).

## 6. Codificação posicional (Positional Encoding)

### 6.1 O problema

&emsp;Como a autoatenção processa todos os tokens ao mesmo tempo, ela **não sabe a ordem das palavras**. Sem informação de posição, "o cachorro mordeu o homem" e "o homem mordeu o cachorro" seriam idênticos. A solução é **somar** a cada embedding um vetor que codifica sua posição.

### 6.2 A fórmula

&emsp;Para a posição `pos` e o índice de dimensão `i`, com dimensão do embedding `d`:

\[
\theta = \frac{pos}{10000^{2i/d}}, \qquad 0 \le i \le \frac{d}{2} - 1
\]

\[
PE_{(pos,\,2i)} = \sin(\theta), \qquad PE_{(pos,\,2i+1)} = \cos(\theta)
\]

&emsp;Cada par de dimensões recebe um seno e um cosseno de mesma frequência. Pares diferentes usam frequências diferentes.

### 6.3 Exemplo com d = 2

&emsp;Com \(d = 2\), só existe \(i = 0\), então \(\theta = pos\).

- Posição 0 ("Os"): \(\theta = 0\) → \((\sin 0, \cos 0) = (0, 1)\);
- Posição 1 ("alunos"): \(\theta = 1\) → \((0{,}84;\ 0{,}54)\);
- e assim por diante até a posição 11.

&emsp;O vetor posicional é somado ao embedding de cada token: **embedding final = embedding semântico + encoding posicional**.

### 6.4 Exemplo com d = 4

&emsp;Com \(d = 4\), existem \(i \in \{0, 1\}\):

- \(i = 0\): \(\theta = pos / 10000^{0} = pos\) (frequência alta, varia rápido);
- \(i = 1\): \(\theta = pos / 10000^{2/4} = pos / 100\) (frequência baixa, varia devagar).

&emsp;Essa combinação de frequências funciona como os ponteiros de um relógio: dimensões rápidas distinguem posições vizinhas e dimensões lentas distinguem posições distantes. Assim, cada posição recebe uma "assinatura" única.

## 7. Fluxo completo de um bloco de atenção

1. **Texto** é dividido em **tokens**;
2. Cada token vira um **embedding** (vetor denso);
3. Soma-se o **encoding posicional**;
4. Calculam-se **Q, K e V**;
5. Calcula-se \(QK^T\) (alinhamento entre todos os pares);
6. Divide-se por \(\sqrt{d_k}\) (estabilidade);
7. Aplica-se **Softmax** (padrão de atenção);
8. Multiplica-se por **V** (embeddings contextualizados);
9. O resultado segue para as próximas camadas, que refinam o contexto cada vez mais, até a previsão do próximo token.

## 8. Conceitos que você precisa dominar

- **Token:** unidade mínima em que o texto é dividido.
- **Word embedding:** vetor denso que representa o significado de um token.
- **Dimensão do embedding (d):** número de eixos usados para representar cada token.
- **Produto escalar:** mede o alinhamento entre dois vetores.
- **Query, Key, Value:** papéis de pergunta, perfil e conteúdo de cada token na atenção.
- **Escala \(\sqrt{d_k}\):** evita saturação da softmax em dimensões altas.
- **Softmax:** transforma pontuações em probabilidades que somam 1.
- **Padrão de atenção:** matriz N × N que diz quanto cada token olha para cada outro.
- **Embedding contextualizado:** vetor de saída da atenção, ajustado pelo contexto.
- **Autoatenção:** atenção em que Q, K e V vêm da mesma sequência.
- **Atenção cruzada:** atenção entre duas sequências diferentes.
- **Multi-head attention:** várias cabeças de atenção em paralelo.
- **Mascaramento:** impede que um token veja tokens futuros.
- **Positional encoding:** vetor de senos e cossenos somado ao embedding para indicar a posição.

## 9. Resumo geral

&emsp;Palavras podem ser representadas como vetores. Os *word embeddings* posicionam palavras em um espaço de muitas dimensões, em que proximidade geométrica significa proximidade de significado.

&emsp;O problema é que um embedding isolado não conhece o contexto. O mecanismo de atenção resolve isso comparando todos os tokens entre si por produto escalar (\(QK^T\)), normalizando com \(\sqrt{d_k}\) e softmax, e recombinando os valores (V) segundo esses pesos. O resultado é um novo conjunto de vetores, em que cada palavra carrega informação das demais.

&emsp;Como a atenção processa tudo em paralelo, a ordem das palavras precisa ser injetada à parte, por meio da codificação posicional com senos e cossenos.

&emsp;Essa combinação de embeddings, atenção e posição é a base dos Transformers, que viabilizou modelos como o GPT. Seu custo energético, financeiro e social, porém, exige que a tecnologia seja pensada sob a ótica do desenvolvimento sustentável.

### Sequência mental para memorizar

**Texto → tokens → embeddings + posição → Q, K, V → \(QK^T\) → ÷ \(\sqrt{d_k}\) → Softmax → × V → embeddings contextualizados.**