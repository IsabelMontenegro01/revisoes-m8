# EKF (*Extended Kalman Filter*)

## Conceitos Fundamentais de Localização

&emsp;**Localização** é o processo de estimar a pose de um robô a partir das informações coletadas pelos sensores e dos dados de movimento.

- **Pose (em relação ao robô):** representa a combinação da posição e da orientação do robô.
- **Localização:** relaciona a pose do robô tanto a si mesmo quanto ao mapa do ambiente.

### Odometria vs. Localização

- **Odometria:** estima o quanto o robô se movimentou ao longo do tempo.
- **Localização:** estima efetivamente onde o robô está no ambiente.

### Tipos de Localização e Erros

- **Localização relativa:** estima a pose atual a partir da pose anterior e do movimento observado.
- **Localização absoluta:** relaciona o robô a uma referência conhecida no mapa, em vez de depender somente do movimento anterior.

&emsp;Durante o deslocamento, o sistema está sujeito a dois tipos principais de falhas de medição:

- **Erros sistemáticos:** são determinísticos, repetíveis e apresentam um viés constante (ex.: diâmetro real da roda diferente do valor configurado).
- **Erros aleatórios:** são imprevisíveis e seguem um modelo de ruído sem viés (ex.: deslizamento das rodas, irregularidades do piso e ruído elétrico).

## Funcionamento do EKF

&emsp;O **EKF** acompanha uma estimativa principal de onde o robô está, calcula o grau de incerteza dessa estimativa e a corrige sempre que recebe medições confiáveis dos sensores.

### Representação Probabilística (Elipse de Incerteza)

- **Média:** representa a pose estimada — isto é, onde o robô acredita estar (corresponde ao centro da elipse).
- **Covariância:** representa a incerteza dessa estimativa (define o tamanho e a inclinação da elipse).

### Ciclo do EKF

**1. Estimativa inicial:** O robô começa com uma pose inicial estimada e uma incerteza associada.

**2. Predição:** O robô utiliza o modelo de movimento e a odometria para calcular sua nova pose. Ao mesmo tempo, propaga a incerteza anterior e incorpora os ruídos do movimento.

**3. Correção:** Compara as medições reais dos sensores com as medições esperadas pelo modelo de observação, utilizando essa diferença para corrigir a pose estimada e ajustar sua incerteza.

**4. Nova estimativa:** Resulta em uma pose atualizada com incerteza menor ou maior, dependendo da qualidade das informações disponíveis.

### Não Linearidade e Jacobianas

&emsp;O Filtro de Kalman tradicional utiliza modelos lineares, mas o movimento real de um robô envolve funções não lineares (como operações com seno e cosseno). O EKF soluciona esse problema utilizando **Jacobianas** para aproximar localmente uma função não linear por uma função linear.

&emsp;**Matrizes Jacobianas:** representam como pequenas variações nas entradas afetam as saídas de um modelo, utilizando uma aproximação de primeira ordem da série de Taylor. Com isso, o EKF consegue propagar a incerteza em modelos não lineares.

### Limitações do EKF

- **Hipótese única:** por manter apenas uma representação Gaussiana principal, não consegue representar adequadamente duas possibilidades separadas simultaneamente (como dois corredores visualmente idênticos).
- **Associação de *landmark* incorreta:** se o sistema associa uma observação ao marco de referência errado, pode realizar uma correção inadequada e divergir.

---

# FILTRO DE PARTÍCULAS

## Conceito Geral

&emsp;Diferentemente do EKF, o **Filtro de Partículas** trabalha com múltiplas hipóteses simultâneas, sendo especialmente útil quando o robô não sabe sua posição inicial ou quando o ambiente possui regiões muito semelhantes. Cada **partícula** representa uma hipótese distinta de pose.

## Ciclo do Filtro de Partículas

**1. Inicialização:** Cria as partículas iniciais, representando possíveis hipóteses de onde o robô pode estar.

**2. Predição:** Atualiza a posição de cada partícula considerando o movimento executado pelo robô e os ruídos associados.

**3. Ponderação:** Compara as previsões de cada partícula com as medições reais dos sensores para atribuir pesos e avaliar quais posições fazem mais sentido.

**4. Reamostragem:** Seleciona as partículas de acordo com seus pesos, gerando mais cópias das hipóteses mais favorecidas e descartando as improváveis.

## Modos de Inicialização

- **Localização Global:** as partículas são distribuídas uniformemente por todo o espaço livre do mapa, com diferentes orientações, pois a posição inicial é totalmente desconhecida.
- **Localização Local:** as partículas são concentradas próximas a uma pose inicial aproximada, respeitando a incerteza fornecida.

## Modelos de Observação (Ponderação)

- **Beam Model:** compara a distância medida pelo feixe do LiDAR com a distância esperada até um obstáculo, considerando a posição da partícula e o mapa.
- **Likelihood Field:** calcula a compatibilidade da medição do LiDAR verificando a distância entre os pontos detectados e os obstáculos mais próximos no mapa.

## Desafios: Degeneração e Problema do Robô Sequestrado

- **Degeneração e perda de diversidade:** ocorre quando poucas partículas concentram praticamente toda a importância; a reamostragem passa a gerar muitas cópias dessas poucas hipóteses, eliminando outras possibilidades válidas.
- **Robô sequestrado (*Kidnapped Robot*):** se o robô for transportado subitamente para outro local e nenhuma partícula representar a nova pose real, a ponderação e a reamostragem por si sós não conseguem criar essa hipótese. Para recuperar a localização, é necessário injetar novas partículas aleatórias ou reinicializar o filtro.

## AMCL (*Adaptive Monte Carlo Localization*)

&emsp;O **AMCL** aprimora o filtro de partículas tradicional adaptando dinamicamente a quantidade de partículas por meio de um mecanismo chamado **KLD-sampling**, buscando equilibrar a qualidade da representação e o custo computacional:

- **Alta incerteza ou múltiplas hipóteses:** o algoritmo aumenta o número de partículas para cobrir melhor as possibilidades.
- **Robô bem localizado (partículas concentradas):** o algoritmo reduz o número de partículas, economizando processamento.