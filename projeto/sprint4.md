# NAVEGAÇÃO AUTÔNOMA

## Representação do ambiente por mapas

&emsp;A navegação de um robô autônomo depende de como o espaço ao redor é estruturado digitalmente. Diferentes abordagens atendem a objetivos distintos, desde a detecção de obstáculos até o planejamento global.

- **Mapas geométricos:** representam as características físicas e espaciais do ambiente:
  - *Occupancy Grid* (Grade de Ocupação): divide o espaço em células classificadas como livres, ocupadas ou desconhecidas.
  - *Landmarks* (Marcos de Referência): características reconhecíveis do ambiente cujas posições podem ser estimadas pelo robô.
  - *Nuvem de pontos* (*Point Cloud*): representa o ambiente por meio de um conjunto de pontos tridimensionais.
- **Mapas topológicos:** representam locais e suas conexões navegáveis, permitindo o planejamento global em ambientes grandes.
- **Mapas semânticos:** acrescentam significado às áreas, indicando se uma região é apropriada ou permitida para atravessar.
- **Mapas híbridos:** combinam duas ou mais representações anteriores para unir precisão geométrica, planejamento global e regras semânticas.

## Distance Transform (Transformada de Distância)

&emsp;Calcula a distância de cada célula livre do mapa até o obstáculo mais próximo, de acordo com uma métrica escolhida, gerando um "campo" de distâncias.

&emsp;Compensa computacionalmente quando há muitos pontos de partida possíveis para um mesmo objetivo, funcionando na prática como uma propagação tipo BFS/Dijkstra que parte do alvo e cobre o grid inteiro.

**Métricas de distância:**

- **Distância Manhattan ($L_1$):** calcula a distância entre dois pontos considerando apenas deslocamentos horizontais e verticais.
- **Distância Euclidiana ($L_2$):** calcula a distância em linha reta entre dois pontos.

## Costmap / Inflation

&emsp;Transforma a proximidade aos obstáculos em penalidades e zonas de segurança, evitando que o robô planeje trajetórias arriscadas.

**Exemplo prático:**

- **Rota A:** mais curta, mas passa muito perto de uma parede.
- **Rota B:** um pouco mais longa, mas mantém uma distância maior dos obstáculos.

&emsp;Uma função de custo pode atribuir penalidades maiores às células próximas das paredes. Assim, o planejador tende a preferir a rota B, mesmo que ela exija maior deslocamento.

## Mapas 2D, 2.5D e 3D

&emsp;A dimensionalidade do mapa determina a capacidade do robô de compreender variações verticais no ambiente.

- **2D:** representa apenas o plano horizontal ($X, Y$), sem informações de altura ou elevação.
- **2.5D:** utiliza uma estrutura organizada em duas dimensões ($X, Y$), mas armazena uma informação adicional de altura, elevação ou superfície para cada localização planar. Por armazenar apenas um valor de altura por posição $(X, Y)$, não consegue representar adequadamente múltiplas estruturas em alturas diferentes sobre a mesma posição horizontal (como pontes ou passarelas).
- **3D:** representam volumes completos em três dimensões, permitindo modelar diferentes estruturas em alturas distintas sobre a mesma coordenada planar.

## Octree e OctoMap

### Octree

&emsp;É uma estrutura de dados hierárquica que divide recursivamente o espaço tridimensional em oito partes menores, chamadas de octantes.

&emsp;A principal vantagem dessa estrutura é a eficiência espacial, pois nem todas as regiões do ambiente precisam ser representadas com o mesmo nível de detalhe.

### OctoMap

&emsp;Utiliza uma estrutura *Octree* para representar a ocupação tridimensional do ambiente de maneira probabilística.

&emsp;O OctoMap recebe medições espaciais — como dados de sensores de profundidade ou nuvens de pontos registradas — e atualiza a estimativa sobre o estado dos volumes. Dessa forma, o mapa não trata cada observação como uma certeza absoluta, acumulando evidências ao longo do tempo.

## Planejamento de Caminhos: Algoritmo A*

&emsp;O algoritmo A* encontra o caminho de menor custo combinando o custo real já percorrido com uma estimativa do custo restante até o destino:

- **$g(n)$:** custo real acumulado desde o início até o nó $n$.
- **$h(n)$:** heurística (estimativa do custo de $n$ até o objetivo).
- **$f(n) = g(n) + h(n)$:** custo estimado total do caminho passando por $n$.

&emsp;Durante a execução, o A* gerencia dois conjuntos principais:

- **Open Set (aberto):** contém os nós que foram descobertos, mas ainda não foram expandidos.
- **Closed Set (fechado):** contém os nós que já foram expandidos.

### Funcionamento passo a passo

**1. Inicialização**

&emsp;Insere o nó inicial na lista `OPEN`.

↓

**2. Avaliação**

&emsp;Calcula os valores de $g$, $h$ e $f$ dos nós candidatos.

↓

**3. Seleção**

&emsp;Seleciona, entre todos os nós da `OPEN`, aquele que possui o menor valor de $f$.

↓

**4. Expansão**

&emsp;Move o nó selecionado para `CLOSED`.

↓

**5. Análise de vizinhos**

&emsp;Analisa seus vizinhos e calcula os custos dos novos caminhos.

↓

**6. Atualização**

&emsp;Atualiza os custos quando encontra um caminho melhor para um nó já descoberto.

↓

**7. Repetição e reconstrução**

&emsp;Repete o processo até alcançar o objetivo e reconstrói o caminho utilizando os nós predecessores.

&emsp;**Atenção:** o A* escolhe o menor $f$ entre **todos** os candidatos da lista `OPEN`, e não apenas entre os vizinhos do nó atual. Em caso de empate, a escolha depende da regra de desempate adotada.

### Variações de busca

- **Busca Gulosa (*Greedy Best-First Search*):** utiliza $f(n) = h(n)$. Prioriza o nó que parece estar mais próximo do objetivo, ignorando o custo já percorrido. É rápida, mas não garante o caminho ótimo.
- **Dijkstra:** utiliza apenas o custo acumulado, $f(n) = g(n)$. Garante o caminho ótimo com custos diferentes, mas pode explorar muitas regiões irrelevantes para alcançar o destino.

### Heurísticas e propriedades

- **Manhattan:** adequada quando o robô pode se movimentar apenas horizontalmente e verticalmente.
- **Euclidiana:** adequada quando o deslocamento diagonal é permitido com custo proporcional à distância reta.
- **Octile:** utilizada em grids com oito direções, nos quais os movimentos horizontais e verticais possuem custo $1$ e os diagonais possuem custo $\sqrt{2}$.

&emsp;Sobre as garantias matemáticas das heurísticas:

- **Admissível:** quando nunca superestima o custo mínimo real que falta para alcançar o objetivo.
- **Consistente:** quando a estimativa nunca "cai" mais do que o custo real de dar um passo entre nós vizinhos.

---

# D* / D* Lite e PRM

## D* e D* Lite

&emsp;O D* é uma versão incremental do A*/Dijkstra que realiza a busca a partir do objetivo em direção ao robô.

&emsp;Essa inversão ocorre porque o objetivo permanece fixo enquanto a posição do robô muda continuamente. Assim, os custos calculados até o objetivo continuam válidos conforme o robô se desloca, e apenas a região afetada por uma eventual mudança no mapa precisa ser corrigida — sem recomeçar o planejamento do zero.

&emsp;**Nota:** o D* Lite altera apenas o custo computacional de replanejar, não interferindo na qualidade da localização nem do controle do robô.

## PRM (*Probabilistic Roadmap*)

&emsp;Constrói um mapa probabilístico de caminhos possíveis (o *roadmap*). É especialmente vantajoso para espaços com muitas dimensões, pois não divide o espaço em grades que crescem exponencialmente com a dimensionalidade; o custo depende apenas da quantidade de amostras sorteadas.

### Fase 1: Construção do roadmap

- Sorteia pontos aleatórios no espaço livre;
- Verifica se cada ponto está livre de colisão, descartando os que caem dentro de obstáculos;
- Conecta pontos próximos, desde que o segmento entre eles também esteja livre.

&emsp;O resultado é um grafo onde os nós são posições livres e as arestas são conexões navegáveis entre elas.

### Fase 2: Consulta de caminho (de um início $S$ até um objetivo $G$)

- Conecta $S$ e $G$ aos nós mais próximos do *roadmap*;
- Executa uma busca no grafo (como Dijkstra ou A*);
- Encontra a sequência de conexões que leva ao objetivo.

&emsp;**Principal vantagem:** o *roadmap* é construído uma única vez e reutilizado em múltiplas consultas.

&emsp;**Limitação:** o PRM depende fortemente da distribuição das amostras. Em ambientes com passagens muito estreitas (como uma porta ligando duas salas), se poucas amostras caírem dentro ou perto da passagem, o grafo pode ficar dividido em componentes desconectadas, impedindo o algoritmo de encontrar um caminho mesmo que ele exista fisicamente.

## Fluxo Geral e Comparativo de Algoritmos

### Fluxo geral da navegação

**1. Sensores**

&emsp;Coleta de dados brutos via LiDAR, câmera de profundidade e outras medições.

↓

**2. Representação do ambiente**

&emsp;Estruturação espacial por meio de *Occupancy Grid*, nuvem de pontos, *OctoMap*, etc.

↓

**3. Avaliação dos obstáculos**

&emsp;Cálculo de margens de segurança com *Distance Transform* e *Costmap*.

↓

**4. Planejamento**

&emsp;Definição e escolha da trajetória via A* ou algoritmos equivalentes.

### Comparativo entre algoritmos de busca e planejamento

| Algoritmo / Técnica | Funcionamento e Características |
|---|---|
| **BFS (Busca em largura)** | Explora por camadas: primeiro os vizinhos, depois os vizinhos dos vizinhos. Acha o caminho com menos passos quando todos custam igual. |
| **DFS (Busca em profundidade)** | Vai o mais fundo possível por um ramo antes de voltar. Acha *um* caminho, mas não garante o melhor. |
| **Dijkstra** | Expande sempre o nó com menor custo acumulado ($g$). Ótimo com custos diferentes, mas explora para todos os lados. |
| **Busca gulosa** | Expande o nó que *parece* mais perto do objetivo (só $h$). Rápida, mas não garante o ótimo. |
| **A\*** | Combina os dois: $f = g + h$. Ótimo e direcionado. |
| **D\* / D\* Lite** | Planeja e **corrige** o caminho quando o mapa muda, sem recomeçar do zero. |
| **Transformada de distância** | Calcula a distância de todas as células até um alvo, gerando um "campo" de distâncias. |
| **PRM** | Sorteia pontos livres, liga-os em um grafo (*roadmap*) e depois busca o caminho nesse grafo. |[cite: 7]

---

# TRANSFORMER

## Limitações das Arquiteturas Recorrentes (LSTM e GRU)

&emsp;As arquiteturas LSTM e GRU processam os elementos de uma sequência de maneira recorrente — isto é, um elemento por vez — mantendo as informações anteriores em um estado interno. Esse paradigma impõe três limitações principais:

- **Processamento sequencial:** impede o processamento simultâneo (paralelo) de todos os elementos da sequência.
- **Dependência de informações anteriores:** exige que o modelo transmita informações passo a passo de um elemento para o próximo.
- **Dificuldade com dependências distantes:** mesmo com portas de memória, relações entre palavras muito afastadas na frase podem se perder ou enfraquecer ao longo do percurso.

## A Inovação do Transformer e Codificação Posicional

&emsp;A principal inovação do *Transformer* foi permitir que cada palavra analisasse diretamente todas as outras palavras da sequência em paralelo, identificando quais são relevantes para compreender seu contexto sem depender de passos intermediários.

$$\text{Representação inicial} = \text{Embedding} + \text{Positional Encoding}$$

### Embedding vs. Positional Encoding

- **Embedding:** indica **o que é** o token. Trata-se de um vetor aprendido durante o treinamento, no qual palavras usadas em contextos parecidos ficam próximas no espaço vetorial.
- **Positional Encoding (Codificação Posicional):** indica **onde** o token está na sequência e é somado ao vetor de *embedding*. Não carrega significado semântico, apenas informação de ordem.

### Senoides para Posição

&emsp;Para criar padrões numéricos distintos para cada posição sem precisar aprender um vetor fixo por índice, o Transformer utiliza funções senoidais de diferentes frequências:

- **Frequências rápidas:** distinguem posições vizinhas com alta precisão.
- **Frequências lentas:** distinguem posições distantes ao longo da frase.

&emsp;**Harmonização:** assim como notas musicais de várias frequências formam um acorde mais rico do que uma nota isolada, a combinação de várias ondas senoidais gera uma assinatura única por posição, distinguindo posições e distâncias de forma muito mais rica do que uma única onda.

## Mecanismo de Atenção e Self-Attention

&emsp;**Atenção** é o mecanismo que permite ao modelo identificar quais palavras de uma sequência são mais relevantes para interpretar determinado token. Em vez de tratar todas as palavras com a mesma importância, o modelo atribui pesos diferentes às informações disponíveis.

&emsp;**Self-Attention** ocorre quando uma palavra direciona sua atenção para outras palavras da **própria sequência** de entrada.

**Principal vantagem:**

&emsp;Uma palavra pode se relacionar diretamente com outra que esteja muito distante na frase, sem precisar transmitir essa informação por todos os elementos intermediários, como ocorria nas RNNs.

### Query, Key e Value

&emsp;Para calcular a atenção, cada token gera três vetores distintos:

- **Query ($Q$):** representa o que o token está procurando.
- **Key ($K$):** representa as características utilizadas para identificar se aquele token é relevante para uma consulta.
- **Value ($V$):** representa o conteúdo efetivo que o token entrega caso seja considerado relevante.

### Como os pesos de atenção são calculados?

**1. Comparação (Produto Escalar)**

&emsp;O modelo compara a *Query* ($Q$) de um token com as *Keys* ($K$) de todos os outros tokens utilizando o produto escalar. Quanto maior a compatibilidade entre os vetores, maior tende a ser a pontuação.

↓

**2. Normalização (Softmax)**

&emsp;Aplica a função *Softmax* para transformar essas pontuações em pesos normalizados (probabilidades que somam 1).

↓

**3. Combinação Ponderada**

&emsp;Multiplica os pesos pelos respectivos vetores *Value* ($V$), determinando quanto cada token contribuirá para a representação final contextualizada.

### Multi-Head Attention e Paralelismo

&emsp;Ao utilizar múltiplas cabeças de atenção (*Multi-Head Attention*), diferentes cabeças podem se especializar em aprender padrões distintos simultaneamente, tais como:

- Relações entre pronomes e seus referentes;
- Relações entre verbos e seus sujeitos;
- Relações entre palavras semanticamente relacionadas.

&emsp;**Paralelismo e Máscara Causal:** diferentemente das redes recorrentes, onde cada token aguardava a análise do anterior, no Transformer todos os tokens comparam suas *Queries* e *Keys* em paralelo. Uma ressalva importante vale para modelos autoregressivos como o **GPT**: devido ao uso da **máscara causal**, cada token só pode avaliar os tokens anteriores a ele, e não os futuros.