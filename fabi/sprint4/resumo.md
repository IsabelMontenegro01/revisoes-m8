# Estudo: Do mapa ao grafo — planejamento de caminhos

## 1. Planejamento de caminhos: o que é o melhor caminho?

&emsp;Um robô precisa sair de um ponto A e chegar a um ponto B em um ambiente com obstáculos. Há várias trajetórias possíveis, e qual delas é a "melhor" depende de **como definimos o custo do caminho**.

### 1.1 Distância ou tempo?

&emsp;O **caminho ótimo** é o de **menor custo total**, mas esse custo não precisa ser a distância física:

- **Menor distância:** percorrer o menor trajeto possível;
- **Menor tempo:** chegar ao destino o mais rápido possível;
- **Menor custo:** minimizar uma função de custo que pode combinar distância, tempo, risco ou outros fatores.

&emsp;Exemplo: a **rota A** tem 10 m, mas passa por uma região em que o robô precisa andar devagar; a **rota B** tem 12 m, mas permite andar mais rápido. Para minimizar distância, A é melhor; para minimizar tempo, B pode ser melhor.

&emsp;**O ponto importante:** o algoritmo pode continuar o mesmo. O que muda é **como atribuímos os custos** às células ou arestas.

### 1.2 Grid e custo por célula

&emsp;Em um mapa em **grid**, o ambiente é dividido em células, livres ou ocupadas por obstáculos. Cada célula ou movimento recebe um custo:

| Tipo de célula | Custo |
|---|---|
| Livre | Custo normal de deslocamento |
| Com maior dificuldade | Custo maior |
| Obstáculo | **Infinito** (não pode ser atravessada) |

&emsp;Assim, o algoritmo não procura apenas um caminho livre, mas o que **minimiza o custo acumulado**.

## 2. Transformada de distância

&emsp;A **transformada de distância** calcula a distância de **todas as células livres até o objetivo**. Em vez de planejar para um único ponto inicial, ela gera um **campo de distâncias** que serve para qualquer posição de partida.

### 2.1 Como funciona?

1. Começa pelo objetivo (por exemplo, a saída de uma estação);
2. Calcula a distância das células vizinhas até ele;
3. Propaga os valores pelo grid;
4. Cada célula livre passa a guardar uma estimativa da distância até o objetivo;
5. O robô segue na direção das células com valores cada vez menores.

&emsp;Ou seja, o robô segue o **gradiente descendente** do campo de distâncias: a cada passo, vai para uma região que o aproxima do objetivo.

### 2.2 Diferença entre L1 e L2

| Distância | Fórmula | Como se move | Analogia |
|---|---|---|---|
| **L1 (Manhattan)** | \|x₂ − x₁\| + \|y₂ − y₁\| | Só horizontal e vertical, sem diagonais | Andar pelas quadras de uma cidade |
| **L2 (Euclidiana)** | √((x₂ − x₁)² + (y₂ − y₁)²) | Linha reta, permite diagonais | Distância "em linha reta" |

&emsp;Na simulação, a **L1 encontrou 26,0 m** e a **L2 encontrou 20,7 m**: a L2 achou um caminho menor porque permite diagonais.

&emsp;**Atenção:** a transformada calcula valores para **todas** as células do grid. É útil quando queremos distâncias para várias posições iniciais, mas pode exigir bastante processamento.

## 3. Algoritmo A\*

&emsp;O **A\*** é um algoritmo de busca que encontra o caminho de menor custo entre um início e um objetivo. Sua marca é usar uma **heurística** para orientar a busca, evitando explorar regiões que parecem não levar ao destino.

### 3.1 Como funciona?

&emsp;O A\* avalia cada nó com:

**f(n) = g(n) + h(n)**

- **g(n):** custo real acumulado do início até o nó atual;
- **h(n):** estimativa do custo que falta até o objetivo;
- **f(n):** estimativa do custo total do caminho passando por esse nó.

&emsp;**Exemplo intuitivo:** a célula A já percorreu 5 m e estima faltar 8 m, logo **f(A) = 13**; a célula B já percorreu 7 m e estima faltar 3 m, logo **f(B) = 10**. O A\* prioriza **B**, pois tem o menor custo total estimado.

&emsp;Ele não escolhe só pelo que falta: considera **o que já percorreu e o que ainda estima percorrer**.

### 3.2 O que é a heurística?

&emsp;A **heurística** é uma função que estima o custo restante até o objetivo, guiando a busca para a direção mais promissora.

&emsp;A propriedade-chave é a **admissibilidade**: a heurística **não pode superestimar** o custo real mínimo que falta. Isso permite ao A\* encontrar a solução ótima, desde que as demais condições do algoritmo sejam respeitadas.

### 3.3 A\* e transformada de distância

| Transformada de distância | A\* |
|---|---|
| Calcula distâncias para todas as células livres | Explora só as células necessárias para achar uma rota |
| Pode ser reutilizada por diferentes pontos iniciais | A busca é direcionada a um objetivo |
| Percorre o grid inteiro | Usa heurística para orientar a exploração |

&emsp;Na simulação, o A\* encontrou o **mesmo custo ótimo da L2 (20,7 m)**, mas expandiu apenas **150 das 870 células livres**. Essa é a vantagem da heurística: evitar explorar boa parte do grid.

&emsp;**Para guardar:** a transformada calcula um **campo de distâncias** para o mapa; o A\* procura **uma rota específica** de forma direcionada.

## 4. Replanejamento: e quando o mapa muda?

&emsp;Na prática, o ambiente pode mudar ou o mapa pode estar incompleto. Imagine um robô em uma estação que planejou passar por um corredor que parecia livre, mas, no caminho, o sensor detecta uma parede que não estava no mapa. **O caminho planejado deixa de valer.**

&emsp;A solução simples seria rodar o A\* de novo, do zero, a cada mudança. Mas isso é ineficiente quando várias alterações acontecem durante o percurso. É aí que entra o **D\***.

## 5. D\* e D\* Lite

&emsp;O **D\*** é um algoritmo de **planejamento incremental**, feito para ambientes desconhecidos, parcialmente conhecidos ou que mudam durante a navegação. Sua grande vantagem é **reaproveitar parte da busca anterior** em vez de recalcular tudo.

### 5.1 Como funciona?

1. O robô começa com um mapa incompleto e considera algumas regiões livres;
2. O algoritmo calcula um caminho até o objetivo;
3. No deslocamento, o sensor detecta um obstáculo novo;
4. O custo das células afetadas é atualizado;
5. O D\* identifica quais partes da busca foram afetadas e **recalcula só o necessário**;
6. O robô recebe o caminho atualizado.

&emsp;A diferença fundamental: o trabalho anterior **não é descartado**; o algoritmo mantém as informações da busca e corrige apenas os valores desatualizados.

### 5.2 Como o D\* Lite reaproveita a busca? (g e rhs)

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

### 5.3 Por que a busca começa pelo objetivo?

&emsp;No D\* Lite, os custos são calculados **do objetivo para a posição atual do robô**. Assim, cada célula guarda seu custo até o destino. Quando o robô se move, os valores antigos continuam úteis, porque o objetivo é o mesmo e grande parte do mapa não mudou.

### 5.4 D\* e D\* Lite são iguais?

&emsp;Não exatamente. Os dois têm o mesmo comportamento de planejamento incremental, mas com abordagens algorítmicas diferentes:

- **D\*:** algoritmo original, de Anthony Stentz;
- **D\* Lite:** versão de Koenig e Likhachev, que simplifica a implementação mantendo o comportamento incremental. É o algoritmo usado no simulador da disciplina.

### 5.5 Comparação de desempenho

&emsp;Em uma simulação com **17 replanejamentos**, as células expandidas foram:

| Método | Células expandidas nos replanejamentos |
|---|---:|
| **D\* Lite** | **58** |
| **A\* repetido** | **1.563** |

&emsp;(A busca inicial do D\* Lite, com 323 expansões, não entra nessa conta.) O D\* Lite expandiu muito menos porque **reaproveitou a busca anterior**. Mas isso não quer dizer que ele seja sempre mais rápido: a vantagem depende de **quanto o mapa muda** e de quanto da busca anterior continua útil.

### 5.6 Quando usar D\* ou A\*?

| Situação | Mais adequado |
|---|---|
| Mapa incompleto, obstáculos descobertos no percurso | D\* |
| Custos mudam com frequência, mas o objetivo é o mesmo | D\* |
| Mapa conhecido e estático | A\* |
| Objetivo muda com frequência | A\* pode ser melhor |
| Mudanças grandes invalidam boa parte da busca | A\* pode ser melhor |

&emsp;**Conexão com o Nav2:** o Nav2 **não usa D\*** como planejador padrão. Sua árvore de comportamento solicita periodicamente um novo planejamento global, refazendo a busca do zero. Isso é viável porque mapas de laboratório costumam ser pequenos e o A\* encontra caminhos rapidamente.

## 6. O problema dos grids: maldição da dimensionalidade

&emsp;Os algoritmos anteriores trabalham com grids, e essa representação fica muito cara quando aumentamos a **resolução** ou o **número de dimensões**.

### 6.1 O que acontece quando diminuímos as células?

&emsp;Em um mapa de 10 m × 10 m:

- Células de **1 m** → 10 × 10 = **100 células**;
- Células de **0,5 m** → 20 × 20 = **400 células**.

&emsp;Reduzir o tamanho da célula pela metade em 2D **multiplica por quatro** o número de células, porque a quantidade cresce nos dois eixos.

### 6.2 E se aumentarmos as dimensões?

&emsp;O problema piora quando representamos mais variáveis além da posição:

- Robô móvel em 2D: **(x, y)**;
- Robô móvel com orientação: **(x, y, θ)**;
- Braço robótico com seis juntas: **seis dimensões**, uma por ângulo de junta.

&emsp;O total de células é o **produto** das divisões em cada eixo. Com 100 divisões por dimensão em 6 dimensões: **100⁶ = 1 trilhão** de combinações.

&emsp;Esse crescimento explosivo é a **maldição da dimensionalidade**. O problema não é que A\* ou D\* sejam ruins, e sim que o número de estados cresce rápido demais em espaços com muitas dimensões.

&emsp;**Conclusão:** grids funcionam bem em espaços pequenos e de baixa dimensionalidade, mas ficam inviáveis para robôs com muitos graus de liberdade. É aí que entram os planejadores por amostragem, como **PRM** e **RRT**.

## 7. Planejamento por amostragem

&emsp;Em vez de dividir todo o espaço em células e explorar cada uma, os algoritmos por amostragem **sorteiam pontos** no espaço e verificam se são válidos (livres de colisão). Assim, não é preciso representar e explorar todos os estados possíveis.

- **PRM (*Probabilistic Roadmap*):** constrói um **grafo** de pontos amostrados;
- **RRT (*Rapidly-exploring Random Tree*):** constrói uma **árvore** que cresce a partir da posição inicial.

## 8. PRM — Probabilistic Roadmap

&emsp;O **PRM** constrói um mapa de caminhos possíveis, o **roadmap**. É especialmente útil quando há **várias consultas de caminho no mesmo ambiente**, como um robô que circula por diferentes salas de um andar de hospital usando um roadmap já pronto.

### 8.1 Como funciona?

&emsp;**Fase 1: construção do roadmap**

1. Sorteia pontos no espaço;
2. Verifica se cada ponto está livre de colisão;
3. Descarta os pontos dentro de obstáculos;
4. Conecta pontos próximos, desde que o segmento entre eles também esteja livre.

&emsp;O resultado é um **grafo**: os **nós** são posições livres e as **arestas** são conexões possíveis entre elas.

&emsp;**Fase 2: consulta de caminho** (de um início S até um objetivo G)

1. Conecta S e G aos nós próximos do roadmap;
2. Executa uma busca no grafo (por exemplo, **Dijkstra ou A\***);
3. Encontra a sequência de conexões que leva ao objetivo.

### 8.2 Por que o PRM é bom para várias consultas?

&emsp;Se o robô precisa ir de A até B e depois de C até D, e o ambiente não mudou, **não é preciso reconstruir o roadmap**: basta conectar C e D ao grafo e fazer uma nova busca.

&emsp;**Principal vantagem:** o roadmap é **construído uma vez e usado em várias consultas**.

### 8.3 Qual é a limitação do PRM?

&emsp;O PRM depende da **distribuição das amostras**. Imagine duas salas ligadas por uma **porta muito estreita**: se poucas amostras caírem perto ou dentro da passagem, o grafo fica dividido em **componentes desconectadas**. Mesmo existindo um caminho físico, o PRM pode não encontrá-lo com as amostras atuais.

### 8.4 Completude probabilística

&emsp;O PRM é **probabilisticamente completo**: se existe um caminho válido, a probabilidade de encontrá-lo **tende a 1 conforme o número de amostras aumenta** (sob as condições teóricas do método).

- **Poucas amostras:** maior chance de não achar um caminho que existe;
- **Mais amostras:** maior chance de representar as regiões necessárias e conectar início e objetivo.

&emsp;**Atenção:** isso **não** significa que existe um número fixo de amostras que sempre garante encontrar o caminho.

### 8.5 Parâmetros importantes

- **Número de amostras:** quantos pontos são sorteados;
- **Raio de conexão (ou k vizinhos):** define quais pontos podem ser conectados. Raio muito pequeno pode deixar o grafo desconectado; raio maior cria mais conexões, desde que os segmentos estejam livres.

&emsp;Na simulação: **70 amostras**, **7 descartadas** (dentro de obstáculos), **165 arestas** e caminho de **21,7 m**. O caminho foi viável, mas **maior que o ótimo de 20,7 m** do grid, porque o PRM só trabalha com os pontos sorteados e não necessariamente encontra a trajetória geometricamente mais curta.

## 9. RRT — Rapidly-exploring Random Tree

&emsp;O **RRT** também usa amostragem, mas, em vez de um grafo, constrói uma **árvore que cresce a partir da posição inicial** do robô. É especialmente útil para explorar rapidamente **espaços grandes ou de alta dimensionalidade**.

### 9.1 Como funciona?

1. **Sortear q_rand:** escolhe um ponto aleatório no espaço;
2. **Encontrar q_near:** acha o nó da árvore mais próximo desse ponto;
3. **Avançar em direção à amostra:** parte de q_near rumo a q_rand, percorrendo no máximo uma distância definida;
4. **Criar q_new:** determina o novo ponto alcançado;
5. **Verificar colisões:** checa se q_new e o segmento entre q_near e q_new estão livres;
6. **Adicionar à árvore:** se não houver colisão, adiciona q_new ligado a q_near;
7. **Repetir:** até conseguir conectar um novo nó ao objetivo.

&emsp;**Observação:** uma amostra sorteada pode cair dentro de um obstáculo, e isso não faz com que ela seja descartada de imediato. O algoritmo tenta avançar em sua direção e só então verifica se o novo ponto e o segmento são válidos.

### 9.2 Por que o RRT explora rapidamente?

&emsp;Como a árvore cresce sempre a partir do **nó mais próximo da amostra**, as regiões pouco exploradas tendem a receber novas expansões, e a árvore se espalha pelo espaço. Daí o nome ***Rapidly-exploring***.

### 9.3 O RRT encontra o caminho ótimo?

&emsp;**Não necessariamente.** O RRT tradicional busca um caminho **viável**, não o menor. O resultado pode ser irregular e ter movimentos desnecessários.

&emsp;Variantes como o **RRT\*** (*RRT Star*) melhoram isso: conforme mais amostras são adicionadas, o caminho **converge para o ótimo** (sob as condições teóricas do algoritmo).

### 9.4 RRT e PRM: qual é a diferença?

| PRM | RRT |
|---|---|
| Constrói um roadmap em forma de **grafo** | Constrói uma **árvore** |
| Adequado para **várias consultas** no mesmo ambiente | Voltado a **uma consulta**, partindo de S |
| Sorteia pontos e tenta conectá-los | Sorteia pontos e expande a árvore em direção a eles |
| Usa Dijkstra ou A\* para achar o caminho no grafo | Recupera o caminho seguindo os nós da árvore |
| Pode ter dificuldade em passagens estreitas | Também pode ter dificuldades, dependendo da geometria e da amostragem |

### 9.5 E se o robô não consegue girar no próprio eixo?

&emsp;Nem todo robô se move livremente em qualquer direção. Um veículo tipo **carro** não consegue girar no próprio eixo e mudar de orientação instantaneamente. Por isso, o planejamento precisa considerar não só a posição, mas também as **restrições de movimento** do robô.

&emsp;Na versão do RRT do livro de Corke, o movimento respeita o **raio de curva** do veículo usando **curvas de Dubins**, o que aproxima o plano das possibilidades reais de movimento.

## 10. Comparação geral dos algoritmos

| Algoritmo | Ideia principal | Quando utilizar |
|---|---|---|
| **Transformada de distância** | Calcula a distância de todas as células até o objetivo | Quando queremos um campo de distâncias reutilizável |
| **A\*** | Usa custo acumulado e heurística para direcionar a busca | Para achar um caminho em um mapa conhecido |
| **D\* / D\* Lite** | Reaproveita a busca quando o mapa muda | Quando o robô descobre obstáculos no percurso |
| **PRM** | Sorteia pontos e constrói um grafo de conexões | Para várias consultas no mesmo ambiente |
| **RRT** | Sorteia pontos e expande uma árvore a partir do início | Para explorar espaços grandes e de alta dimensionalidade |
| **RRT\*** | Expande a árvore e melhora progressivamente os caminhos | Quando também queremos convergência para o ótimo |

## 11. Como os conceitos se relacionam?

&emsp;Os algoritmos não são concorrentes: cada um resolve um problema diferente dentro do planejamento de movimento.

&emsp;**Espaço de busca representado por grid:**

- **Transformada de distância:** calcula distâncias para todas as células;
- **A\*:** encontra uma rota específica usando heurística;
- **D\* / D\* Lite:** atualiza a rota quando o mapa muda, reaproveitando a busca.

&emsp;**Espaços de busca grandes ou de alta dimensionalidade:**

- **PRM:** constrói um roadmap reutilizável para várias consultas;
- **RRT / RRT\*:** constrói uma árvore que cresce a partir do início e explora o espaço.

&emsp;A evolução segue uma lógica:

1. Encontrar caminhos ótimos em grids;
2. Atualizar esses caminhos quando o ambiente muda;
3. Perceber que grids ficam inviáveis em espaços grandes ou com muitas dimensões;
4. Usar amostragem para explorar esses espaços sem percorrer todas as possibilidades.

### Sequência mental para memorizar

**Mapa → grafo → caminho → comando · custo (distância, tempo, risco) → transformada de distância (campo para todas as células, L1 × L2) → A\* (f = g + h, heurística admissível) → mapa muda → D\* Lite (g × rhs, reaproveita a busca) → maldição da dimensionalidade → amostragem → PRM (grafo, várias consultas, completude probabilística) → RRT (árvore, explora rápido, viável) → RRT\* (converge para o ótimo).**