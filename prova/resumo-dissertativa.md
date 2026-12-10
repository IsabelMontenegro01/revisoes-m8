# Resumo para a prova dissertativa (design de um sistema)

> Recorte dos seus resumos: só o que o professor disse que cai na dissertativa.
> **A** (Jeff): modelo de linguagem · **B** (Murilo + Fabi): caminhos · **C** (Fabi): navegação e decisões (parecido com o labirinto).
> Ficaram de fora: pré-processamento detalhado (stemming, BPE), contagem de parâmetros em Keras, DFS, PRM/RRT, maldição da dimensionalidade, OctoMap, detalhes de Euler/quaternion.

## Como responder uma dissertativa de design de sistema
1. **Defina o que é "bom"** (menor distância? menor tempo? menor risco?) antes de escolher o algoritmo.
2. **Escolha e justifique** (por que esse e não o outro?). Toda escolha tem um **trade-off**: nomeie-o.
3. **Valide com dados**: custo igual ao ótimo? divergências do mapa? nós expandidos?
4. **Diga o que mudaria** se a condição mudasse (mapa dinâmico, robô real, limite de bateria).

---
# PARTE A: Modelo de linguagem (Jeff)

## A.1 Texto vira número: token, corpus, BoW
&emsp;Antes de estudar as duas técnicas, guarde dois conceitos:

- **Token:** uma unidade de texto, geralmente uma palavra. Na frase "gosto de café", temos três tokens.
- **Corpus:** conjunto de textos que estamos analisando. Se tivermos quatro avaliações de uma cafeteria, as quatro juntas formam o corpus.

##### 1.1. Tokenização

&emsp;Dividir um texto em partes menores chamadas tokens.

#### 2. Bag of Words (BoW, ou saco de palavras): transformando textos em tabelas

&emsp;Agora chegamos à primeira representação numérica que prepara o terreno para TF-IDF.

&emsp;Representar cada texto contando quantas vezes cada palavra aparece nele.

&emsp;Imagine dois textos:

- Documento 1: "gosto de café".
- Documento 2: "gosto de chá".

&emsp;Nosso vocabulário é:

&emsp;["café", "chá", "de", "gosto"]

&emsp;Podemos construir uma tabela:

| Documento | café | chá | de | gosto |
| :--- | :--- | :--- | :--- | :--- |
| 1 | 1 | 0 | 1 | 1 |
| 2 | 0 | 1 | 1 | 1 |

&emsp;Essa tabela é chamada de matriz documento × termo.

- Cada linha representa um documento.
- Cada coluna representa uma palavra.
- Cada célula representa quantas vezes aquela palavra aparece no documento.

&emsp;Isso também é chamado de TF (Term Frequency) quando estamos considerando a contagem da palavra em cada texto.

> &emsp;Limitação: BoW não considera a ordem das palavras.

## A.2 TF-IDF
&emsp;Técnica que atribui um peso para cada palavra de cada documento.

&emsp;A pergunta que ele tenta responder é:

&emsp;Quais palavras são mais importantes para identificar ou diferenciar este texto dos demais?

&emsp;Pense em duas situações:

- Uma palavra aparece muitas vezes em um documento.
- Uma palavra aparece em poucos documentos do corpus.

&emsp;As duas situações são relevantes, mas de maneiras diferentes.

&emsp;O TF-IDF combina essas duas informações.

##### 3.1. TF: Term Frequency (Frequência do termo)

&emsp;É a quantidade de vezes que uma palavra aparece em determinado documento.

&emsp;Exemplo:

&emsp;Documento:

&emsp;"Eu gosto de café. Café é muito bom."

| Palavra | TF |
| :--- | :--- |
| eu | 1 |
| gosto | 1 |
| de | 1 |
| café | 2 |
| é | 1 |
| muito | 1 |
| bom | 1 |

&emsp;A palavra café tem TF = 2 porque aparece duas vezes.

&emsp;Na atividade do professor, o TF é simplesmente a contagem absoluta, sem divisão pelo tamanho do documento.

##### 3.2. DF: Document Frequency

&emsp;Agora imagine que temos quatro documentos.

&emsp;O DF responde:

&emsp;Em quantos documentos diferentes essa palavra aparece?

&emsp;Não importa quantas vezes ela aparece dentro de cada documento. Importa em quantos documentos ela está presente.

&emsp;Exemplo:

| Documento | café | leite |
| :--- | :--- | :--- |
| 1 | 2 | 1 |
| 2 | 1 | 0 |
| 3 | 3 | 0 |
| 4 | 1 | 0 |

&emsp;Temos:

- DF(café) = 4, porque café aparece nos quatro documentos.
- DF(leite) = 1, porque leite aparece somente no documento 1.

&emsp;Perceba a diferença:

- TF conta ocorrências dentro de um documento.
- DF conta documentos que contêm a palavra.

##### 3.3. IDF: Inverse Document Frequency (frequência inversa de documentos)

&emsp;A ideia é dar mais importância às palavras que aparecem em poucos documentos e menos importância às palavras que aparecem em quase todos.

&emsp;A fórmula utilizada pelo professor é:

$$IDF(t) = \log_2 \left( \frac{N}{DF(t)} \right)$$

&emsp;Onde:

- \(N\): quantidade total de documentos.
- \(DF(t)\): quantidade de documentos que contêm a palavra.
- \(\log_2\): logaritmo na base 2.

&emsp;Vamos entender o que acontece.

&emsp;Imagine que temos quatro documentos.

| DF | N / DF | IDF |
| :--- | :--- | :--- |
| 4 | 4/4 = 1 | 0 |
| 2 | 4/2 = 2 | 1 |
| 1 | 4/1 = 4 | 2 |

&emsp;Portanto:

- Se uma palavra aparece em todos os documentos, IDF = 0.
- Se aparece em metade dos documentos, IDF = 1.
- Se aparece em apenas um documento, IDF = 2.

**Por que uma palavra comum recebe peso zero?**

&emsp;Porque ela não ajuda a distinguir um documento dos outros.

&emsp;Imagine que todos os documentos de uma cafeteria falem sobre café. A palavra "café" aparece em todos eles.

&emsp;Saber que um documento contém a palavra café não ajuda a identificar qual avaliação estamos lendo.

&emsp;Já a palavra "canela", que pode aparecer em apenas uma avaliação, ajuda muito mais a diferenciá-la.

##### 3.4. TF-IDF: juntando as duas medidas

$$TFIDF(t,d) = TF(t,d) \times IDF(t)$$

- TF mede quantas vezes a palavra aparece naquele documento.
- IDF mede o quanto ela é rara no corpus.
- TF-IDF combina as duas coisas.

&emsp;Uma palavra terá peso alto quando aparecer bastante no documento e for relativamente rara no conjunto de documentos.

**Uma analogia**

&emsp;Imagine que você está tentando identificar qual aluno escreveu uma redação.

&emsp;Todos os alunos utilizam palavras como "o", "a", "de" e "que". Essas palavras não ajudam muito a identificar o autor.

&emsp;Mas imagine que apenas um aluno utiliza várias vezes a palavra "astronomia".

&emsp;Essa palavra é muito mais característica daquela redação.

&emsp;É justamente essa ideia que o TF-IDF tenta capturar.

## A.3 Similaridade de cosseno
&emsp;Ele mostra como podemos utilizar os vetores TF-IDF para comparar documentos e fazer buscas.

&emsp;Mas como comparamos dois vetores?

&emsp;Utilizamos a similaridade de cosseno.

&emsp;A ideia é medir o ângulo entre dois vetores:

- Cosseno próximo de 1: vetores apontam para direções semelhantes.
- Cosseno próximo de 0: vetores são aproximadamente perpendiculares.
- Cosseno próximo de -1: vetores apontam em direções opostas.

&emsp;A fórmula é por produto escalar.

&emsp;Isso é uma das ideias por trás dos sistemas de busca textual.

> **Fórmula (para escrever na prova):** cos(a,b) = (a·b) / (‖a‖ · ‖b‖). Vetores TF-IDF não têm valores negativos, então o cosseno entre documentos fica entre 0 e 1.

## A.4 Embedding e Word2Vec
#### 5. Word2Vec: ensinando o computador a representar palavras pelo contexto

&emsp;O TF-IDF responde:

&emsp;"Quais palavras são importantes para identificar este documento?"

&emsp;O Word2Vec tenta responder outra pergunta:

**Como representar uma palavra numericamente de modo que palavras utilizadas em contextos semelhantes tenham vetores semelhantes?**

##### 5.1. A ideia da hipótese distribucional

&emsp;De forma simplificada:

&emsp;Palavras que aparecem em contextos semelhantes tendem a ter significados ou funções semelhantes.

&emsp;Vamos imaginar estas frases:

- Eu bebi café quente.
- Eu bebi chá quente.
- Eu bebi leite quente.

&emsp;Observe:

&emsp;A palavra café aparece próxima de "bebi" e "quente".

&emsp;A palavra chá também aparece próxima de "bebi" e "quente".

&emsp;A palavra leite também poderia aparecer nos mesmos contextos.

&emsp;Mesmo que o computador não saiba o que é café ou chá, ele consegue perceber que essas palavras são utilizadas de maneira semelhante.

&emsp;É essa informação que o Word2Vec tenta aprender.

##### 5.2. O que é um embedding?

&emsp;Representação de uma palavra por meio de um vetor numérico.

&emsp;Os embeddings podem possuir dezenas, centenas ou milhares de dimensões.

&emsp;E o computador não recebe uma definição pronta de cada palavra. Ele aprende os números durante o treinamento.

##### 5.3. Como o Word2Vec aprende?

&emsp;A ideia é treinar uma rede neural para prever relações entre palavras.

&emsp;Exemplo:

- bebi café quente.
- bebi chá quente.
- bebi xurupa quente.

&emsp;Xurupa é uma palavra inventada. Não sabemos o que significa.

&emsp;Entretanto, ela aparece exatamente no mesmo contexto de café e chá.

&emsp;A hipótese é que, durante o treinamento, o Word2Vec perceba que xurupa possui um comportamento contextual semelhante ao de café e chá.

&emsp;Para entender isso, precisamos aprender quatro conceitos.

**A. Janela de contexto (window)**

&emsp;A janela define quantas palavras ao redor de uma palavra serão consideradas como contexto.

&emsp;Exemplo:

&emsp;"bebi café quente"

&emsp;Com janela 1:

- Contexto de bebi: café.
- Contexto de café: bebi e quente.
- Contexto de quente: café.

&emsp;Se aumentarmos a janela para 2, poderíamos considerar palavras ainda mais distantes.

&emsp;Portanto, o tamanho da janela influencia quais relações o modelo aprende.

**B. Pares de treinamento**

&emsp;No Word2Vec, transformamos as frases em exemplos de treinamento.

&emsp;Com janela 1, a frase:

&emsp;"bebi café quente"

&emsp;Gera:

| Entrada | Contexto |
| :--- | :--- |
| bebi | café |
| café | bebi |
| café | quente |
| quente | café |

&emsp;Cada par é uma tarefa de aprendizado.

&emsp;Por exemplo:

&emsp;café → quente

&emsp;A rede recebe café e tenta prever quente.

&emsp;Se ela conseguir prever corretamente os contextos das palavras, estará aprendendo a estrutura de utilização dessas palavras.

**C. W_in e W_out**

&emsp;Essa é provavelmente a parte mais importante para entender os cálculos do exercício.

&emsp;O Word2Vec utiliza duas matrizes de pesos:

- \(W_{in}\): pesos utilizados para representar a palavra de entrada.
- \(W_{out}\): pesos utilizados para representar as palavras que podem ser previstas como saída.

&emsp;Cada palavra possui uma linha em cada matriz.

&emsp;Imagine que estamos usando apenas duas dimensões:

| Palavra | W_in (x, y) |
| :--- | :--- |
| café | (1, 2) |
| chá | (2, -1) |
| quente | (2, 1) |

&emsp;Esses valores são os pesos aprendidos pela rede.

&emsp;Quando recebemos café como entrada, pegamos seu vetor em \(W_{in}\).

&emsp;Para cada palavra possível de saída, usamos sua linha em \(W_{out}\).

**D. A rede calcula pontuações**

&emsp;A rede compara o vetor de entrada com cada possível saída usando o produto escalar.

&emsp;A fórmula é:

\[\text{pontuação}(i,j)=W_{in}(i)\cdot W_{out}(j)\]

&emsp;Com duas dimensões:

\[s=x_{in}x_{out}+y_{in}y_{out}\]

&emsp;Quanto maior a pontuação, maior a tendência de a rede prever aquela palavra.

&emsp;Mas precisamos transformar essas pontuações em probabilidades.

&emsp;Para isso, usamos a função Softmax:

\[P_j=\frac{e^{s_j}}{\sum_k e^{s_k}}\]

&emsp;O que ela faz?

1. Recebe as pontuações.
2. Aplica a exponencial em cada uma.
3. Divide cada resultado pela soma das exponenciais.

&emsp;O resultado é uma distribuição de probabilidades.

&emsp;Todas as probabilidades somadas precisam dar 1 (ou aproximadamente 1, devido ao arredondamento).

&emsp;Exemplo:

| Palavra | Probabilidade |
| :--- | :--- |
| bebi | 0,15 |
| café | 0,40 |
| chá | 0,15 |
| quente | 0,15 |
| xurupa | 0,15 |
| Total | 1,00 |

&emsp;Isso significa que, para aquela entrada, a rede está apostando mais em café.

&emsp;Mas, se o par de treinamento for café → quente, queremos que a probabilidade de quente aumente.

&emsp;É aí que entra o erro e a correção dos pesos.

**Insights dos exercícios**

&emsp;Época é uma passagem completa pelo conjunto de exemplos de treinamento.

&emsp;Embedding de cada palavra é seu vetor na W_in depois do treinamento.

**Skip-gram**

&emsp;Arquitetura de receber uma palavra e tentar prever as palavras ao redor dela.

&emsp;Exemplo:

&emsp;"bebi um café quente"

&emsp;Se a entrada for café, a rede tenta prever palavras como "um" e "quente", considerando a janela de contexto.

```mermaid
graph TD
    classDef main fill:#0D1117,stroke:#30363D,stroke-width:1px,color:white;
    classDef context fill:#01241C,stroke:#033A2E,stroke-width:1px,color:white;

    A["<b>Palavra central</b><br>café"]:::main
    B{"Rede neural"}
    C["<b>Contexto</b><br>um"]:::context
    D["<b>Contexto</b><br>quente"]:::context

    A --> B
    B --> C
    B --> D
```

**CBOW (Continuous Bag of Words)**

&emsp;Aqui acontece o contrário:

&emsp;A rede recebe as palavras do contexto e tenta prever a palavra central.

&emsp;Exemplo:

&emsp;"bebi um ___ quente"

&emsp;O modelo recebe o contexto e tenta descobrir que a palavra central é café.

```mermaid
graph TD
    classDef context fill:#0D1117,stroke:#30363D,stroke-width:1px,color:white;
    classDef main fill:#01241C,stroke:#033A2E,stroke-width:1px,color:white;

    A["<b>Contexto</b><br>bebi"]:::context
    B["<b>Contexto</b><br>um"]:::context
    C["<b>Contexto</b><br>quente"]:::context

    D{"Rede neural"}

    E["<b>Palavra prevista</b><br>café"]:::main

    A --> D
    B --> D
    C --> D

    D --> E
```

&emsp;Diferenças:

| Skip-gram | CBOW |
| :--- | :--- |
| Entrada: palavra central | Entrada: palavras do contexto |
| Saída: palavras vizinhas | Saída: palavra central |
| Palavra → contexto | Contexto → palavra |

&emsp;Semelhanças: ambos aprendem embeddings a partir das relações entre palavras.

#### Comparação: TF-IDF versus Word2Vec

&emsp;Essa comparação é muito importante porque os dois assuntos têm objetivos relacionados, mas não são a mesma coisa.

| Característica | TF-IDF | Word2Vec |
| :--- | :--- | :--- |
| O que produz? | Pesos para palavras em documentos | Vetores para palavras |
| Como aprende? | Calcula frequências | Treina uma rede neural |
| Considera frequência? | Sim | Indiretamente, pelos exemplos |
| Considera contexto? | Não diretamente | Sim |
| Representa significado? | Não | Captura relações semânticas e sintáticas de maneira aproximada |
| Palavra fora do vocabulário | Não possui representação | Também não possui embedding aprendido |
| Exemplo de uso | Busca de documentos | Similaridade entre palavras |

&emsp;Vamos imaginar que temos:

- "Eu gosto de café."
- "Eu gosto de chá."

**Com TF-IDF:**

&emsp;O computador calcula o peso das palavras em cada documento.

&emsp;Ele pode identificar quais palavras ajudam a diferenciar as frases.

**Com Word2Vec:**

&emsp;O computador aprende que café e chá aparecem em contextos semelhantes.

&emsp;Por isso, seus embeddings podem ficar próximos.

**Uma diferença muito importante:**

&emsp;No TF-IDF, cada documento recebe um vetor de pesos das palavras.

&emsp;No Word2Vec, cada palavra recebe um vetor aprendido.

&emsp;É possível combinar as duas técnicas, mas elas não são intercambiáveis.

## A.5 RNN, LSTM, GRU (classificação de texto)
#### O que a RNN resolve

&emsp;Uma rede neural tradicional recebe uma entrada e produz uma saída. Porém, existem problemas em que a ordem das informações importa, como no processamento de frases.

&emsp;Tarefa: classificar uma frase como positiva (1) ou negativa (0).

| Frase | Classificação |
| :--- | :--- |
| o café já estava hoje aqui bom | 1 |
| o café já estava hoje aqui ruim | 0 |
| o café não estava hoje aqui bom | 0 |
| o café não estava hoje aqui ruim | 1 |

&emsp;Observe que a classificação depende da combinação de duas palavras: "não" e o adjetivo.

&emsp;A dificuldade é que, quando a rede chega ao adjetivo, ela não pode voltar para reler a frase. Precisa utilizar as informações que guardou durante a leitura.

&emsp;É justamente essa a ideia das redes recorrentes.

#### Como funciona uma RNN

&emsp;Consegue considerar o que apareceu anteriormente na frase enquanto lê as próximas palavras.

&emsp;RNN começa pela primeira palavra e vai percorrendo a frase na ordem. Ela não processa todas as palavras simultaneamente.

&emsp;Quando a RNN recebe a primeira palavra, ela faz duas coisas:

1. Recebe a representação numérica da palavra atual.
2. Atualiza seu estado interno/estado oculto (hidden state) - conjunto de números que representa as informações que a rede está carregando naquele momento.

##### Vamos acompanhar palavra por palavra

Exemplo: o café não estava bom

**Primeira palavra: “O”** ($h_0 \rightarrow h_1$)

&emsp;A rede recebe a representação numérica de “O”.

&emsp;Como é a primeira palavra, ainda não existe informação anterior da frase. Portanto, começamos com um estado inicial, geralmente zerado.

&emsp;A RNN combina a palavra atual com esse estado inicial e produz um novo estado.

&emsp;Estado inicial + palavra atual:

$$h_0 + \text{entrada de O} \rightarrow \mathbf{h_1}$$

&emsp;A rede não está simplesmente guardando a palavra “O”. Ela está transformando a informação recebida em um conjunto de números.

**Segunda palavra: “café”**

&emsp;Agora a rede recebe “café”.

&emsp;Mas existe uma diferença importante: ela não começa do zero novamente!

&emsp;Ela já possui o estado anterior, \(h_1\), produzido quando leu “O”.

&emsp;Então, combina:
- A representação numérica de “café”.
- O estado anterior \(h_1\).

&emsp;E produz um novo estado, \(h_2\).

&emsp;Estado anterior + palavra atual:

$$h_1 + \text{entrada de café} \rightarrow \mathbf{h_2}$$

\(h_2\) carrega informações resultantes da leitura de “O café”.

**Terceira palavra: “não”**

&emsp;A RNN recebe “não” e combina essa entrada com \(h_2\).

&emsp;O resultado é \(h_3\).

&emsp;Agora, o estado carrega informações da sequência “O café não”.

&emsp;A rede não precisa voltar até o começo da frase para consultar as palavras anteriores. Ela utiliza o estado que foi sendo atualizado ao longo da leitura.

$$h_2 + \text{entrada de não} \rightarrow \mathbf{h_3}$$

**Quarta palavra: “estava”**

&emsp;A rede recebe “estava” e combina com \(h_3\).

&emsp;Produz \(h_4\), que carrega informações resultantes da leitura de “O café não estava”.

$$h_3 + \text{entrada de estava} \rightarrow \mathbf{h_4}$$

**Quinta palavra: “bom”**

&emsp;Por último, recebe “bom” e combina com \(h_4\).

&emsp;Produz \(h_5\), o estado final da frase.

$$h_3 + \text{entrada de bom} \rightarrow \mathbf{h_5}$$

&emsp;O raciocínio é sempre o mesmo:

1. Recebe uma palavra.
2. Combina essa palavra com o estado anterior.
3. Calcula um novo estado.
4. Passa esse novo estado para a próxima etapa.

&emsp;RNN possui memória: carrega informações anteriores por meio do estado oculto.

##### Como ela sabe combinar essas informações?

&emsp;Matematicamente, uma RNN possui pesos (parâmetros) que determinam como a entrada atual e o estado anterior serão combinados. 

&emsp;Fórmula simplificada:

\[h_t = \tanh(W_x x_t + W_h h_{t-1} + b)\]

| Elemento | Significado |
| :--- | :--- |
| $x_t$ | Representação da palavra atual |
| $h_{t-1}$ | Estado anterior |
| $W_x$ | Pesos aplicados à entrada atual |
| $W_h$ | Pesos aplicados ao estado anterior |
| $b$ | Viés |
| $\tanh$ | Função de ativação |
| $h_t$ | Novo estado produzido |

&emsp;RNN aprende, durante o treinamento, os pesos que permitem combinar a palavra atual com as informações anteriores.

&emsp;O estado não guarda literalmente uma lista de palavras. Ele é um vetor numérico que representa informações aprendidas pela rede.

##### RNN é a mesma em todas as palavras

&emsp;Imagine que temos cinco palavras. Não são cinco redes diferentes. É a mesma célula RNN sendo utilizada cinco vezes, com os mesmos pesos.

&emsp;O que muda a cada etapa é:
- A palavra recebida.
- O estado anterior.
- O novo estado produzido.

&emsp;E existe uma diferença importante entre ler uma frase e treinar a rede:
- Durante a leitura, o estado muda a cada palavra.
- Durante o treinamento, os pesos são ajustados para melhorar as previsões.

&emsp;Quando uma frase nova começa, o estado é reiniciado. Mas os pesos aprendidos continuam os mesmos.

##### Embedding

&emsp;O texto inicialmente é representado por IDs numéricos.

&emsp;Por exemplo:

- `o` → 0
- `café` → 1
- `não` → 4

&emsp;O problema é que a RNN precisa receber um vetor para cada palavra, e não apenas um número que identifica a palavra.

&emsp;A camada Embedding transforma cada ID em um vetor de dimensão definida.

&emsp;Por exemplo, se a dimensão for 8, cada palavra será representada por um vetor com 8 números.

&emsp;Assim:

- Antes da `Embedding`: `(None, 13)`.
- Depois da `Embedding`: `(None, 13, 8)`.

##### SimpleRNN

&emsp;Recebe os vetores da Embedding, processa a sequência e mantém o estado recorrente.

&emsp;O número de unidades determina quantos números compõem esse estado.

##### Dense

&emsp;Recebe os números produzidos pela RNN e combina essas informações para gerar a classificação.

&emsp;No material, utiliza-se Dense(1) com ativação sigmoid.

&emsp;A função sigmoid transforma a saída em um valor entre 0 e 1, interpretado como probabilidade da frase pertencer à classe positiva.
- Resultado maior que 0,5: classificação positiva (1).
- Resultado menor ou igual a 0,5: classificação negativa (0).

###### O erro é utilizado para ajustar os pesos

&emsp;A rede compara sua previsão com a resposta correta e utiliza essa diferença para ajustar seus parâmetros.

1. **Entrada**
   “O café não estava bom”

   ↓

2. **RNN**
   Lê as palavras e atualiza os estados

   ↓

3. **Previsão**
   Probabilidade positiva = 0,80

   ↓

4. **Comparação com a resposta correta**
   Previsão: 0,80 | Resposta: 0
   **Erro**

   ↓

5. **Ajuste dos pesos**
   O treinamento modifica os parâmetros para reduzir o erro

&emsp;Esse processo acontece repetidamente com várias frases do conjunto de treinamento.

&emsp;A cada lote de exemplos, o algoritmo calcula o erro e ajusta os pesos para tentar melhorar as próximas previsões.

&emsp;Tecnicamente, esse ajuste utiliza o cálculo de gradientes e a retropropagação do erro ao longo da sequência (Backpropagation Through Time, ou BPTT).

###### Mas o que exatamente a rede aprende?

&emsp;Imagine que, após treinar com várias frases, a rede consiga identificar dois padrões:
- `bom` costuma indicar uma avaliação positiva.
- `não` pode inverter a interpretação da avaliação.

&emsp;Assim, ela pode aprender que:

| Combinação | Interpretação |
| :--- | :--- |
| `bom`, sem `não` | Positiva |
| `ruim`, sem `não` | Negativa |
| `não` + `bom` | Negativa |
| `não` + `ruim` | Positiva |

&emsp;Ela não precisa decorar cada frase inteira. O objetivo é ajustar os pesos de modo que as informações relevantes sejam representadas nos estados e utilizadas para produzir a classificação correta.

&emsp;Então, **aprender** é ajustar os parâmetros para que a rede consiga identificar padrões importantes nos dados e utilizá-los para realizar previsões.

###### Relação entre estado e pesos

&emsp;**Pesos**: são o que a rede aprendeu durante o treinamento.

&emsp;**Estado**: é a informação que a rede está carregando enquanto lê uma frase.

| Estado | Pesos (parâmetros) |
| :--- | :--- |
| Muda enquanto a RNN lê a frase | Mudam durante o treinamento |
| É atualizado a cada palavra | São ajustados a partir dos erros |
| Carrega informações da frase atual | Determinam como a rede processa as informações |
| Começa novamente quando chega outra frase | Permanecem após o treinamento |

&emsp;Por exemplo, depois de treinar, os pesos já podem ter aprendido a identificar a importância da palavra não. Quando uma nova frase chega, a RNN utiliza esses pesos para processar as palavras e atualizar seus estados.

###### RNN pode perder informações anteriores

&emsp;Dificuldade de preservar informações importantes quando a sequência fica muito longa.

&emsp;Exemplo: O café não estava [várias palavras] bom.

&emsp;A palavra `não` aparece no começo, mas o adjetivo que ela precisa influenciar aparece muito depois.

&emsp;A RNN depende do estado para carregar essa informação ao longo da sequência. Se não conseguir preservá-la adequadamente, pode chegar ao final sem representar corretamente a influência do `não`.

&emsp;A ideia é observar se a rede consegue continuar aprendendo a tarefa mesmo quando existe uma distância maior entre as palavras importantes.

### LSTM (Long Short-Term Memory )

&emsp;A LSTM é uma arquitetura de rede recorrente que mantém duas memórias durante a leitura de uma sequência:

- \(c\): memória de longo prazo, também chamada de cell state.
- \(h\): estado oculto, também chamado de hidden state, utilizado como saída da camada e também participa do cálculo das portas seguintes.

&emsp;As duas memórias são atualizadas a cada palavra processada.

&emsp;A LSTM também utiliza a mesma célula e os mesmos pesos em todas as palavras da frase.

&emsp;A principal diferença em relação à SimpleRNN é que a LSTM possui mecanismos chamados portas, que controlam o que deve ser esquecido, armazenado e utilizado.

#### 3 Portas da LSTM

&emsp;Três portas para controlar a memória \(c\).

&emsp;Cada porta produz valores entre 0 e 1:
- 0 significa fechada.
- 1 significa aberta.

| Porta | Função |
| :--- | :--- |
| Esquecer | Controla quanto da memória anterior continua armazenado. |
| Entrada | Controla quanto do novo valor será escrito na memória. |
| Saída | Controla quanto da memória $c$ será utilizado para produzir o estado $h$. |

**Porta de esquecer**
- Valor próximo de **0**: apaga a informação.
- Valor próximo de **1**: mantém a informação.

##### Atualização das memórias

\[c = esquecer \times c_{anterior}+ entrada \times valor\ novo\]

\[h = saída \times \tanh(c)\]

>As portas não são definidas manualmente. A própria célula calcula seus valores com base na palavra atual e no estado \(h\) anterior.

##### Comparação SimpleRNN x LSTM

&emsp;A SimpleRNN atualiza um único estado a cada palavra, combinando a entrada atual com o estado anterior.

&emsp;A LSTM mantém uma memória \(c\) e um estado \(h\), utilizando três portas para controlar o que é esquecido, armazenado e apresentado como saída.

### GRU (Gated Recurrent Unit)

&emsp;Uma arquitetura recorrente que, assim como a LSTM, utiliza portas para controlar o fluxo de informações.

&emsp;A diferença principal é que a GRU mantém uma única memória, representada por \(h\).

&emsp;Duas portas controlam como o estado é atualizado.

&emsp;A GRU procura combinar o controle de memória de uma arquitetura com portas com uma estrutura mais simples que a LSTM.

&emsp;Entretanto, ter menos componentes não significa necessariamente aprender mais rápido ou apresentar melhores resultados.

#### Como a GRU lê uma frase

&emsp;Assim como as outras redes recorrentes, a GRU lê uma palavra por vez.

&emsp;A cada palavra:
1. Recebe o vetor da palavra atual.
2. Considera o estado \(h\) anterior.
3. Calcula suas portas.
4. Atualiza o estado \(h\).
5. Passa o novo estado para a próxima palavra.

&emsp;A mesma célula e os mesmos pesos são utilizados em todas as palavras.

&emsp;A diferença em relação à SimpleRNN é que a GRU possui duas portas para controlar a atualização da memória.

#### As duas portas da GRU

&emsp;A GRU utiliza:
1. Porta de atualização (update gate).
2. Porta de reinício (reset gate).

&emsp;Cada porta produz um valor entre 0 e 1, utilizando a função sigmoid.

##### Porta de atualização

&emsp;Controla quanto do estado anterior será mantido e quanto será substituído pelo valor novo.

&emsp;Segundo a convenção apresentada no material:

- Valor próximo de 1: mantém o estado anterior.
- Valor próximo de 0: utiliza o valor novo.

&emsp;Essa porta controla simultaneamente a manutenção do passado e a incorporação de novas informações.

##### Porta de reinício

&emsp;Controla quanto do estado anterior participa do cálculo do valor novo.

- Valor próximo de 0: ignora o passado ao calcular o valor novo.
- Valor próximo de 1: utiliza o estado anterior normalmente.

## A.6 Seq2Seq e atenção
&emsp;Arquitetura utilizada quando queremos transformar uma sequência de entrada em outra sequência, que pode ter:
- Quantidade diferente de elementos.
- Ordem diferente.
- Palavras diferentes.
- Relações entre elementos que não são necessariamente posicionais.

&emsp;Exemplo: tradução de reclamações sobre pedidos de café.

1. **Entrada em português**
   o café quente do pedido dois cinco não estava bom

   ↓

2. **Saída em inglês**
   the hot coffee for order two five was not good

&emsp;A tradução não consiste em substituir cada palavra pela correspondente na mesma posição.

&emsp;Existem três particularidades:

1. Inversão da ordem: "café quente" vira "hot coffee".
2. Outra inversão: "não estava" vira "was not".
3. Uma palavra pode virar duas: "gelado" vira "ice cold".

Portanto, não podemos simplesmente utilizar uma rede que recebe uma palavra e produz sua tradução na mesma posição.

&emsp;Precisamos de uma arquitetura capaz de ler a frase inteira e produzir outra sequência, considerando o contexto.

### Arquitetura Encoder-Decoder

#### O que é o Encoder?

&emsp;O encoder é responsável por ler toda a frase de entrada e transformá-la em uma representação interna.

&emsp;No material, ele utiliza:

1. Embedding.
2. LSTM.

&emsp;O funcionamento é:

1. **Frase em português**
   IDs das palavras

   ↓

2. **Embedding**
   Transforma cada ID em um vetor.

   ↓

3. **LSTM**
   Lê a sequência inteira, palavra por palavra.

   ↓

4. **Estados finais: h e c**
   Representação da frase entregue ao decoder.

#### O que é o Decoder?

&emsp;O decoder é responsável por produzir a tradução em inglês, uma palavra por vez.

&emsp;Ele também utiliza:
1. Embedding.
2. LSTM.
3. Dense com softmax.

&emsp;A diferença é que sua LSTM começa com os estados finais do encoder.

&emsp;Além disso, recebe a palavra anterior em inglês.

1. **Palavra anterior em inglês**
   No primeiro passo, recebe `<ini>`.

   ↓

2. **Embedding**
   Transforma o ID em um vetor.

   ↓

3. **LSTM**
   Começa com h e c recebidos do encoder.

   ↓

4. **Dense + Softmax**
   Calcula uma probabilidade para cada palavra do vocabulário inglês.

   ↓

5. **Próxima palavra**
   A palavra escolhida volta como entrada do próximo passo.

&emsp;O encoder entrega seus estados finais:

\[h_{encoder},c_{encoder}\]

&emsp;O decoder recebe esses estados como estado inicial:

\[h_{decoder}^{(0)}=h_{encoder}/\]
\[c_{decoder}^{(0)}=c_{encoder}\]

### Mecanismo de Atenção (Attention)

#### Qual problema a atenção resolve?

&emsp;Até aqui, o decoder recebe do encoder somente os estados finais \(h\) e \(c\).

&emsp;Isso significa que o encoder precisa resumir a frase inteira em dois vetores.

&emsp;Imagine uma frase com 14 palavras e uma LSTM com 32 unidades.

&emsp;O encoder entrega:

- 32 números de \(h\).
- 32 números de \(c\).

&emsp;Total: 64 números para representar a frase inteira.

&emsp;Esse é um gargalo: o decoder precisa utilizar essa representação para produzir toda a tradução.

#### Como a atenção funciona?

&emsp;A atenção cria outro caminho entre o encoder e o decoder.

&emsp;Em vez de depender somente dos estados finais, o decoder pode consultar os estados do encoder correspondentes a todas as palavras do português.

&emsp;Assim, em cada passo da tradução, o decoder pode buscar as informações mais relevantes para produzir a próxima palavra.

##### Sem atenção

1. **Encoder**
   Lê todas as palavras.

   ↓

2. **Somente h e c finais**
   Um resumo da frase inteira.

   ↓

3. **Decoder**

##### Com atenção

1. **Encoder**
   Entrega h e c finais e os estados de todas as palavras.

   ↓

2. **Atenção**
   O decoder consulta os estados do encoder em cada passo.

   ↓

3. **Decoder**
   Recebe o contexto relevante para produzir a próxima palavra.

#### Resumo comparativo para memorizar

##### Encoder x Decoder

| Característica | Encoder | Decoder |
| :--- | :--- | :--- |
| Função | Ler a sequência de entrada | Produzir a sequência de saída |
| Entrada | Português | Palavra anterior em inglês |
| Embedding | Vocabulário português | Vocabulário inglês |
| Camada recorrente | LSTM | LSTM |
| Estado | Produz $h$ e $c$ finais | Começa com $h$ e $c$ do encoder |
| Saída | Representações da entrada | Estados utilizados para prever palavras |

##### Seq2Seq sem atenção x com atenção

| Característica | Sem atenção | Com atenção |
| :--- | :--- | :--- |
| Informação do encoder | Estados finais $h$ e $c$ | Estados finais e estados de todas as palavras |
| Consulta às palavras de entrada | Não diretamente | Sim, em cada passo |
| Contexto | Apenas o resumo final | Contexto calculado a cada passo |
| Camada Attention | Não | Sim |
| Entrada da Dense | Estado do decoder | Estado do decoder concatenado ao contexto |

>`Seed` é uma semente utilizada para controlar a geração de números aleatórios. Em redes neurais, ela é frequentemente utilizada para inicializar os pesos de maneira reproduzível.

## A.7 Transformer, GPT e LLMs
#### 1. Transformer: visão geral

##### 1.1 Por que surgiu o Transformer?

&emsp;Antes dos Transformers, as principais arquiteturas de processamento de linguagem natural eram as **RNNs (Redes Neurais Recorrentes)**, incluindo **LSTM** e **GRU**. Elas processavam a sequência de forma recorrente, um elemento por vez, guardando informações dos elementos anteriores em um estado interno.

&emsp;Isso trazia três limitações:

- **Processamento sequencial:** era difícil processar todos os elementos ao mesmo tempo;
- **Dependência de informações anteriores:** a informação precisava ser passada de um elemento para o próximo;
- **Dificuldade com dependências distantes:** mesmo com LSTM e GRU, relações entre palavras muito distantes eram difíceis de preservar.

&emsp;O Transformer resolve essas limitações com o mecanismo de **atenção (*Attention*)**. Sua principal inovação é permitir que cada palavra analise **diretamente** as outras palavras da sequência, identificando quais são relevantes para o seu contexto.

&emsp;**Ideia central:** em vez de depender de uma cadeia de estados recorrentes, o Transformer usa atenção para relacionar diretamente os elementos da sequência.

##### 1.2 Abstração do funcionamento

&emsp;Considere a frase: *"Maria entregou o livro para Ana porque ela precisava estudar."*

&emsp;Para interpretar "ela", o modelo precisa descobrir a qual pessoa o pronome se refere. Com a atenção, ele atribui diferentes níveis de importância a cada palavra da frase. Assim, uma palavra nunca é interpretada isoladamente: **sua representação é enriquecida pelas informações relevantes do restante do contexto**.

#### 2. Embeddings e representação das palavras

&emsp;Antes de ser processada, cada palavra precisa virar número. Isso é feito pelos **embeddings**: cada **token** (palavra ou parte de palavra) é convertido em um vetor numérico que representa características aprendidas no treinamento.

- "gato" → vetor numérico;
- "cachorro" → outro vetor numérico;
- "carro" → outro vetor numérico.

&emsp;Palavras que aparecem em contextos semelhantes tendem a ter representações próximas.

&emsp;**Por que isso é necessário?** Redes neurais trabalham com números, não com palavras. Os embeddings transformam tokens em algo que pode ser processado matematicamente.

&emsp;**O problema:** o embedding representa **o que** é o token, mas não **onde** ele está na frase. Por isso, o Transformer precisa da codificação posicional.

#### 3. Codificação posicional (Positional Encoding)

##### 3.1 Por que precisamos representar a posição?

&emsp;O mecanismo de atenção, sozinho, **não tem noção de ordem** das palavras. Compare:

- "O cachorro mordeu o homem.";
- "O homem mordeu o cachorro."

&emsp;As palavras são praticamente as mesmas, mas o significado é completamente diferente. A solução original é a **codificação posicional**, somada ao embedding de cada token:

**Representação inicial = Embedding + Positional Encoding**

&emsp;Assim, cada token carrega duas informações:

- **O que é:** informação semântica, dada pelo embedding;
- **Onde está:** informação de posição, dada pela codificação posicional.

##### 3.2 Por que utilizar seno e cosseno?

&emsp;A arquitetura original usa **funções senoidais** (seno e cosseno com diferentes frequências) para criar padrões numéricos distintos para cada posição.

- **Senoides que variam rápido:** representam diferenças de posição mais locais;
- **Senoides que variam devagar:** representam padrões que mudam ao longo de posições maiores;
- **A combinação das frequências:** cria uma representação que diferencia cada índice da sequência.

##### 3.3 O que significa utilizar diferentes frequências?

&emsp;Imagine duas ondas: uma completa vários ciclos rapidamente, a outra demora muito mais para completar um. Cada posição da sequência recebe valores retirados dessas ondas. Combinando várias senoides e cossenoides, o modelo cria uma **assinatura numérica para cada posição**, sem precisar aprender um vetor separado para cada índice.

&emsp;**Atenção:** a senoide **não** representa o significado da palavra. Ela representa apenas sua **posição** na sequência.

##### 3.4 Relação com harmonização

&emsp;Pense em uma música: uma nota isolada tem uma frequência, mas a combinação de várias frequências produz uma estrutura mais rica. No Transformer acontece algo parecido: diferentes ondas se combinam para formar a representação posicional, e essa combinação permite distinguir posições e representar a distância entre elas.

&emsp;Não é preciso entender a teoria física de harmônicos. O importante é: **a combinação de frequências diferentes gera uma representação posicional mais rica do que uma única onda**. (A harmonização é uma analogia; as senoides não são necessariamente harmônicos musicais entre si.)

##### 3.5 O que acontece depois?

&emsp;O vetor resultante (embedding + codificação posicional) segue para as camadas do Transformer, que passam a trabalhar com a informação da palavra **e** de sua localização.

#### 4. Attention: mecanismo de atenção

##### 4.1 O que é Attention?

&emsp;**Atenção** é o mecanismo que permite ao modelo identificar quais palavras são mais relevantes para interpretar um determinado token. Em vez de tratar todas igualmente, o modelo atribui **pesos diferentes** a cada informação.

&emsp;No exemplo *"Maria entregou o livro para Ana porque ela precisava estudar"*, ao processar "ela", o modelo pode dar mais atenção a "Ana" do que a "livro". Assim, a representação de cada token passa a incorporar informações de outros tokens.

##### 4.2 Self-Attention

&emsp;**Self-Attention** é quando uma palavra direciona sua atenção para outras palavras **da mesma sequência**. O termo *self* indica justamente isso: a atenção acontece dentro da própria entrada.

&emsp;**A vantagem:** uma palavra pode se relacionar diretamente com outra muito distante, sem que a informação precise passar por todos os elementos intermediários, como acontecia nas RNNs.

##### 4.3 Query, Key e Value (Q, K e V)

&emsp;Para fazer a atenção, a representação de cada token é transformada em três vetores:

| Vetor | Função | Analogia da biblioteca |
|---|---|---|
| **Query (Q)** | O que o token está procurando | O assunto que você procura |
| **Key (K)** | As características que indicam se aquele token é relevante para uma consulta | As informações que identificam o conteúdo de cada livro |
| **Value (V)** | A informação que será usada se o token receber atenção | O conteúdo do livro que você efetivamente consulta |

&emsp;O modelo compara a **Query** de um token com as **Keys** dos outros para decidir o que merece mais atenção e, depois, usa os **Values** correspondentes para construir uma representação enriquecida.

&emsp;**Não é preciso decorar como as matrizes Q, K e V são calculadas.** O importante é entender a função de cada uma.

##### 4.4 Como os pesos de atenção são calculados?

&emsp;O modelo compara Q e K por meio do **produto escalar**: quanto maior a compatibilidade entre os vetores, maior tende a ser o peso. Depois, a função **Softmax** transforma essas pontuações em pesos normalizados, que definem quanto cada Value contribui para o resultado.

1. Gerar Q, K e V;
2. Comparar a Q com as K dos outros tokens;
3. Calcular os pesos de atenção com Softmax;
4. Multiplicar os pesos pelos respectivos V;
5. Somar as informações ponderadas para gerar a nova representação.

&emsp;O modelo **não copia** as informações das outras palavras: ele as **combina de acordo com a relevância** de cada uma.

##### 4.5 Multi-Head Attention

&emsp;Se uma atenção já relaciona as palavras, por que usar várias? Porque **diferentes relações podem ser importantes ao mesmo tempo**.

&emsp;O **Multi-Head Attention** usa várias cabeças de atenção (*attention heads*) em paralelo, cada uma com seus próprios parâmetros. Diferentes cabeças podem aprender a observar:

- relações entre pronomes e seus referentes;
- relações entre verbos e sujeitos;
- relações entre palavras semanticamente próximas;
- informações relevantes em diferentes partes da frase.

&emsp;Os resultados das cabeças são **concatenados** e passam por uma transformação que gera uma representação conjunta.

&emsp;**Ideia para guardar:** cada cabeça analisa um padrão de relacionamento diferente, e a combinação captura vários aspectos do contexto simultaneamente.

#### 5. Transformer Block: estrutura interna

&emsp;O Transformer não é só atenção. Seus componentes se organizam no **Transformer Block**, que contém:

1. Multi-Head Attention;
2. Feedforward Neural Network;
3. Residual Connections;
4. Layer Normalization.

##### 5.1 Feedforward Neural Network

&emsp;Depois que a atenção combina as informações dos tokens, cada representação passa por uma rede **Feedforward**, que transforma e processa a informação de cada token, extraindo características mais complexas.

| Componente | O que faz |
|---|---|
| **Attention** | Permite que os tokens **troquem informações entre si** |
| **Feedforward** | Processa **individualmente** a representação de cada token |

##### 5.2 Residual Connections

&emsp;As **conexões residuais** preservam a informação original. Em vez de substituir a entrada pelo resultado da camada, o modelo **soma** os dois:

**Saída = Entrada + Transformação**

&emsp;Isso preserva informações e facilita o treinamento de redes profundas, reduzindo problemas no fluxo do gradiente.

&emsp;**Abstração:** o modelo não precisa descartar o que já sabia para incorporar algo novo; ele mantém a representação anterior e adiciona o resultado do processamento.

##### 5.3 Layer Normalization

&emsp;A **Layer Normalization** normaliza os valores da representação de cada token, mantendo a escala das ativações mais estável. Isso torna o aprendizado mais estável e eficiente. Não é preciso aprofundar o cálculo.

##### 5.4 Como os componentes trabalham juntos?

&emsp;O fluxo simplificado de um bloco é:

1. Recebe a representação dos tokens;
2. Aplica Layer Normalization;
3. Executa o Multi-Head Attention para incorporar o contexto relevante;
4. Soma o resultado à representação anterior (conexão residual);
5. Aplica Layer Normalization novamente;
6. Executa a rede Feedforward;
7. Soma novamente o resultado à representação anterior.

&emsp;**Por que empilhar vários blocos?** Cada camada transforma progressivamente as representações, permitindo aprender relações e padrões cada vez mais complexos.

#### 6. Masking: impedindo o acesso ao futuro

&emsp;Nos modelos GPT, o texto é gerado da esquerda para a direita, **um token por vez**. Na frase *"O cachorro correu pelo parque."*, ao prever "correu", o modelo não pode usar "pelo parque", porque essas palavras ainda não foram geradas.

&emsp;Para isso existe a **máscara causal (*Causal Mask*)**, que impede um token de acessar posições futuras:

| Token sendo processado | Pode acessar |
|---|---|
| O | O |
| cachorro | O, cachorro |
| correu | O, cachorro, correu |
| pelo | O, cachorro, correu, pelo |

&emsp;**Por que isso é importante?** Sem a máscara, o modelo "colaria" a resposta no treinamento, pois veria os tokens futuros. A máscara garante que o treinamento siga o mesmo princípio da geração de texto.

#### 7. Arquitetura GPT e Large Language Models (LLMs)

##### 7.1 O que é GPT?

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

##### 7.2 Como o GPT funciona?

1. **Entrada:** o texto é dividido em tokens;
2. **Embedding:** cada token vira um vetor numérico;
3. **Positional Encoding:** a posição é incorporada à representação;
4. **Transformer Blocks:** atenção e Feedforward processam o contexto;
5. **Language Modeling Head:** transforma a representação final em pontuações para os possíveis próximos tokens;
6. **Softmax:** converte as pontuações em probabilidades;
7. **Decoding:** seleciona o próximo token;
8. **Repetição:** o token escolhido entra na sequência para a próxima previsão.

##### 7.3 O que é Language Modeling Head?

&emsp;É a parte final que transforma a representação do Transformer em uma **distribuição de probabilidades sobre o vocabulário**, em duas etapas:

- **Logits:** pontuações atribuídas a cada token possível do vocabulário; quanto maior o logit, maior tende a ser a probabilidade;
- **Softmax:** transforma os logits em probabilidades cuja soma é 1 (ex.: sol 0,45; frio 0,30; calor 0,15; chuva 0,10).

#### 8. Decoding: como o modelo escolhe o próximo token?

&emsp;**Decoding** é o processo de selecionar o próximo token a partir das probabilidades calculadas. Há diferentes estratégias.

##### 8.1 Greedy Decoding

&emsp;Sempre escolhe o token **mais provável**. No exemplo, sempre "sol".

- **Vantagem:** simples e previsível;
- **Desvantagem:** pode gerar textos repetitivos e pouco criativos, pois ignora a diversidade das alternativas.

##### 8.2 Random Sampling

&emsp;**Sorteia** o próximo token de acordo com as probabilidades: "sol" tem 45% de chance, "frio" 30%, "calor" 15% e "chuva" 10%. Qualquer um pode sair, mas os mais prováveis têm mais chance.

&emsp;**Diferença para o Greedy:** o Greedy fica sempre com o maior; o Random Sampling considera toda a distribuição.

##### 8.3 Temperature Sampling

&emsp;A **temperatura** controla o grau de aleatoriedade, modificando a distribuição de probabilidades antes do sorteio.

| Temperatura | Efeito | Resultado |
|---|---|---|
| **Baixa (T < 1)** | Concentra a probabilidade nos tokens mais prováveis | Respostas mais conservadoras e previsíveis |
| **Igual a 1** | Mantém a distribuição original do Softmax | Probabilidades sem alteração |
| **Alta (T > 1)** | Distribui melhor a probabilidade entre os tokens | Respostas mais variadas e imprevisíveis |

&emsp;**Importante:** temperatura baixa **não** é o mesmo que Greedy; o modelo ainda sorteia, só que com a probabilidade mais concentrada nas opções principais. Além disso, a temperatura **não altera o conhecimento** do modelo, apenas a forma como ele escolhe os tokens.

##### 8.4 Comparação entre os métodos

| Método | Como escolhe | Característica |
|---|---|---|
| Greedy | Sempre o token mais provável | Determinístico |
| Random Sampling | Sorteia conforme as probabilidades | Introduz aleatoriedade |
| Temperature Sampling | Ajusta as probabilidades e depois sorteia | Controla a diversidade |

#### 9. Pretraining: como os LLMs aprendem?

&emsp;O **Pretraining** é a etapa inicial de treinamento: o modelo é exposto a enormes quantidades de texto e aprende a **prever o próximo token** a partir do contexto.

&emsp;Para a entrada *"O Brasil é um país da"*, a resposta esperada é *"América"*. O modelo compara sua previsão com o token correto e mede o erro com a **Cross-Entropy Loss**. Esse erro ajusta os pesos da rede por meio do **Backpropagation** e da otimização. O processo se repete bilhões ou trilhões de vezes, e o modelo aprende padrões da linguagem, relações entre palavras e informações presentes nos dados.

&emsp;**Ideia central:** o modelo não recebe regras gramaticais para decorar. Ele aprende **padrões estatísticos a partir de exemplos**.

##### 9.1 Relação entre Pretraining e geração de texto

- **Pretraining:** o modelo aprende padrões linguísticos a partir de grandes conjuntos de dados;
- **Decoding:** o modelo usa o que aprendeu para gerar texto, escolhendo tokens a partir das probabilidades.

&emsp;Ou seja, o **treinamento ensina a prever**, e o **decoding define como as previsões são escolhidas** na geração.

#### 10. Como todos os conceitos se conectam?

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

#### 11. Relações que você não deve confundir

| Par | Diferença |
|---|---|
| **Self-Attention × Multi-Head Attention** | Self-Attention é o mecanismo que relaciona os tokens; Multi-Head executa várias atenções em paralelo para analisar relações diferentes |
| **Attention × Feedforward** | Attention troca informações entre os tokens; Feedforward transforma cada representação individualmente |
| **Embedding × Positional Encoding** | Embedding representa o token; Positional Encoding representa sua posição |
| **Pretraining × Decoding** | Pretraining ensina o modelo a prever tokens; Decoding define como os tokens são escolhidos para gerar texto |
| **Greedy × Random Sampling** | Greedy sempre escolhe o mais provável; Random Sampling sorteia conforme as probabilidades |

##### Sequência mental para memorizar

## A.8 Cola: "o que significa uma resposta" e "classificação"
- **Resposta de um LLM** = sequência de tokens **amostrada** de uma distribuição de probabilidade (logits → softmax → decoding). Não é uma consulta a uma base de fatos; por isso pode ser fluente e errada.
- **Resposta de um classificador** (RNN/LSTM/GRU + Dense sigmoid) = probabilidade; vira classe com um limiar (> 0,5 → positiva).
- **Classificação de modelos de linguagem:** por **representação** (TF-IDF: pesos por documento; Word2Vec: vetor por palavra, estático), por **arquitetura** (RNN → LSTM/GRU → Seq2Seq encoder-decoder → Transformer), por **uso** (encoder-decoder para traduzir; decoder-only/GPT para gerar).
- **Embedding estático (Word2Vec)** dá um vetor por palavra, igual em qualquer frase; **Transformer** enriquece cada token com o contexto via atenção.

---
# PARTE B: Caminhos (Murilo e Fabi)

## B.1 BFS (para contrastar com Dijkstra)
#### 1. BFS (Breadth-First Search): busca em largura

**Analogia**
**i)** Imagine que você joga uma pedra em um lago.
**ii)** As ondas começam no ponto em que a pedra caiu e se espalham para todos os lados. Primeiro alcançam os lugares mais próximos, depois os mais distantes.

&emsp;Ela explora todos os vizinhos mais próximos antes de avançar para os mais distantes.

![grafo](/src/grafo1.svg)

**Passo 1:** começar em A
&emsp;A é a origem. Marcamos A como visitado.

**Passo 2:** visitar os vizinhos de A
&emsp;Os vizinhos são B e C.

&emsp;Agora temos:
- A: já foi processado.
- B e C: foram descobertos e estão esperando para serem processados.

**Passo 3:** processar B
&emsp;Descobrimos os vizinhos de B que ainda não foram visitados: D.

**Passo 4:** processar C
&emsp;Descobrimos E.

**Passo 5:** processar D
&emsp;Encontramos F.

##### Como o algoritmo consegue fazer isso?
&emsp;**Fila** (Queue)
&emsp;Quem chega primeiro é atendido primeiro.
&emsp;Quem chega depois fica atrás. **FIFO** (First In, First Out)

&emsp;Na BFS:

1. Colocamos a origem na fila.
2. Retiramos o primeiro vértice.
3. Visitamos seus vizinhos ainda não descobertos.
4. Colocamos esses vizinhos no final da fila.
5. Repetimos até a fila acabar ou encontrarmos o destino.

&emsp;Em grafos não ponderados, a BFS encontra o caminho com o menor número de arestas.

&emsp;Isso não significa que ela sempre encontre o caminho de menor tempo ou menor distância física.

&emsp;Se uma aresta representar uma viagem de 2 minutos e outra representar uma viagem de 30 minutos, a quantidade de arestas não será suficiente para determinar o caminho mais rápido. Para considerar pesos diferentes, podemos precisar do Dijkstra.

&emsp;BFS é ótima para encontrar o menor caminho em quantidade de arestas, quando todas as arestas têm o mesmo custo.

## B.2 Dijkstra, Prim, heap e A*
### Algoritmos de otimização em grafos

#### 3. Dijkstra

&emsp;Encontra o caminho de menor custo, considerando todos os caminhos possíveis de maneira organizada, sem precisar testar todas as combinações.

&emsp;Ele considera tudo o que já foi percorrido/acumulado desde a origem.

>Apenas pesos não negativos

&emsp;Dijkstra utiliza três estruturas para controlar a busca.

**i. Vetor de distâncias `(dist)`**

&emsp;Guarda o menor custo conhecido da origem até cada vértice.

&emsp;No começo, sabemos que estamos na origem, mas ainda não conhecemos os custos dos outros caminhos.

&emsp;Por isso, inicializamos assim:

| Vértice | Distância inicial |
| :--- | :--- |
| A (origem) | 0 |
| B | ∞ |
| C | ∞ |
| D | ∞ |
| E | ∞ |
| F | ∞ |

**ii. Vetor de antecessores `(ant)`**

&emsp;Guarda de onde viemos para chegar a cada vértice pelo melhor caminho conhecido.

&emsp;Por exemplo, se descobrirmos que a melhor maneira de chegar a C é passando por A: 
`ant[C] = A`

**iii. Conjunto de vértices fechados (fechado)**

&emsp;Controla quais vértices já tiveram sua menor distância confirmada.

##### Relaxamento
&emsp;Verificar se passar pelo vértice atual oferece um caminho mais barato até um vizinho do que o caminho que já conhecíamos.

##### Por que o Dijkstra não aceita pesos negativos?
&emsp;Imagine que o algoritmo já encontrou o menor caminho até um vértice e decidiu fechá-lo.

&emsp;Mas, mais adiante, aparece uma aresta com peso negativo que reduz o custo de um caminho que passa por outro vértice.

&emsp;Isso poderia significar que a distância que já considerávamos definitiva estava errada.

##### Implementação com heap binário
&emsp;Agora imagine que temos milhares de vértices.

&emsp;Em vez de procurar o menor valor percorrendo todos os vértices, podemos utilizar uma estrutura que mantém o menor elemento organizado para ser retirado primeiro.

###### Resumo:
&emsp;**Escolher o próximo vértice:** o algoritmo seleciona aquele que tem a menor distância acumulada entre os vértices ainda não fechados.

&emsp;**Relaxar as arestas:** depois de selecionar esse vértice, o algoritmo verifica se passar por ele permite melhorar as distâncias dos vizinhos.

&emsp;Essas duas operações trabalham juntas.

#### 4. Prim 

&emsp;Encontra uma forma de conectar todos os vértices de um grafo com o menor custo total possível.

##### 4.1 Árvore geradora mínima (Minimum Spanning Tree, ou MST)

&emsp;Precisa atender a três condições:

1. Conectar todos os vértices: nenhum ponto pode ficar isolado.
2. Não formar ciclos: não pode haver um caminho fechado desnecessário.
3. Ter o menor custo total possível: a soma dos pesos das arestas deve ser mínima.

&emsp;O algoritmo de Prim constrói a árvore geradora mínima aos poucos, começando por um **vértice qualquer.**

&emsp;A cada etapa, ele escolhe a aresta de menor peso que conecta um vértice já incluído na árvore a um vértice que ainda está fora dela.

&emsp;Prim não escolhe simplesmente a menor aresta do grafo inteiro. Ele escolhe a menor aresta que permite expandir a árvore atual sem criar um ciclo.

>Em um grafo conexo com \(V\) vértices, seleciona \(V-1\) arestas.

>Grafo convexo, não direcionado e ponderado.

#### Comparação

| Dijkstra | Prim |
| :--- | :--- |
| Menor custo de um caminho a partir de uma origem | Menor custo para conectar todos os vértices |
| Soma dos pesos ao longo de cada caminho | Soma dos pesos das arestas escolhidas para conectar o grafo |
| Mantém distâncias acumuladas a partir da origem | Expande uma árvore de vértices conectados |
| Resultado: caminhos mínimos | Resultado: árvore geradora mínima |

---

### Fila de prioridade e heap binária

&emsp;Estruturas de dados que ajudam a executar algoritmos como Dijkstra e Prim com mais eficiência.

&emsp;O problema é ficar procurando manualmente o menor valor em uma lista com muitos vértices pode ser custoso.

#### 5. Fila de prioridade 

&emsp;Estrutura de dados em que cada elemento possui uma prioridade, e a remoção acontece de acordo com essa prioridade. Ela não segue necessariamente a ordem de chegada.

&emsp;Sai primeiro o elemento que possui a maior prioridade (depende da regra escolhida).

#### 6. Heap binária

&emsp;Estrutura de dados que permite implementar uma fila de prioridade de maneira eficiente.

&emsp;Árvore binária que respeita algumas regras específicas.

##### 6.1 Min-heap

&emsp;O menor valor fica sempre na raiz, tem maior prioridade, sai primeiro.

&emsp;Regras:
1. Cada nó pode ter, no máximo, dois filhos.
2. O valor de cada pai deve ser menor ou igual aos valores de seus filhos.
3. A árvore deve ser completa: os níveis são preenchidos da esquerda para a direita, sem deixar espaços no meio.

#### 6.2 Heap binária

##### Inserir um elemento

![inicio](/src/inicio.svg)

&emsp;Queremos inserir o número 3.

**Passo 1:** inserir na próxima posição disponível.

&emsp;Uma heap precisa continuar sendo uma árvore completa. Por isso, não podemos simplesmente colocar o 3 em qualquer lugar.

&emsp;A próxima posição livre é à direita do nó 4, no último nível.

<div align="center">
  <sub>Após inserir o 3</sub><br>
  <img src="/src/passo1.svg"><br>
</div>

**Passo 2:** comparar o 3 com seu pai.

&emsp;O pai do 3 é o 4.

&emsp;Como estamos em uma min-heap, o pai precisa ser menor ou igual ao filho.

&emsp;Mas temos 4 como pai e 3 como filho. A regra foi violada, porque 4 é maior que 3.

&emsp;Então, trocamos os dois de posição.

<div align="center">
  <sub>Após a primeira troca</sub><br>
  <img src="/src/passo2.svg"><br>
</div>

>Esse movimento é chamado de subir na heap (sift up ou heapify up).

**Passo 3:** comparar o 3 novamente com seu novo pai.

&emsp;Agora o 3 está na posição em que antes estava o 4. Seu pai é o 2.

&emsp;Como 2 é menor que 3, a regra da min-heap está respeitada. Portanto, paramos.

<div align="center">
  <sub>Resultado final</sub><br>
  <img src="/src/final.svg"><br>
</div>

##### Remover o menor elemento

![inicio](/src/inicio.svg)

Queremos remover o menor elemento, que é o 2.

**Passo 1:** retirar a raiz.

&emsp;O 2 é removido. Mas não podemos deixar a raiz vazia, porque a árvore precisa continuar completa.

&emsp;Então, pegamos o último elemento do vetor, que é o 7, e colocamos na raiz.

<div align="center">
  <sub>Após retirar o 2 e colocar o 7 na raiz</sub><br>
  <img src="/src/r1.svg"><br>
</div>

>Esse movimento é chamado de descer na heap (sift down ou heapify down).

**Passo 2:** comparar o 7 com seus filhos.

&emsp;O 7 é maior que os dois. Portanto, precisamos trocá-lo com o menor dos filhos (4).

<div align="center">
  <sub>Após trocar 7 e 4</sub><br>
  <img src="/src/r2.svg"><br>
</div>

**Passo 3:** verificar se precisamos continuar descendo.

&emsp;O 7 agora não tem filhos. Portanto, não há mais nenhuma regra violada.

---

### A*

&emsp;Algoritmo de busca de caminhos. Seu objetivo é encontrar a rota de menor custo entre um ponto de partida e um destino.

&emsp;Imagine que você está em uma estação da CPTM e quer chegar a outra. Existem vários caminhos possíveis, mas você não quer simplesmente explorar todos eles. Quer encontrar um caminho eficiente até o destino.

&emsp;É justamente isso que o A* tenta fazer: além de considerar o custo que você já percorreu, **ele estima o quanto ainda falta para chegar ao destino.**

**Dijkstra:** considera o custo acumulado desde a origem.

<b>A*:</b> considera o custo acumulado desde a origem e uma estimativa do custo restante até o destino.

#### 7. Função \(f(n)\)

\[\boxed{f(n)=g(n)+h(n)}\]

&emsp;Cada parte representa uma informação:

- \(g(n)\): custo real acumulado da origem até o nó atual.
- \(h(n)\): estimativa do custo do nó atual até o destino.
- \(f(n)\): custo estimado total do caminho, passando pelo nó atual.

Vamos entender cada uma.

##### 7.1. Custo acumulado: \(g(n)\)

&emsp;É o custo que você já percorreu para chegar até determinado ponto.

&emsp;Imagine que você saiu da estação A e chegou à estação C, passando por B:

- A → B: custo 3.
- B → C: custo 4.

Então:
\[g(C)=3+4=7\]

&emsp;Você já gastou 7 unidades de custo para chegar a C.

##### 7.2. Heurística: \(h(n)\)

&emsp;É uma estimativa de quanto ainda falta para chegar ao destino.

&emsp;Imagine que seu destino é D. Você está na estação C e estima que ainda faltam 5 unidades de custo para chegar até lá.

Então: 
\[h(C)=5\]

>Atenção: esse valor não precisa ser o custo real do caminho. É uma estimativa utilizada para orientar a busca.

>A heurística no ponto final é zero porque, quando já estamos no destino, não falta nada para chegar até ele.

>Heurística admissível **nunca superestima** o custo real mínimo restante.

##### 7.3. Custo estimado total: \(f(n)\)

&emsp;Agora basta somar os dois valores:

\[f(C)=g(C)+h(C)\]
\[f(C)=7+5=12\]

&emsp;Isso significa que, passando por C, o algoritmo estima que o custo total da rota será 12.

#### 8. Funcionamento passo a passo

**1. Inicialização**: Insere o nó inicial na lista `OPEN`.

**2. Avaliação**: Calcula os valores de $g$, $h$ e $f$ dos nós candidatos.

**3. Seleção**: Seleciona, entre todos os nós da `OPEN`, aquele que possui o menor valor de $f$.

**4. Expansão**: Move o nó selecionado para `CLOSED`.

**5. Análise de vizinhos**: Analisa seus vizinhos e calcula os custos dos novos caminhos.

**6. Atualização**: Atualiza os custos quando encontra um caminho melhor para um nó já descoberto.

**7. Repetição e reconstrução**: Repete o processo até alcançar o objetivo e reconstrói o caminho utilizando os nós predecessores.

> A* escolhe o menor $f$ entre **todos** os candidatos da lista `OPEN`, e não apenas entre os vizinhos do nó atual.

## B.3 Mapa → grafo, custo e A* (Fabi, sprint 4)
#### 1. Planejamento de caminhos: o que é o melhor caminho?

&emsp;Um robô precisa sair de um ponto A e chegar a um ponto B em um ambiente com obstáculos. Há várias trajetórias possíveis, e qual delas é a "melhor" depende de **como definimos o custo do caminho**.

##### 1.1 Distância ou tempo?

&emsp;O **caminho ótimo** é o de **menor custo total**, mas esse custo não precisa ser a distância física:

- **Menor distância:** percorrer o menor trajeto possível;
- **Menor tempo:** chegar ao destino o mais rápido possível;
- **Menor custo:** minimizar uma função de custo que pode combinar distância, tempo, risco ou outros fatores.

&emsp;Exemplo: a **rota A** tem 10 m, mas passa por uma região em que o robô precisa andar devagar; a **rota B** tem 12 m, mas permite andar mais rápido. Para minimizar distância, A é melhor; para minimizar tempo, B pode ser melhor.

&emsp;**O ponto importante:** o algoritmo pode continuar o mesmo. O que muda é **como atribuímos os custos** às células ou arestas.

##### 1.2 Grid e custo por célula

&emsp;Em um mapa em **grid**, o ambiente é dividido em células, livres ou ocupadas por obstáculos. Cada célula ou movimento recebe um custo:

| Tipo de célula | Custo |
|---|---|
| Livre | Custo normal de deslocamento |
| Com maior dificuldade | Custo maior |
| Obstáculo | **Infinito** (não pode ser atravessada) |

&emsp;Assim, o algoritmo não procura apenas um caminho livre, mas o que **minimiza o custo acumulado**.

#### 2. Transformada de distância

&emsp;A **transformada de distância** calcula a distância de **todas as células livres até o objetivo**. Em vez de planejar para um único ponto inicial, ela gera um **campo de distâncias** que serve para qualquer posição de partida.

##### 2.1 Como funciona?

1. Começa pelo objetivo (por exemplo, a saída de uma estação);
2. Calcula a distância das células vizinhas até ele;
3. Propaga os valores pelo grid;
4. Cada célula livre passa a guardar uma estimativa da distância até o objetivo;
5. O robô segue na direção das células com valores cada vez menores.

&emsp;Ou seja, o robô segue o **gradiente descendente** do campo de distâncias: a cada passo, vai para uma região que o aproxima do objetivo.

##### 2.2 Diferença entre L1 e L2

| Distância | Fórmula | Como se move | Analogia |
|---|---|---|---|
| **L1 (Manhattan)** | \|x₂ − x₁\| + \|y₂ − y₁\| | Só horizontal e vertical, sem diagonais | Andar pelas quadras de uma cidade |
| **L2 (Euclidiana)** | √((x₂ − x₁)² + (y₂ − y₁)²) | Linha reta, permite diagonais | Distância "em linha reta" |

&emsp;Na simulação, a **L1 encontrou 26,0 m** e a **L2 encontrou 20,7 m**: a L2 achou um caminho menor porque permite diagonais.

&emsp;**Atenção:** a transformada calcula valores para **todas** as células do grid. É útil quando queremos distâncias para várias posições iniciais, mas pode exigir bastante processamento.

#### 3. Algoritmo A\*

&emsp;O **A\*** é um algoritmo de busca que encontra o caminho de menor custo entre um início e um objetivo. Sua marca é usar uma **heurística** para orientar a busca, evitando explorar regiões que parecem não levar ao destino.

##### 3.1 Como funciona?

&emsp;O A\* avalia cada nó com:

**f(n) = g(n) + h(n)**

- **g(n):** custo real acumulado do início até o nó atual;
- **h(n):** estimativa do custo que falta até o objetivo;
- **f(n):** estimativa do custo total do caminho passando por esse nó.

&emsp;**Exemplo intuitivo:** a célula A já percorreu 5 m e estima faltar 8 m, logo **f(A) = 13**; a célula B já percorreu 7 m e estima faltar 3 m, logo **f(B) = 10**. O A\* prioriza **B**, pois tem o menor custo total estimado.

&emsp;Ele não escolhe só pelo que falta: considera **o que já percorreu e o que ainda estima percorrer**.

##### 3.2 O que é a heurística?

&emsp;A **heurística** é uma função que estima o custo restante até o objetivo, guiando a busca para a direção mais promissora.

&emsp;A propriedade-chave é a **admissibilidade**: a heurística **não pode superestimar** o custo real mínimo que falta. Isso permite ao A\* encontrar a solução ótima, desde que as demais condições do algoritmo sejam respeitadas.

##### 3.3 A\* e transformada de distância

| Transformada de distância | A\* |
|---|---|
| Calcula distâncias para todas as células livres | Explora só as células necessárias para achar uma rota |
| Pode ser reutilizada por diferentes pontos iniciais | A busca é direcionada a um objetivo |
| Percorre o grid inteiro | Usa heurística para orientar a exploração |

&emsp;Na simulação, o A\* encontrou o **mesmo custo ótimo da L2 (20,7 m)**, mas expandiu apenas **150 das 870 células livres**. Essa é a vantagem da heurística: evitar explorar boa parte do grid.

&emsp;**Para guardar:** a transformada calcula um **campo de distâncias** para o mapa; o A\* procura **uma rota específica** de forma direcionada.

## B.4 Mapas, distance transform e A* (Fabi, sprint 3)
##### A*, Dijkstra e busca gulosa

###### O que é uma heurística?

&emsp;Uma heurística é uma função que estima o custo restante até o objetivo.

&emsp;Uma heurística é **admissível** quando nunca superestima o custo real mínimo que falta para chegar ao destino.

###### Busca gulosa (Greedy Best-First Search)

&emsp;A busca gulosa considera apenas a estimativa de distância até o destino

&emsp;Ela ignora quanto custou chegar até aquele nó.

###### Dijkstra

&emsp;Considera apenas o custo já percorrido

---
# PARTE C: Navegação e decisões de projeto (Fabi)

## C.1 ROS 2, Nav2, SLAM e AMCL
#### 1. Como o ROS 2 organiza um sistema robótico?

##### 1.1. Nós (Nodes)
&emsp;Programa responsável por uma função específica do robô.

```mermaid
graph TD
    classDef node fill:#090F1D,stroke:#1C263A,stroke-width:1px,color:white;

    A["<b>Nó de sensores</b><br>Recebe informações da câmera e dos sensores"]:::node
    B["<b>Nó de localização</b><br>Estima onde o robô está"]:::node
    C["<b>Nó de navegação</b><br>Planeja e executa o deslocamento"]:::node
    D["<b>Nó de controle dos motores</b><br>Envia comandos para movimentar o robô"]:::node

    A <--> B
    B <--> C
    C <--> D
```

&emsp;Cada nó possui uma responsabilidade. Isso evita que todo o sistema robótico precise estar concentrado em um único programa.

&emsp;Por exemplo, se precisarmos modificar a forma como o robô identifica obstáculos, podemos trabalhar no nó responsável pelos sensores sem necessariamente alterar o nó de controle dos motores.

##### 1.2. Como os nós se comunicam?

&emsp;Três principais mecanismos:

- **Topics (tópicos):** comunicação por publicação e assinatura.
- **Services (serviços):** comunicação por solicitação e resposta.
- **Actions (ações):** comunicação para tarefas que podem levar tempo e precisam de acompanhamento.

###### A. Topics
&emsp;Imagine que um sensor mede a distância entre o robô e um obstáculo várias vezes por segundo.

&emsp;Ele publica essas informações em um tópico. Outros nós interessados nessas informações podem se inscrever nesse mesmo tópico e receber os dados.

&emsp;Existem dois papéis:
- **Publisher:** nó que publica informações.
- **Subscriber:** nó que recebe informações de um tópico ao qual está inscrito.

###### B. Services
&emsp;Agora imagine que um nó precisa solicitar uma informação específica a outro nó.

&emsp;Por exemplo: o sistema pergunta ao nó de localização qual é a posição atual do robô.

&emsp;Existem dois papéis:
- **Client:** envia a solicitação.
- **Server:** recebe a solicitação e devolve uma resposta.

&emsp;<b>*Quando usar?*</b> Para operações relativamente rápidas, em que faz sentido solicitar algo e aguardar uma resposta.

###### C. Actions
&emsp;Agora imagine que você solicita ao robô que vá até o banheiro de uma estação.

&emsp;Essa tarefa pode demorar vários segundos ou minutos. Durante esse período, você quer saber se o robô está se movimentando, se encontrou um obstáculo ou se chegou ao destino.

&emsp;Uma action pode ser cancelada enquanto está sendo executada.

&emsp;<b>*Quando usar?*</b> Para tarefas demoradas que precisam de acompanhamento e possibilidade de cancelamento.

##### 1.3 Outros conceitos

###### A. Messages (mensagens)
&emsp;Quando dois nós se comunicam, eles precisam concordar sobre o formato (messages) das informações que serão transmitidas.

###### B. Parameters (parâmetros)
&emsp;Parâmetros são configurações que podem ser utilizadas pelos nós.

###### C. Launch files
&emsp;Imagine que seu robô depende de dez nós diferentes para funcionar. Seria trabalhoso abrir cada um manualmente.

&emsp;Os arquivos launch permitem iniciar vários nós e configurar seus parâmetros em uma única execução.

###### D. DDS (Data Distribution Service)
&emsp;Tecnologia de comunicação entre os nós.

&emsp;Infraestrutura para permitir que os nós descubram outros participantes e troquem mensagens.

&emsp;Oferece configurações de qualidade de serviço, chamadas de QoS (Quality of Service), que definem características da comunicação, como confiabilidade e armazenamento temporário de mensagens.

#### 2. Relação entre ROS 2, Gazebo e Nav2

**ROS2:** É a infraestrutura que organiza a comunicação entre os componentes do sistema robótico.

**Gazebo:** É um simulador que permite criar ambientes virtuais, representar robôs e testar seus comportamentos sem depender exclusivamente de um robô físico.

**Nav2:** É um conjunto de ferramentas de navegação para ROS 2. Permite planejar caminhos, controlar o deslocamento e lidar com obstáculos.

#### 3. SLAM (Simultaneous Localization and Mapping)

&emsp;É uma técnica que permite ao robô construir um mapa do ambiente e, simultaneamente, estimar sua própria localização nesse mapa.

&emsp;Imagine um robô entrando em uma estação que ainda não conhece. Ele utiliza sensores para identificar paredes, corredores e obstáculos, construindo uma representação do ambiente enquanto tenta descobrir onde está.

#### 4. AMCL (Adaptive Monte Carlo Localization)

&emsp;É um método utilizado para estimar a posição de um robô em um mapa que já existe.

&emsp;Imagine que o mapa da estação já foi construído. O robô recebe esse mapa e utiliza seus sensores para estimar onde está dentro dele.

##### Diferenças

| SLAM | AMCL |
| :--- | :--- |
| Constrói o mapa e estima a localização simultaneamente. | Estima a localização usando um mapa existente. |
| Útil quando o mapa ainda precisa ser construído. | Útil quando já existe um mapa conhecido. |

#### 5. Nav2

&emsp;Imagine que o passageiro pede ao robô: Quero ir até o banheiro.

&emsp;O robô precisa realizar várias coisas para cumprir essa solicitação:

1. Entender qual é o destino.
2. Calcular um caminho até ele.
3. Transformar esse caminho em movimentos.
4. Controlar os motores para executar os movimentos.
5. Verificar se está seguindo corretamente a rota.
6. Reagir caso apareça algum obstáculo.

&emsp;O Nav2 organiza essas responsabilidades em componentes. Três conceitos importantes são Planner (planejador), Controller (controlador) e Navigator (navegador).

##### 5.1 Planner (Planejador)
&emsp;Responsável por calcular um caminho para o robô chegar ao destino.

&emsp;Imagine que o robô está no ponto A e precisa chegar ao ponto D. Existe um corredor bloqueado e ele precisa encontrar outro caminho.

&emsp;O planejador recebe informações como:
- Posição atual do robô.
- Posição desejada (destino).
- Mapa do ambiente.
- Informações sobre regiões ocupadas ou obstáculos.

&emsp;Com essas informações, calcula uma rota que o robô poderá seguir.

##### 5.2 Controller (Controlador)
&emsp;Transforma o caminho em movimento

&emsp;O controlador recebe o caminho planejado e utiliza informações sobre a posição e o movimento atual do robô para determinar quais velocidades devem ser aplicadas. 

##### 5.3 Navigator (Navegador)
&emsp;Responsável por coordenar o processo de navegação como um todo.

&emsp;Imagine que o robô recebe a solicitação para ir até o banheiro. Ele precisa coordenar as etapas necessárias para que a tarefa seja concluída.

&emsp;O Navigator organiza o fluxo:
1. Recebe o objetivo de navegação.
2. Aciona o Planner para calcular um caminho.
3. Aciona o Controller para executar esse caminho.
4. Acompanha o progresso da navegação.
5. Trata situações como falhas, cancelamentos e necessidade de recuperação.
6. Informa o resultado da tarefa.

###### E se aparecer um obstáculo?

1. Os sensores identificam o obstáculo.
2. O sistema atualiza as informações sobre o ambiente.
3. O Controller pode ajustar o movimento para lidar com o obstáculo localmente, conforme sua configuração.
4. Se necessário, o Navigator coordena uma nova solicitação de planejamento.
5. O Planner calcula uma rota alternativa.
6. O Controller passa a seguir o novo caminho.

#### Resumo

| Conceito | O que faz |
| :--- | :--- |
| Node | Programa com uma responsabilidade específica. |
| Topic | Publica e recebe informações. |
| Publisher | Publica informações em um tópico. |
| Subscriber | Recebe informações de um tópico. |
| Service | Faz uma solicitação e recebe uma resposta. |
| Action | Executa uma tarefa com feedback e resultado. |
| Message | Define o formato dos dados transmitidos. |
| Parameter | Configura o comportamento de um nó. |
| Launch | Inicia e configura vários nós. |
| DDS | Infraestrutura de comunicação utilizada pelo ROS 2. |
| Gazebo | Simula o ambiente e o robô. |
| Nav2 | Fornece funcionalidades de navegação. |
| SLAM | Constrói um mapa e estima a localização. |

## C.2 Mapas e distance transform
### Mapas

#### Representações de mapas

##### Mapa para um robô

&emsp;Mapa é uma representação computacional do ambiente. 

&emsp;E não precisa armazenar todas as informações possíveis do ambiente. Ele armazena as informações necessárias para determinada tarefa.

&emsp;4 categorias de representações:

1. Geométricas.
2. Topológicas.
3. Semânticas.
4. Híbridas

##### Mapas geométricos

&emsp;Representam informações espaciais, como:

- Posições.
- Distâncias.
- Contornos.
- Ocupação do espaço.

&emsp;Existem diferentes formas de representar a geometria.

###### Occupancy Grid

&emsp;Mapa que divide o ambiente em pequenas células.

&emsp;Três estados importantes:

| Estado | Significado |
| :--- | :--- |
| Livre | As medições indicam ausência de obstáculo |
| Ocupado | As medições indicam presença de obstáculo |
| Desconhecido | Ainda não existem informações suficientes |

###### B) Landmarks

&emsp;Landmarks são referências reconhecíveis no ambiente, cujas posições podem ser estimadas.

&emsp;Exemplos:

- Um marcador visual.
- Um objeto específico.
- Uma placa.
- Uma característica arquitetônica.

&emsp;Imagine que um robô reconheça um marcador AprilTag em uma parede.

&emsp;Se ele conhece a posição desse marcador, pode utilizá-lo como referência para estimar sua própria localização.

###### C) Nuvem de pontos (Point Cloud)

&emsp;Conjunto de pontos que representam superfícies do ambiente em três dimensões.

&emsp;Nuvem de pontos registra amostras geométricas, enquanto o Occupancy Grid organiza o espaço em células com estados de ocupação.

&emsp;Uma nuvem de pontos não informa automaticamente quais regiões estão livres ou desconhecidas. Não representa necessariamente todo o espaço vazio entre eles.

##### Mapas topológicos

&emsp;Agora imagine que o robô precise sair da biblioteca e chegar ao laboratório de outro prédio.

&emsp;Ele não precisa necessariamente representar cada parede e cada móvel do ambiente para decidir qual caminho seguir entre esses lugares.

&emsp;Representa:

- Lugares como nós.
- Conexões navegáveis como arestas.

&emsp;Podemos representar o mapa como um grafo: 
\[G=(V,E)\]

&emsp;Em que:

- \(V\) representa o conjunto de nós.
- \(E\) representa o conjunto de arestas.

&emsp;Uma aresta pode ter um peso, como:

- Distância.
- Tempo de deslocamento.
- Custo.
- Acessibilidade.

&emsp;**Vantagem**: é uma representação compacta e adequada para planejamento global em ambientes grandes.

&emsp;**Limitação**: não descreve necessariamente a geometria detalhada nem a proximidade dos obstáculos ao robô.

&emsp;Podemos combinar os dois tipos:

- Mapa topológico: escolhe para qual lugar ir.
- Mapa geométrico: permite atravessar o ambiente evitando obstáculos.

##### Mapas semânticos

&emsp;Agora imagine que o robô identifique duas regiões livres no mapa.

&emsp;Uma delas é um corredor público. A outra é uma área de serviço restrita.

&emsp;Geometricamente, as duas regiões podem estar livres, mas não possuem o mesmo significado.

&emsp;Então, o mapa semântico adiciona informações sobre o significado dos elementos do ambiente.

&emsp;Um mapa semântico não substitui a geometria. O robô ainda precisa identificar e evitar colisões.

##### Mapas híbridos

&emsp;Combina diferentes representações.

- Topologia para representar a conexão entre salas.
- Geometria para representar paredes e obstáculos.
- Semântica para identificar portas, elevadores e áreas restritas.

#### Distance Transform (Distância até os obstáculos)

&emsp;Calcula a distância de cada célula livre até a célula ocupada mais próxima.

&emsp;Permite saber o quão perto cada região está de um obstáculo.

&emsp;Isso pode ser utilizado para:

- Avaliar a proximidade de obstáculos.
- Criar zonas de segurança.
- Atribuir custos para regiões próximas de obstáculos.
- Ajudar no planejamento de trajetórias.

##### Distância L1: Manhattan

&emsp;Ela considera deslocamentos horizontais e verticais.

\[d_1(p,q)=|x_p-x_q|+|y_p-y_q|\]

##### Distância L2: Euclidiana

&emsp;Representa a distância em linha reta entre dois pontos.

\[d_2(p,q)=\sqrt{(x_p-x_q)^2+(y_p-y_q)^2}\]

>Distância não é a mesma coisa que custo

###### Exemplo

&emsp;Uma célula está a 3 unidades na horizontal e 4 na vertical de um obstáculo. Qual é o par (L1, L2)?

\[L1=3+4=7\]

\[L2=\sqrt{3^2+4^2}=5\]

&emsp;Resposta:

\[\boxed{(7,5)}\]

### Junção 2 aulas

1. **Estimar a própria pose**
   Aula 3: encoders, IMU e odometria ajudam o robô a estimar sua posição e orientação.

   ↓

2. **Representar o ambiente**
   Aula 4: Occupancy Grid, mapas topológicos, semânticos ou OctoMap representam o espaço.

   ↓

3. **Avaliar obstáculos**
   Distance Transform e costmaps ajudam a avaliar a proximidade de obstáculos e os custos das regiões.

   ↓

4. **Planejar o caminho**
   A* pode encontrar uma rota de menor custo até o destino.

   ↓

5. **Executar e acompanhar o movimento**
   O robô utiliza seus sensores e seu sistema de navegação para executar a trajetória e atualizar suas estimativas.

## C.3 Pose, referenciais e odometria
#### Posição, orientação e pose

##### Posição 

&emsp;Representa onde o robô está localizado em determinado referencial.

&emsp;Por exemplo, imagine um robô em um ambiente:

- Está a 3 metros da origem no eixo X.
- Está a 2 metros da origem no eixo Y.

&emsp;Sua posição é:
\[(x,y)=(3,2)\]

&emsp;Mas isso ainda não informa para qual direção ele está apontando.

##### Orientação

&emsp;Representa para qual direção o robô está voltado.

##### Pose 

&emsp;É a combinação da posição com a orientação.

&emsp;A pose responde a duas perguntas:

1. Onde o robô está?
2. Para qual direção ele está apontando?

###### Pose em um ambiente 2D

&emsp;Na navegação de um robô terrestre, muitas vezes podemos simplificar o ambiente para duas dimensões.

&emsp;Nesse caso, a pose é representada por três parâmetros:
\[q=(x,y,\theta)\]

| Parâmetro | Significado |
| :--- | :--- |
| $x$ | Posição horizontal |
| $y$ | Posição vertical no plano |
| $\theta$ | Orientação do robô |

#### Referenciais e transformações de coordenadas

##### Referencial

&emsp;Um referencial é um sistema de coordenadas utilizado para descrever a posição e a orientação de objetos.

&emsp;Por exemplo, podemos ter:

- Referencial global: representa o ambiente.
- Referencial do robô: representa a posição a partir do próprio robô.
- Referencial do sensor: representa a posição a partir do sensor.

&emsp;Existe um obstáculo a 1 metro à frente.

&emsp;Essa informação está expressa no referencial do sensor ou do robô, não necessariamente no referencial global.

&emsp;Para localizar esse obstáculo no mapa, precisamos conhecer:

1. A posição do robô no ambiente.
2. A orientação do robô.
3. A posição do sensor em relação ao robô.

##### Convenção dos eixos no ROS

&emsp;Convenção REP 103 do ROS.

&emsp;Para o referencial do robô:

| Eixo | Direção |
| :--- | :--- |
| X | Frente do robô |
| Y | Esquerda do robô |
| Z | Acima do robô |

>Transformação homogênea permite converter coordenadas entre referenciais considerando simultaneamente **rotação** e **deslocamento/translação**.

##### Restrição não holonômica

&emsp;Um **robô diferencial** utiliza rodas que permitem avançar, recuar e girar, mas não permitem um deslocamento lateral instantâneo no modelo ideal. Tipo que o carro precisa fazer baliza e não vai anda direto para direita/esquerda.

&emsp;**Robô omnidirecional** com rodas mecanum: pode realizar deslocamentos laterais.

#### Sensores

&emsp;Os sensores não entregam diretamente a pose global do robô. Eles fornecem medições que precisam ser interpretadas por um modelo.

Três fontes principais:
1. Encoders.
2. Giroscópio.
3. Acelerômetro.

##### Encoders

&emsp;Sensores que medem a rotação das rodas.
&emsp;O encoder registra a quantidade de pulsos ou a variação angular da roda.

&emsp;O encoder não mede diretamente a posição global do robô.
&emsp;Ele mede a rotação das rodas, que é utilizada para estimar o movimento.

##### Giroscópio

&emsp;Mede a velocidade angular. Podendo estimar a variação da orientação por integração

&emsp;O giroscópio pode apresentar viés e ruído.

&emsp;Viés é um erro sistemático na medição. 
Erro acumulado é chamado de deriva (drift).

##### Acelerômetro

&emsp;Mede aceleração específica nos eixos do sensor.

#### Odometria

&emsp;É o processo de estimar o movimento e a pose de um robô ao longo do tempo utilizando medições de sensores e um modelo de movimento.

&emsp;O robô calcula sua posição global a partir das medições disponíveis.

##### Possíveis erros

| Fonte | Possíveis erros |
| :--- | :--- |
| Encoders | Raio incorreto da roda, folga, escorregamento e quantização |
| Giroscópio | Viés e ruído acumulados na orientação |
| Acelerômetro | Erros de gravidade, viés e integração |

&emsp;`odom`: referencial local contínuo, cuja estimativa pode derivar.
&emsp;`map`: referencial global, que pode receber correções de localização.
&emsp;`base_link`: referencial associado ao próprio robô.

##### Odometria visual

&emsp;VO monocular pura não consegue determinar a escala métrica absoluta do movimento sem informações adicionais.

&emsp;Câmeras estéreo ou RGB-D possuem informações de profundidade que auxiliam na obtenção da escala.

&emsp;VO estima o movimento relativo da câmera.

&emsp;SLAM estima simultaneamente a localização e constrói ou atualiza um mapa do ambiente.

## C.4 Replanejamento: D* Lite
#### 4. Replanejamento: e quando o mapa muda?

&emsp;Na prática, o ambiente pode mudar ou o mapa pode estar incompleto. Imagine um robô em uma estação que planejou passar por um corredor que parecia livre, mas, no caminho, o sensor detecta uma parede que não estava no mapa. **O caminho planejado deixa de valer.**

&emsp;A solução simples seria rodar o A\* de novo, do zero, a cada mudança. Mas isso é ineficiente quando várias alterações acontecem durante o percurso. É aí que entra o **D\***.

#### 5. D\* e D\* Lite

&emsp;O **D\*** é um algoritmo de **planejamento incremental**, feito para ambientes desconhecidos, parcialmente conhecidos ou que mudam durante a navegação. Sua grande vantagem é **reaproveitar parte da busca anterior** em vez de recalcular tudo.

##### 5.1 Como funciona?

1. O robô começa com um mapa incompleto e considera algumas regiões livres;
2. O algoritmo calcula um caminho até o objetivo;
3. No deslocamento, o sensor detecta um obstáculo novo;
4. O custo das células afetadas é atualizado;
5. O D\* identifica quais partes da busca foram afetadas e **recalcula só o necessário**;
6. O robô recebe o caminho atualizado.

&emsp;A diferença fundamental: o trabalho anterior **não é descartado**; o algoritmo mantém as informações da busca e corrige apenas os valores desatualizados.

##### 5.2 Como o D\* Lite reaproveita a busca? (g e rhs)

&emsp;Este é um dos pontos mais importantes. O D\* Lite mantém **duas estimativas** para cada célula:

- **g:** custo atual estimado da célula até o objetivo;
- **rhs:** custo que a célula *deveria* ter, considerando o melhor vizinho e o custo da conexão até ele.

**rhs(u) = mínimo, entre os vizinhos v de u, de [ c(u, v) + g(v) ]**

- **u:** célula avaliada;
- **v:** uma célula vizinha;
- **c(u, v):** custo de ir de u até v;
- **g(v):** custo estimado do vizinho até o objetivo.

| Situação | Significado |
|---|---|
| **g(u) = rhs(u)** | Estimativa **consistente** |
| **g(u) ≠ rhs(u)** | **Inconsistência** que precisa ser corrigida |

&emsp;Quando o sensor detecta uma mudança, os custos afetados são atualizados, e as células inconsistentes entram em uma **fila de prioridade** para reavaliação. A correção se **propaga pelo mapa até chegar ao robô**.

&emsp;**Intuição:** em vez de recalcular todas as distâncias, o algoritmo descobre quais valores foram afetados e corrige só essas regiões.

##### 5.3 Por que a busca começa pelo objetivo?

&emsp;No D\* Lite, os custos são calculados **do objetivo para a posição atual do robô**. Assim, cada célula guarda seu custo até o destino. Quando o robô se move, os valores antigos continuam úteis, porque o objetivo é o mesmo e grande parte do mapa não mudou.

##### 5.4 D\* e D\* Lite são iguais?

&emsp;Não exatamente. Os dois têm o mesmo comportamento de planejamento incremental, mas com abordagens algorítmicas diferentes:

- **D\*:** algoritmo original, de Anthony Stentz;
- **D\* Lite:** versão de Koenig e Likhachev, que simplifica a implementação mantendo o comportamento incremental. É o algoritmo usado no simulador da disciplina.

##### 5.5 Comparação de desempenho

&emsp;Em uma simulação com **17 replanejamentos**, as células expandidas foram:

| Método | Células expandidas nos replanejamentos |
|---|---:|
| **D\* Lite** | **58** |
| **A\* repetido** | **1.563** |

&emsp;(A busca inicial do D\* Lite, com 323 expansões, não entra nessa conta.) O D\* Lite expandiu muito menos porque **reaproveitou a busca anterior**. Mas isso não quer dizer que ele seja sempre mais rápido: a vantagem depende de **quanto o mapa muda** e de quanto da busca anterior continua útil.

##### 5.6 Quando usar D\* ou A\*?

| Situação | Mais adequado |
|---|---|
| Mapa incompleto, obstáculos descobertos no percurso | D\* |
| Custos mudam com frequência, mas o objetivo é o mesmo | D\* |
| Mapa conhecido e estático | A\* |
| Objetivo muda com frequência | A\* pode ser melhor |
| Mudanças grandes invalidam boa parte da busca | A\* pode ser melhor |

&emsp;**Conexão com o Nav2:** o Nav2 **não usa D\*** como planejador padrão. Sua árvore de comportamento solicita periodicamente um novo planejamento global, refazendo a busca do zero. Isso é viável porque mapas de laboratório costumam ser pequenos e o A\* encontra caminhos rapidamente.

## C.5 Ponderada do labirinto (a parte C da prova deve ser parecida)
### Resumo para a provinha 

&emsp;Um robô em um labirinto (grid) precisa chegar ao alvo.

- **Parte 1:** com o mapa completo, calcular a rota ótima e executá-la.
- **Parte 2:** sem o mapa, explorar usando só sensores, construir o mapa e provar que ele é suficiente para reproduzir a rota da parte 1.

&emsp;Resultado no mapa 1: rota ótima de **102 movimentos** nas duas partes, **635 passos** de exploração e **0 células divergentes** entre o mapa construído e o real.

#### 1. ROS 2 na ponderada

##### 1.1. Quem são os nós?

&emsp;Lembrando: um nó é um programa com uma responsabilidade específica. Na ponderada existem dois:

```mermaid
graph LR
    classDef node fill:#090F1D,stroke:#1C263A,stroke-width:1px,color:white;

    S["<b>Culling_Games</b><br>simulador (pygame)<br>dono do labirinto"]:::node
    C["<b>Meu nó</b><br>parte1 ou parte2<br>(MazeClient)"]:::node

    S -- "tópico /culling_games/robot_sensors<br>(8 vizinhos, ~100 Hz)" --> C
    C -- "serviço /move_command" --> S
    C -- "serviço /get_map" --> S
    C -- "serviço /reset" --> S
```

&emsp;Meu nó **não conhece o simulador diretamente**. Ele só combina **nomes** (de tópicos e serviços) e **tipos de mensagem** (pacote `cg_interfaces`). Quem faz os dois se encontrarem é o **DDS**, por descoberta automática, desde que estejam no mesmo `ROS_DOMAIN_ID`.

##### 1.2. Por que cada comunicação usa o mecanismo que usa?

| Comunicação | Mecanismo | Por quê? |
| :--- | :--- | :--- |
| Sensores (`/culling_games/robot_sensors`) | **Tópico** | Dado contínuo, publicado o tempo todo, sem precisar de resposta. Qualquer nó interessado pode assinar. |
| Movimento (`/move_command`) | **Serviço** | Pedido curto e rápido, e eu **preciso da resposta**: se deu certo (`success`), onde o robô está (`robot_pos`) e onde está o alvo (`target_pos`). |
| Mapa (`/get_map`) | **Serviço** | Pergunto uma vez, recebo o grid inteiro. |
| Reiniciar (`/reset`) | **Serviço** | Comando pontual, com confirmação. |

&emsp;<b>*E por que não Action?*</b> Action é para tarefas longas, com feedback e possibilidade de cancelamento (ex.: `/navigate_to_pose` do Nav2). No labirinto, cada movimento é **um passo só**, que termina na hora. Quem faz a "tarefa longa" (navegar até o alvo) é o meu código, mandando vários serviços em sequência.

&emsp;Se fosse um robô real com Nav2, o "ir até o alvo" provavelmente seria uma **action**: demora, quero acompanhar o progresso e talvez cancelar.

##### 1.3. Mensagens (o "formato" da conversa)

&emsp;Para dois nós conversarem, eles precisam concordar sobre o **formato** das informações. Na ponderada, esses formatos já vinham prontos junto com o simulador.

| Comunicação | O que eu envio | O que eu recebo |
| :--- | :--- | :--- |
| Mover | A direção (cima, baixo, esquerda ou direita) | Se o movimento deu certo, onde o robô está e onde está o alvo |
| Pedir o mapa | Nada, só o pedido | O labirinto inteiro, célula por célula |
| Reiniciar | Qual labirinto carregar | Confirmação de que reiniciou |
| Sensores | — | O que existe nas 8 células em volta do robô |

&emsp;<b>*Por que isso importa?*</b> A resposta do movimento foi essencial para as decisões: saber se o robô **andou ou bateu na parede** é o que permite estimar a posição na parte 2.

##### 1.4. QoS (Quality of Service — qualidade de serviço)

&emsp;São regras que dizem **como** as mensagens devem ser entregues. Duas opções importantes:

| Tipo | Ideia | Quando usar |
| :--- | :--- | :--- |
| **Reliable** (confiável) | Garante que toda mensagem chegue, nem que precise reenviar | Quando nenhuma mensagem pode se perder (ex.: um comando importante) |
| **Best effort** (melhor esforço) | Tenta entregar, mas se perder alguma, segue em frente | Quando chegam muitas mensagens e a mais nova é a que importa (ex.: sensores) |

&emsp;Imagine um placar de jogo atualizado várias vezes por segundo. Se uma atualização se perder, não tem problema: logo vem outra mais nova. Não vale a pena esperar a antiga chegar.

&emsp;Na ponderada, os sensores usavam **best effort**, publicados cerca de 100 vezes por segundo.

&emsp;<b>*Qual foi o problema?*</b> As mensagens chegam sem sincronia com o movimento. Logo depois de mandar o robô andar, a leitura que chega pode ainda ser de **antes** do passo. Se eu usasse essa leitura, gravaria no mapa o que o robô via na posição antiga como se fosse a nova.

&emsp;<b>*Decisão:*</b> depois de cada movimento, esperar algumas leituras **novas** antes de confiar nos sensores. Perco um pouco de velocidade, mas ganho um mapa confiável.

##### 1.5. Pacotes

&emsp;Existem dois pacotes:

| Pacote | Função |
| :--- | :--- |
| **Simulador** (da professora) | Desenha o labirinto, move o robô, publica os sensores e define o formato das mensagens |
| **Minha solução** | Decide como o robô navega: calcula a rota (parte 1) e explora e mapeia (parte 2) |

&emsp;<b>*Por que separar?*</b>

- Cada pacote tem **uma responsabilidade**, a mesma ideia dos nós.
- O simulador é o mesmo para todos os alunos. Minha solução só **usa** o que ele oferece, sem precisar alterá-lo.
- Eles só precisam concordar sobre os **nomes** das comunicações e o **formato** das mensagens. Por isso eu poderia trocar o simulador por outro (ou por um robô real) sem reescrever toda a lógica.

#### 2. Posicionamento

##### 2.1. Pose no labirinto

&emsp;Nas aulas, a pose 2D é \(q=(x,y,\theta)\): posição + orientação.

&emsp;No labirinto, a pose se simplifica para **(linha, coluna)**. O robô **não tem orientação (θ)**, porque os comandos `up/down/left/right` são **absolutos**, no referencial do mapa. "Up" sempre diminui a linha, independentemente de para onde o robô "aponta".

&emsp;Compare com um robô diferencial real (TurtleBot): ele só anda para a frente no próprio eixo X, e para ir para a esquerda precisa **girar primeiro** (restrição não holonômica). No labirinto essa restrição não existe: o robô se move lateralmente direto.

> Convenção do grid: (linha, coluna), com "up" = linha − 1. Não é a convenção REP 103 do ROS (X frente, Y esquerda, Z cima).

##### 2.2. Posição inicial e final — Parte 1

- **Inicial:** procuro a célula `r` no mapa do `/get_map`. No mapa 1: **(1, 1)**.
- **Final (alvo):** procuro a célula `t`. No mapa 1: **(14, 14)**.
- **Confirmação de chegada:** depois do último movimento, comparo `robot_pos == target_pos` na resposta do `/move_command`.

&emsp;Na parte 1 não existe problema de localização: o mapa já diz onde o robô está. Por isso **não preciso de AMCL** (AMCL serve para estimar a pose num mapa existente quando ela é incerta).

##### 2.3. Posição inicial e final — Parte 2 (sem mapa)

&emsp;Sem `/get_map`, o robô **não sabe onde está no labirinto**. A solução foi criar um **referencial próprio**:

1. O ponto de partida vira a origem: **(0, 0)**.
2. A cada movimento **bem-sucedido**, somo o deslocamento: `up` = (−1, 0), `down` = (+1, 0), `left` = (0, −1), `right` = (0, +1).
3. Se o movimento falhar (`success = false`), a posição não muda e a célula vira parede no mapa.

&emsp;Isso é **odometria**: estimar a pose somando os deslocamentos ao longo do tempo.

&emsp;No mapa 1 o alvo foi detectado em **(13, 13)** no referencial do robô. Para levar ao referencial do mapa real, é só uma **translação** pela posição inicial real (1, 1):

\[(13,13)+(1,1)=(14,14)\]

&emsp;Não tem rotação, porque os dois referenciais estão alinhados (mesmo sentido de linhas e colunas). É o caso mais simples de transformação de coordenadas.

&emsp;Esse ajuste só é feito na **verificação**. Para planejar e executar a rota, o referencial do robô basta, porque o caminho é relativo ao ponto de partida.

##### 2.4. Por que a odometria aqui não tem deriva?

&emsp;Em robô real, odometria acumula erro (deriva/drift): escorregamento, raio da roda errado, viés do giroscópio. Por isso existe o referencial `map`, que corrige o `odom` usando LiDAR/mapa (AMCL ou SLAM).

&emsp;No labirinto, o movimento é **discreto e determinístico**: ou anda exatamente uma célula ou não anda, e o simulador confirma. Então a odometria é **exata**, e não precisei de correção.

&emsp;<b>*Se fosse um robô real?*</b> A odometria iria derivar e o mapa construído ficaria distorcido. Seria preciso corrigir a pose com os sensores (localização/SLAM, fechamento de loop).

#### 3. Mapeamento parte 2

##### 3.1. Que tipo de mapa eu construí?

&emsp;Um **mapa geométrico do tipo occupancy grid**, com os três estados da aula 4:

| Estado na aula | No meu mapa |
| :--- | :--- |
| Livre | `f` |
| Ocupado | `b` |
| Desconhecido | célula que ainda não está no dicionário (salva como `?` no CSV) |

&emsp;Diferença para o occupancy grid real: lá a ocupação costuma ser **probabilística** (ruído de sensor). Aqui os sensores são perfeitos, então cada célula é certeza: livre ou parede.

&emsp;O mapa é guardado como um **dicionário** `(linha, coluna) → valor`, e não como matriz.

&emsp;<b>*Por quê?*</b> No início eu **não sei o tamanho do labirinto** nem onde estou nele. As coordenadas podem ficar negativas (ex.: parede em (−1, 0), acima do ponto de partida). Com o dicionário, o mapa "cresce" conforme descubro. No final, recorto o retângulo conhecido e salvo em `mapa_construido.csv`.

##### 3.2. O que os sensores dão?

&emsp;O conteúdo das **8 células vizinhas** (incluindo diagonais). O robô vê só a vizinhança imediata, nunca o labirinto inteiro.

##### 3.3. Estratégia: exploração por fronteira

&emsp;**Fronteira** = célula livre já conhecida que ainda tem algum vizinho (cima/baixo/esquerda/direita) desconhecido. É a "borda" entre o que conheço e o que não conheço.

```mermaid
graph TD
    classDef node fill:#090F1D,stroke:#1C263A,stroke-width:1px,color:white;

    A["<b>1. Ler sensores</b><br>grava as 8 vizinhas no mapa"]:::node
    B["<b>2. Procurar a fronteira mais próxima</b><br>BFS sobre o mapa conhecido"]:::node
    C["<b>3. Andar até ela</b><br>lendo sensores a cada passo"]:::node
    D["<b>4. Ainda existe fronteira?</b>"]:::node
    E["<b>Mapa completo</b><br>salva CSV e planeja a rota"]:::node

    A --> B --> C --> D
    D -- sim --> B
    D -- não --> E
```

&emsp;<b>*Por que a fronteira **mais próxima**?*</b> Para andar menos. Ir sempre à fronteira mais perto evita atravessar o labirinto inteiro para explorar um canto e depois voltar.

&emsp;<b>*Quando para?*</b> Quando não sobra nenhuma fronteira. Isso significa que **toda célula alcançável e as paredes em volta dela são conhecidas**.

##### 3.4. Relação com SLAM

&emsp;SLAM = construir o mapa **e** estimar a localização ao mesmo tempo. A parte 2 é uma **versão simplificada de SLAM**:

- **Mapeamento:** os sensores preenchem o grid.
- **Localização:** a odometria diz onde estou no meu próprio referencial.

&emsp;O que fica mais fácil que no SLAM real: a odometria não deriva, então não preciso de **fechamento de loop** (reconhecer um lugar já visitado para corrigir o erro acumulado).

#### 4. Planejamento

##### 4.1. O labirinto como grafo

&emsp;Mesma ideia do mapa topológico, \(G=(V,E)\):

- **Vértices (V):** cada célula livre (`f`, `r`, `t`).
- **Arestas (E):** ligam duas células livres vizinhas na horizontal ou vertical.
- **Peso:** 1 para toda aresta (cada movimento custa um passo).
- **Paredes (`b`)** não entram no grafo.

&emsp;"Rota otimizada" = caminho com **menor número de movimentos**.

##### 4.2. Planejamento global vs. local

| | Global | Local / reativo |
| :--- | :--- | :--- |
| O que é | Rota de A até B com o mapa conhecido | Reagir ao que os sensores mostram agora |
| Na ponderada | **Parte 1** inteira; e a rota final da parte 2 | Durante a exploração da **parte 2**: replanejar quando um movimento falha ou a fronteira some |

&emsp;No Nav2 seria: **Planner Server** (global) calcula a rota, **Controller Server** transforma em movimento. No labirinto, "controlar" é só converter a lista de células em comandos `up/down/left/right`.

##### 4.3. Algoritmos usados

- **A\*** com distância de **Manhattan** para a rota até o alvo. Manhattan combina com o grid porque o robô só anda na horizontal e vertical (é a distância L1 da aula 4). Como ela **nunca superestima** o custo real (heurística admissível), a rota encontrada é a **ótima**.
- **BFS** como comparação: com todas as arestas de peso 1, também acha a ótima, mas explora mais células. Mapa 1: A* expandiu **121** nós; BFS, **129**. Mesmo custo (102).
- **BFS** também para achar a **fronteira mais próxima** na exploração. Aqui não existe um "alvo" fixo para guiar uma heurística: qualquer fronteira serve, e a BFS acha a mais perto naturalmente.

> Atenção à diferença: na aula 4, Manhattan aparece em dois papéis. Na **distance transform** ela mede a distância até o **obstáculo** mais próximo. No **A\*** (h(n)) ela estima a distância até o **destino**. Na ponderada usei o segundo.

##### 4.4. Executar e confirmar

&emsp;O planejamento entrega uma lista de células (o caminho), mas o simulador só entende comandos de movimento. A execução transforma o plano em ação e confere se deu certo.

1. **Converte o caminho (lista de células) em comandos `up/down/left/right`.**

&emsp;Para cada par de células seguidas, vejo o que mudou: linha aumentou → `down`; diminuiu → `up`; coluna aumentou → `right`; diminuiu → `left`. É o papel do Controller no Nav2, só que bem mais simples.

2. **Manda um `/move_command` por passo.**

&emsp;O robô anda um passo de cada vez e só manda o próximo depois da resposta do anterior. Assim sempre sei onde ele está. No mapa 1 foram 102 comandos.

3. **Se algum falhar, para e reporta.**

&emsp;Com o mapa certo, nenhum passo deveria falhar (`success = false`). Se falhar, o robô não está onde eu acho, e continuar levaria a lugares errados.

4. **No final, confere `robot_pos == target_pos`.**

&emsp;É a prova de que a tarefa foi cumprida, e não só a suposição de que o plano estava certo.

#### 5. Decisões

##### 5.1. Por que explorar o labirinto **inteiro**, se o alvo apareceu cedo?

&emsp;No mapa 1, o alvo foi detectado cerca de **7 segundos** depois do início, mas a exploração continuou por ~30 s.

&emsp;Se eu parasse ao ver o alvo, teria só uma parte do mapa. A rota calculada sobre um mapa incompleto **pode não ser a ótima**: talvez exista um atalho numa região que ainda não vi.

&emsp;O enunciado pede que o mapa seja **suficiente para reproduzir a rota da parte 1**, que é a ótima. A única forma de **garantir** isso é não deixar fronteira nenhuma.

&emsp;**Trade-off:** custo de exploração alto (635 passos para uma rota de 102), em troca da garantia de rota ótima.

##### 5.2. Por que tratar o alvo como **intransponível** durante a exploração?

&emsp;No simulador, **pisar no alvo encerra o jogo** e todos os movimentos seguintes são ignorados. Se o robô passasse pelo alvo explorando, não conseguiria terminar o mapa.

&emsp;Então o alvo é **detectado pelos sensores** (vejo onde ele está), mas o robô **nunca entra nele**. Isso não atrapalha a rota final: o alvo é o fim do caminho, então nenhum caminho ótimo precisa **atravessá-lo**.

##### 5.3. Caminhos e decisões descartados

| Descartado | Por quê |
| :--- | :--- |
| **Paredes** (`b`) | Não entram no grafo, então nenhum caminho passa por elas. |
| **Becos sem saída** | O A* não segue por eles na rota final: só levam a caminhos mais longos. Na exploração eles são visitados (preciso conhecê-los para ter certeza), mas a rota final não passa por lá. |
| **Fronteira que deixou de ser fronteira** | Os sensores veem as 8 células em volta, então às vezes, no meio do caminho, o robô já enxerga o vizinho desconhecido que queria descobrir. A fronteira perdeu o motivo de ser visitada: abandono o trajeto e escolho outra (não ando à toa). |
| **Trajeto em que um movimento falhou** | Registro a célula como parede e **replanejo** a partir de onde estou. |
| **Usar `/get_map` na parte 2** | Seria "trapacear": a parte 2 é sobre construir o mapa sozinho. O `/get_map` só é chamado **depois** da exploração, para conferir o resultado. |
| **Parar ao achar o alvo** | Não garantiria rota ótima (5.1). |
| **Só BFS na parte 1** | Funciona, mas explora mais. Mantive o BFS só como referência para provar que o A* acha o mesmo custo. |
| **Diagonais** | Os sensores veem diagonais, mas o robô **não anda** na diagonal. Diagonais ajudam a conhecer o mapa, não entram como arestas. |

##### 5.4. Como provei que o mapa da parte 2 é suficiente?

1. Salvei o mapa construído em `mapa_construido.csv`, no mesmo formato dos mapas do simulador.
2. Planejei a rota com A* **usando só o mapa construído**.
3. Dei `/reset` e só então consultei o `/get_map` **para comparar**:
   - toda célula mapeada bate com o mapa real (**0 divergências**);
   - o alvo está na posição certa (**True**);
   - o custo é igual ao da parte 1 (**102 = 102**), e a rota é idêntica célula a célula.
4. Executei a rota no simulador e o robô **chegou ao alvo** → `COMPROVADO`.

#### 6. Impeditivos

| Impeditivo | Por que acontecia | Solução |
| :--- | :--- | :--- |
| **Pisar no alvo encerra o jogo** | Regra do simulador: depois da vitória, `/move_command` sempre falha | Alvo intransponível durante a exploração (5.2) |
| **Leitura de sensor "atrasada"** | Tópico é assíncrono (100 Hz, best effort): a mensagem que chega pode ser de antes do movimento | Depois de cada passo, esperar **3 mensagens novas** antes de usar os sensores |
| **Reset não é instantâneo** | O serviço só marca o pedido; quem aplica é o loop do pygame | Esperar ~0,5 s depois do `/reset` e ler sensores novos |
| **Não sei o tamanho do mapa nem onde estou** | Parte 2 não pode usar `/get_map` | Referencial próprio com origem (0,0) + mapa em dicionário |
| **Comparar meu mapa com o real** | Referenciais diferentes (o meu começa em (0,0), o real em (1,1)) | Translação pela posição inicial real |
| **`colcon build` falhou** | O gerador de interfaces do ROS (`rosidl`) não aceita **espaço/acento** no caminho ("Área de trabalho") | Mover o workspace para `~/ponderada-m8-labirinto` |
| **Demonstração instantânea** | Sem pausa entre comandos, o robô "teleporta" na tela | Opções `--delay` e `--replay-delay` |

#### 7. Ligação com as aulas

1. **Estimar a própria pose** (aula 3) → odometria discreta na parte 2, origem (0,0).

   ↓

2. **Representar o ambiente** (aula 4) → occupancy grid com livre/ocupado/desconhecido.

   ↓

3. **Avaliar obstáculos** → paredes fora do grafo; alvo intransponível na exploração.

   ↓

4. **Planejar o caminho** → A* (Manhattan) sobre o grafo do grid.

   ↓

5. **Executar e acompanhar** → um `/move_command` por passo, conferindo `success` e `robot_pos`.

&emsp;Tudo isso comunicado pelo **ROS 2**: tópico para sensores, serviços para comandos, DDS por baixo.

#### Resumo

| Conceito | Na ponderada |
| :--- | :--- |
| Nó | Simulador `Culling_Games` + meu nó (`parte1` / `parte2`) |
| Tópico | `/culling_games/robot_sensors` (8 vizinhos, contínuo) |
| Serviço | `/move_command`, `/get_map`, `/reset` |
| Action | Não usada (cada passo é curto) |
| Mensagens | Pacote `cg_interfaces` |
| QoS | Sensor data (best effort) → esperar leituras novas |
| Pose | (linha, coluna), sem θ; movimentos absolutos |
| Posição inicial / final | `r` e `t` no mapa (parte 1); (0,0) e alvo detectado (parte 2) |
| Odometria | Soma dos movimentos bem-sucedidos; exata, sem deriva |
| Mapa | Occupancy grid (`f`, `b`, desconhecido) em dicionário |
| Exploração | Fronteira mais próxima (BFS) até não sobrar fronteira |
| SLAM | Parte 2 é um SLAM simplificado (sem deriva, sem loop closure) |
| Planejamento | A* com Manhattan (ótimo); BFS como referência |
| Prova da parte 2 | 0 divergências, mesmo custo (102), robô chegou ao alvo |

