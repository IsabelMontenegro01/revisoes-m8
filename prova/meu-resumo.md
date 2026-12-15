# LIDERANÇA

## As 5 Disfunções de uma Equipe (Pirâmide)

&emsp;As disfunções estruturam-se de forma hierárquica, da base até o topo:

1. **Base — Falta de confiança:** ausência de vulnerabilidade e abertura entre os membros.
2. **Medo de conflitos:** receio de debater ideias abertamente e gerar atritos produtivos.
3. **Falta de comprometimento:** ausência de adesão genuína às decisões tomadas pelo grupo.
4. **Evitar responsabilizar os outros:** relutância em cobrar padrões de entrega e comportamento dos colegas.
5. **Topo — Falta de atenção aos resultados:** priorização de interesses individuais ou departamentais acima das metas coletivas.

## Os 5 Cs (Competência dos Membros de Equipe)

&emsp;Os 5 Cs representam o contraponto positivo às cinco disfunções:

- **Cooperação**
- **Coordenação**
- **Comunicação**
- **Conforto**
- **Resolução de conflitos**

## Motivação Extrínseca

&emsp;A motivação extrínseca — focada em incentivos financeiros, bônus e prêmios individuais — costuma estimular comportamentos egoístas que geram benefícios imediatos para uma única pessoa, mas prejudicam a coesão e o desempenho do grupo no longo prazo.

---

# NEGÓCIOS

## Pre-mortem

&emsp;A técnica de *pre-mortem* parte de uma inversão lógica: em vez de perguntar *"o que pode dar errado?"*, a equipe assume que o projeto **já deu errado** no futuro e trabalha de trás para frente explicando os motivos do fracasso.

## Canais e Experiência do Cliente

- **Multicanal:** canais operam separados com gestão por silos. O objetivo é maximizar a venda de cada canal isoladamente.
- **Omnichannel:** canais operam integrados com gestão unificada da jornada. O objetivo é otimizar a experiência total do cliente e a venda global.
- **Research Shopping:** comportamento do consumidor de pesquisar informações em um canal e efetuar a compra em outro:
  - *Webrooming:* pesquisa online e compra na loja física.
  - *Showrooming:* examina o produto na loja física e finaliza a compra online.
- **Figital (*Phygital*):** união entre os mundos físico e digital, descrevendo tanto a experiência de compra quanto o próprio perfil do consumidor. Em resumo, *omnichannel* é a integração operacional por trás do balcão, enquanto *phygital* é o que o cliente percebe e sente na frente dele.

## Invenção, Inovação e Disrupção

&emsp;**Funcionar é invenção; ser adotado é inovação.**

- **Destruição criativa:** processo pelo qual o empreendedorismo introduz algo novo no mercado e, simultaneamente, torna obsoleto e destrói algo antigo (exemplo clássico: o automóvel substituindo a carruagem).
- **Inovação incremental:** melhora continuamente processos, produtos ou serviços dentro do modelo que já existe.
- **Inovação radical:** transforma o paradigma e muda completamente o quadro de referência do setor.
- **Disrupção:** processo pelo qual uma empresa menor — geralmente com menos recursos — desafia uma empresa estabelecida entrando pela base do mercado (segmentos negligenciados ou de menor margem) e escalando gradualmente para o topo. Pode ocorrer como disrupção de **baixo custo** ou de **novo mercado**.

---

# FABI (Navegação Autônoma e ROS 2)

## 1. Representação do Ambiente por Mapas

&emsp;Diferentes estruturas de representação espacial atendem a propósitos específicos na navegação robótica:

- **Mapas geométricos:** representam as características físicas e espaciais do ambiente:
  - *Occupancy Grid* (Grade de Ocupação): divide o espaço em células classificadas como livres, ocupadas ou desconhecidas.
  - *Landmarks* (Marcos de Referência): características reconhecíveis do ambiente cujas posições podem ser estimadas pelo robô.
  - *Nuvem de pontos* (*Point Cloud*): representa o ambiente por meio de um conjunto de pontos tridimensionais.
- **Mapas topológicos:** representam locais e conexões para permitir o planejamento global em ambientes grandes.
- **Mapas semânticos:** indicam o significado funcional das áreas, definindo se uma região é apropriada ou permitida para atravessar.
- **Mapas híbridos:** combinam duas ou mais abordagens anteriores.

## 2. Distance Transform (Transformada de Distância)

&emsp;Calcula a distância de cada célula livre até o obstáculo mais próximo (para segurança) ou a distância de todas as células livres até o objetivo (para navegação), de acordo com uma métrica escolhida.

### 2.1 Como funciona (campo de distâncias até o objetivo)?

**1. Inicialização no alvo**

&emsp;Começa pelo objetivo (por exemplo, a saída de uma estação).

↓

**2. Cálculo imediato**

&emsp;Calcula a distância das células vizinhas diretamente adjacentes até ele.

↓

**3. Propagação**

&emsp;Propaga os valores acumulativos pelo restante do grid.

↓

**4. Campo de estimativas**

&emsp;Cada célula livre passa a guardar uma estimativa da distância até o objetivo.

↓

**5. Descida do gradiente**

&emsp;O robô segue o gradiente descendente do campo de distâncias, movendo-se na direção das células com valores cada vez menores até atingir o destino.

&emsp;**Vantagem:** o mapa de distâncias calculado pode ser reutilizado para diferentes pontos iniciais sem necessidade de recálculo.

### 2.2 Métricas de distância

- **Distância Manhattan ($L_1$):** calcula a distância entre dois pontos considerando apenas deslocamentos horizontais e verticais.
- **Distância Euclidiana ($L_2$):** calcula a distância em linha reta entre dois pontos.

## 3. Costmap / Inflation

&emsp;Transforma a proximidade aos obstáculos em penalidades e zonas de segurança.

**Exemplo prático:**

- **Rota A:** mais curta, mas passa muito perto de uma parede.
- **Rota B:** um pouco mais longa, mas mantém uma distância segura dos obstáculos.

&emsp;Uma função de custo atribui penalidades maiores às células próximas das paredes. Assim, o planejador tende a preferir a rota B, mesmo que ela exija maior deslocamento.

## 4. Mapas 2D, 2.5D e 3D

- **2D:** representa apenas o plano horizontal ($X, Y$), sem dados de elevação.
- **2.5D:** utiliza uma estrutura organizada em duas dimensões ($X, Y$), mas armazena uma informação adicional de altura, elevação ou superfície para cada localização planar. Por guardar apenas um valor de altura por posição $(X, Y)$, não consegue representar múltiplas estruturas em alturas diferentes sobre a mesma posição horizontal.
- **3D:** representam volumes completos, permitindo modelar diferentes estruturas em alturas distintas sobre a mesma coordenada planar.

## 5. Octree: Subdivisão Hierárquica do Espaço

&emsp;É uma estrutura de dados hierárquica que divide recursivamente o espaço tridimensional em oito partes menores, chamadas de octantes. Sua principal vantagem é a economia de memória e processamento, pois nem todas as regiões precisam ser representadas com o mesmo nível de detalhe.

## 6. OctoMap: Mapa Probabilístico de Ocupação 3D

&emsp;Utiliza uma estrutura *Octree* para representar a ocupação tridimensional do ambiente de maneira probabilística.

&emsp;Ao receber medições espaciais (como sensores de profundidade ou nuvens de pontos), o OctoMap atualiza a estimativa sobre o estado dos volumes. Dessa forma, o mapa não trata cada observação isolada como certeza absoluta, acumulando evidências ao longo do tempo.

## 7. Planejamento de Caminhos: Algoritmo A*

&emsp;O A* calcula trajetórias ótimas equilibrando o custo real já percorrido e a estimativa restante:

- **$g(n)$:** custo real acumulado desde o início até o nó $n$.
- **$h(n)$:** heurística (estimativa de custo até o destino).
- **$f(n) = g(n) + h(n)$:** custo estimado total.

&emsp;O algoritmo opera gerenciando dois conjuntos:

- **Open Set (aberto):** nós descobertos, mas ainda não expandidos.
- **Closed Set (fechado):** nós que já foram expandidos.

### 7.1 Funcionamento passo a passo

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

&emsp;**Atenção:** o A* escolhe o menor $f$ entre **todos** os candidatos da `OPEN`, não apenas entre os vizinhos do nó atual. Em caso de empate, a escolha depende da regra de desempate adotada.

### 7.2 Algoritmos correlatos

### i) Busca Gulosa (*Greedy Best-First Search*):

&emsp;Utiliza $f(n) = h(n)$. Prioriza o nó que parece estar mais próximo do objetivo, ignorando o custo já percorrido.

### ii) Dijkstra:

&emsp;Utiliza apenas o custo acumulado, $f(n) = g(n)$. Pode explorar muitas regiões irrelevantes para alcançar o destino.

### iii) Heurísticas: Manhattan, Euclidiana e Octile

- **Manhattan:** adequada quando o robô pode se movimentar apenas horizontalmente e verticalmente.
- **Euclidiana:** adequada quando o deslocamento diagonal é permitido com custo compatível.
- **Octile:** utilizada em grids com oito direções, nos quais movimentos horizontais e verticais possuem custo $1$ e diagonais possuem custo $\sqrt{2}$.

&emsp;**Admissibilidade:** uma heurística é admissível quando nunca superestima o custo mínimo real que falta para alcançar o objetivo.

## 8. Fluxo Geral da Navegação

**1. Sensores**

&emsp;Leituras de LiDAR, câmera de profundidade e outras medições.

↓

**2. Representação do ambiente**

&emsp;Construção de *Occupancy Grid*, nuvem de pontos, *OctoMap*, etc.

↓

**3. Avaliação dos obstáculos**

&emsp;Processamento via *Distance Transform* e *Costmap*.

↓

**4. Planejamento**

&emsp;Execução do A* e escolha do caminho.

## 9. Arquitetura ROS 2 e Nav2

&emsp;O **ROS 2** é a infraestrutura que organiza a comunicação entre os componentes do sistema robótico por meio de **nós** (cada um responsável por uma função específica), que interagem via:

- **Tópicos:** comunicação assíncrona por publicação e assinatura (*pub/sub*).
- **Serviços:** comunicação síncrona por solicitação e resposta (*request/response*).
- **Ações (*Actions*):** tarefas de longa duração que exigem acompanhamento contínuo (*feedback*) e podem ser canceladas.

&emsp;Ferramentas principais do ecossistema:

- **Gazebo:** simulador que permite criar ambientes virtuais para testes.

- **Nav2:** conjunto de ferramentas de navegação para ROS 2 que permite planejar caminhos, controlar o deslocamento e lidar com obstáculos, dividido em:
  - *Planejador (Planner):* calcula a rota até o destino.
  - *Controlador (Controller):* transforma o caminho planejado em comandos de movimento.
  - *Navegador (Navigator):* coordena o processo de navegação como um todo.

### 9.1 Reação ao surgimento de um obstáculo

**1. Detecção**

&emsp;Os sensores identificam o obstáculo.

↓

**2. Atualização**

&emsp;O sistema atualiza as informações do mapa/costmap.

↓

**3. Ajuste local**

&emsp;O *Controller* ajusta o movimento para desviar localmente, conforme sua configuração.

↓

**4. Solicitação de replanejamento**

&emsp;Se o desvio local não bastar, o *Navigator* coordena uma nova solicitação de planejamento.

↓

**5. Nova rota**

&emsp;O *Planner* calcula uma rota alternativa.

↓

**6. Execução**

&emsp;O *Controller* passa a seguir o novo caminho.

## 10. Cinemática, Pose e Referenciais

- **Posição:** onde o robô está localizado em determinado referencial.
- **Orientação:** para qual direção o robô está voltado.
- **Pose:** combinação da posição com a orientação.
- **Odometria:** estimativa da pose somando os deslocamentos medidos ao longo do tempo.

### 10.1 Restrição Não Holonômica vs. Omnidirecional

- **Robô diferencial (não holonômico):** utiliza rodas que permitem avançar, recuar e girar, mas não permitem deslocamento lateral instantâneo no modelo ideal (exige manobras semelhantes à baliza de um carro).
- **Robô omnidirecional:** equipado com rodas especiais (como *mecanum*), pode realizar deslocamentos laterais instantâneos.

### 10.2 Gimbal Lock

&emsp;Singularidade na representação por ângulos de Euler onde os eixos associados às rotações de *Roll* e *Yaw* ficam alinhados, fazendo com que se perca a independência entre essas duas rotações. Para contornar essa singularidade, utilizam-se **matrizes de rotação** ou **quaternions**.

### 10.3 Árvore de Referenciais (TF)

- **`map`:** referencial global fixo do ambiente.
- **`odom`:** referencial local contínuo usado para estimar o deslocamento.
- **`base_link`:** referencial preso à estrutura física do robô.

## 11. Algoritmo D*

&emsp;O **D\*** é um algoritmo de planejamento incremental desenvolvido para ambientes desconhecidos, parcialmente conhecidos ou que sofrem alterações dinâmicas durante a navegação. Sua grande vantagem é reaproveitar parte da busca anterior em vez de recalcular toda a rota do zero.

---

# MURILO (Algoritmos em Grafos)

## BFS (Busca em Largura)

&emsp;Explora todos os vizinhos mais próximos em camadas antes de avançar para os mais distantes, utilizando uma estrutura de **fila** (FIFO — quem chega primeiro é atendido primeiro). Encontra o caminho com o **menor número de arestas** em grafos não ponderados.

## Dijkstra

&emsp;Encontra o caminho de menor custo acumulado desde a origem em grafos com pesos não negativos. Utiliza uma **heap binária** (fila de prioridade que mantém o menor elemento organizado no topo para retirada imediata, evitando varrer todos os vértices).

**Etapas principais:**

1. **Escolher o próximo vértice:** seleciona o vértice com a menor distância acumulada entre aqueles ainda não fechados.
2. **Relaxar as arestas:** verifica se passar pelo vértice selecionado melhora as distâncias conhecidas até seus vizinhos.

## Algoritmo de Prim e Árvore Geradora Mínima (MST)

&emsp;O algoritmo de **Prim** encontra uma forma de conectar todos os vértices de um grafo com o menor custo total possível, utilizando uma *min-heap* (onde cada nó pai é menor ou igual aos filhos) para selecionar rapidamente a aresta mais barata.

&emsp;O subgrafo resultante é uma **Árvore Geradora Mínima (MST)**, que deve atender obrigatoriamente a três condições:

1. **Conectar todos os vértices:** nenhum ponto pode ficar isolado.
2. **Não formar ciclos:** não pode haver caminhos fechados redundantes.
3. **Ter o menor custo total possível:** a soma dos pesos de todas as arestas selecionadas deve ser mínima.

## Algoritmo A*

&emsp;Utiliza uma **fila de prioridade** (onde sai primeiro o elemento de maior prioridade/menor custo) para encontrar a rota de menor custo entre origem e destino combinando o custo real percorrido ($g$) e a heurística restante ($h$).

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

&emsp;**Nota:** o A* escolhe o menor $f$ entre todos os candidatos da lista `OPEN`, e não apenas entre os vizinhos imediatos do nó atual.

---

# JEFF (Processamento de Linguagem Natural e Deep Learning)

## TF-IDF e Similaridade de Cosseno

### Métricas de Frequência

- **TF (*Term Frequency*):** quantidade de vezes que uma palavra aparece em um documento específico.
- **DF (*Document Frequency*):** em quantos documentos diferentes aquela palavra aparece.
- **IDF (*Inverse Document Frequency*):** atribui maior peso às palavras raras no conjunto de documentos (*corpus*) e menor peso às palavras muito comuns.

&emsp;**Exemplo:** em avaliações de uma cafeteria, a palavra *"café"* aparece em quase todos os textos (baixo IDF, pouco poder de diferenciação), enquanto *"canela"* aparece em poucas avaliações (alto IDF, alto poder de diferenciação).

&emsp;O **TF-IDF** combina ambas as medidas: uma palavra recebe *peso alto quando aparece frequentemente no documento analisado e é relativamente rara no restante do corpus*.

### Similaridade de Cosseno

&emsp;Permite comparar vetores (como os gerados por TF-IDF) para medir semelhança entre textos e realizar buscas:

- **Cosseno próximo de $1$:** vetores apontam para direções semelhantes (alta similaridade).
- **Cosseno próximo de $0$:** vetores são aproximadamente perpendiculares (sem relação).
- **Cosseno próximo de $-1$:** vetores apontam em direções opostas.

## Word2Vec e Embeddings

&emsp;O **Word2Vec** busca representar palavras numericamente de modo que termos usados em contextos parecidos possuam vetores próximos no espaço.

- **Hipótese distribucional:** palavras que aparecem em contextos semelhantes tendem a ter significados ou funções semelhantes.
- **Embedding:** representação densa de uma palavra por meio de um vetor numérico.
- **Janela de contexto:** define quantas palavras ao redor da palavra-alvo serão analisadas como contexto.
- **Matrizes de pesos:** $W_{\text{in}}$ representa a palavra de entrada; $W_{\text{out}}$ representa as palavras previstas na saída.

### Arquiteturas de treinamento

- **Skip-gram:** recebe uma palavra central e tenta prever as palavras ao redor dela.
- **CBOW (*Continuous Bag of Words*):** recebe as palavras do contexto e tenta prever a palavra central.

| Abordagem | Papel no processamento |
|---|---|
| **TF-IDF** | Calcula o peso estatístico das palavras por documento para identificar termos que diferenciam frases. |
| **Word2Vec** | Aprende relações semânticas de uso (ex.: *café* e *chá* aparecem em contextos parecidos e ganham vetores próximos). |

## Arquiteturas Sequenciais: RNN, LSTM e GRU

&emsp;**RNN, LSTM, GRU e Transformer** são arquiteturas de redes neurais aplicadas a sequências de dados (frases, textos, áudios e séries temporais), não sendo exclusivas do PLN.

### RNN (Rede Neural Recorrente)

&emsp;Processa sequências transmitindo informações de uma etapa para a próxima por meio do **estado oculto (*hidden state*)**, utilizando os mesmos pesos para todas as palavras.

&emsp;A cada passo, a RNN recebe a representação numérica da palavra atual e atualiza seu estado oculto. Sua principal limitação é o **desaparecimento do gradiente**, que dificulta preservar informações por muitas etapas.

### LSTM (*Long Short-Term Memory*)

&emsp;Mantém duas memórias ao longo da leitura da sequência, utilizando a mesma célula e os mesmos pesos em todas as palavras:

- **`c` (*Cell State*):** memória de longo prazo.
- **`h` (*Hidden State*):** estado oculto usado como saída da camada e no cálculo das portas seguintes.

&emsp;Possui **três portas** para controlar o fluxo de informação:

- **Esquecimento (*Forget*):** controla quanto da memória anterior continua armazenado.
- **Entrada (*Input*):** controla quanto do novo valor será escrito na memória.
- **Saída (*Output*):** controla quanto da memória `c` será utilizado para produzir o estado `h`.

### GRU (*Gated Recurrent Unit*)

&emsp;Simplifica a LSTM mantendo uma **única memória** (representada por `h`) e **duas portas**:

- **Atualização (*Update*):** controla quanto do estado anterior será mantido e quanto será substituído pelo novo valor.
- **Reinício (*Reset*):** controla quanto do estado anterior participa do cálculo do novo valor.

## Seq2Seq e Mecanismo de Atenção

&emsp;Arquitetura utilizada para transformar uma sequência de entrada em outra sequência de saída:

- **Encoder:** lê toda a frase de entrada e a resume em vetores internos.
- **Decoder:** produz a sequência de saída (ex.: tradução), uma palavra por vez.

### Fluxo do Encoder

**1. Frase em português**

&emsp;Conversão das palavras em IDs numéricos.

↓

**2. Embedding**

&emsp;Transformação de cada ID em um vetor denso.

↓

**3. LSTM**

&emsp;Leitura sequencial da frase inteira, palavra por palavra.

↓

**4. Estados finais (`h` e `c`)**

&emsp;Resumo da frase entregue para inicializar o Decoder.

&emsp;**Atenção:** cria um caminho direto adicional entre o Encoder e o Decoder, permitindo que o Decoder consulte os estados do Encoder correspondentes a **todas** as palavras de entrada a cada passo, em vez de depender apenas do resumo final.

## Transformers

&emsp;Superam as limitações das redes recorrentes (processamento sequencial, dependência passo a passo e perda de dependências distantes) permitindo que cada palavra analise diretamente todas as outras palavras da sequência em paralelo.

$$\text{Representação inicial} = \text{Embedding} + \text{Positional Encoding}$$

### Positional Encoding (Codificação Posicional)

&emsp;Utiliza funções senoidais de diferentes frequências para criar padrões numéricos únicos para cada posição:

- **Senoides que variam rápido:** representam diferenças de posição mais locais.
- **Senoides que variam devagar:** representam padrões ao longo de posições mais distantes.

### Atenção e Multi-Head Attention

&emsp;A **Atenção** permite ao modelo atribuir pesos diferentes às palavras da sequência para interpretar um token específico, operando por meio de três vetores:

- **Query ($Q$):** o que o token está procurando.
- **Key ($K$):** características usadas para identificar se o token é relevante para uma consulta.
- **Value ($V$):** conteúdo efetivo entregue pelo token caso seja relevante.

&emsp;Na arquitetura **Multi-Head Attention**, diferentes cabeças aprendem simultaneamente padrões distintos (como relações entre pronomes e referentes ou entre verbos e sujeitos). Ao final, os resultados de todas as cabeças são concatenados e passam por uma transformação linear para gerar uma representação conjunta.