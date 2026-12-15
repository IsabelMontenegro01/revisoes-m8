# EKS

## 1. Pose e localização

&emsp;Localização é o processo de estimar essa pose a partir de informações dos sensores e do movimento.

## 2. Localização relativa e absoluta

### 2.1. Localização relativa (Dead Reckoning)

&emsp;Estima a pose atual a partir da pose anterior e do movimento observado.

&emsp;Exemplo: o robô sabe que estava na posição \((2,3)\), avançou 2 metros e girou \(30^\circ\). Com essas informações, calcula sua nova pose.

&emsp;Sensores utilizados:
- Encoders: medem o deslocamento das rodas.
- IMU: fornece informações de aceleração e velocidade angular.
- Odometria visual: estima o movimento por imagens.
- LiDAR: pode contribuir para estimar o movimento.

### 2.2. Localização absoluta

&emsp;Relaciona o robô a uma referência conhecida, em vez de depender somente do movimento anterior.

&emsp;Exemplos:
- GNSS: posição em um referencial geográfico.
- Landmarks conhecidos: objetos ou marcadores cuja posição é conhecida.

## 3. Erros sistemáticos × aleatórios

### 3.1. Erros sistemáticos

&emsp;São erros determinísticos, repetíveis e que apresentam um viés.

&emsp;Exemplos:
- Diâmetro real da roda diferente do valor configurado.
- Bitola incorreta.
- Desalinhamento das rodas.
- Offset do giroscópio.

### 3.2. Erros aleatórios

&emsp;São imprevisíveis e, no modelo de ruído sem viés, possuem média zero.

&emsp;Exemplos:
- Deslizamento das rodas.
- Irregularidades do piso.
- Quantização do encoder.
- Ruído elétrico.

## 4. A pose como variável aleatória: média e covariância

&emsp;Até aqui, falamos da pose estimada como se fosse um valor exato. Mas o robô não tem certeza absoluta sobre sua posição.

&emsp;A aula representa a pose como uma variável aleatória gaussiana:

\[\mathbf{x}\sim\mathcal{N}(\boldsymbol{\mu},P)\]

- Média (\(\mu\)): representa a pose mais provável estimada pelo filtro, ou seja, os valores estimados de \(x\), \(y\) e \(\theta\).

- Covariância (\(P\)): representa a incerteza associada à estimativa.
  - Elementos da diagonal: variâncias de cada variável.
  - Elementos fora da diagonal: covariâncias, que indicam como as incertezas de duas variáveis estão relacionadas.

>EKF não atualiza apenas a posição estimada: ele também atualiza o quanto confia nela.

## 5. Propagação da incerteza

&emsp;Quando o robô se movimenta, a incerteza anterior é propagada e recebe a contribuição do ruído do movimento.

&emsp;A incerteza anterior é propagada pelo modelo de movimento e recebe a contribuição do ruído da movimentação.

#### Por que precisamos da jacobiana?

&emsp;A jacobiana representa localmente como pequenas variações nas variáveis de entrada afetam as variáveis de saída.

## 6. Filtro de Kalman: quanto confiar em cada fonte?

&emsp;Imagine que temos duas informações:

1. A posição predita pelo movimento.
2. A posição medida por um sensor.

&emsp;O filtro precisa combinar as duas, considerando a incerteza de cada uma.

- Se a predição tem muita incerteza e a medição é confiável, dá mais peso à medição.
- Se a predição é confiável e a medição tem muito ruído, dá mais peso à predição.

## 7. Por que precisamos do EKF?

&emsp;O Filtro de Kalman tradicional funciona com modelos lineares.

&emsp;Mas o movimento de um robô móvel envolve funções não lineares (seno e cosseno).

&emsp;O Filtro de Kalman Estendido (EKF) permite trabalhar com esses modelos não lineares por meio de uma aproximação local usando jacobianas.

&emsp;O EKF mantém o modelo não linear, mas aproxima localmente seu comportamento para propagar a incerteza e calcular o ganho de Kalman.

## 8. Série de Taylor e sua relação com o EKF

&emsp;O EKF utiliza a aproximação de Taylor de primeira ordem, ou seja, uma reta tangente à função no ponto de referência.

&emsp;As jacobianas são utilizadas para aproximar localmente o comportamento dessas funções e propagar a incerteza.

## 9. Ciclo do EKF

1. Estimativa inicial: o robô começa com uma pose estimada e uma incerteza (covariância \(P\)).
2. Predição: utiliza o movimento para estimar a nova pose. A incerteza geralmente aumenta.
3. Correção: compara a previsão com a medição dos sensores e atualiza a estimativa e a incerteza.
4. Nova estimativa: o resultado é uma pose estimada com uma incerteza menor ou maior, dependendo das informações disponíveis.

### 9.1 Predição

&emsp;O robô utiliza o modelo de movimento para estimar sua nova pose, e atualiza a incerteza.

### 9.2 Correção

&emsp;Quando recebe uma observação, o filtro compara o que esperava medir com o que realmente mediu.

## 10. Landmarks e modelo de observação

&emsp;Um landmark é uma referência conhecida no ambiente, cuja posição é conhecida pelo sistema.

&emsp;O filtro compara as medidas esperadas com as observações reais para corrigir sua localização.

&emsp;O robô pode medir:
- Distância: quão longe está do landmark.
- Ângulo: em qual direção o landmark está em relação à orientação do robô.

&emsp;O EKF calcula quais seriam essas medidas considerando sua pose estimada e compara com as medidas reais do sensor.

&emsp;Essa diferença é utilizada na correção da pose.

## 11. Limitações do EKF

**1. Modelo incorreto:** se o modelo de movimento ou de medição não representa adequadamente o sistema, as estimativas podem ficar erradas.

**2. Landmark incorreto:** se o sistema associa uma observação ao landmark errado, pode realizar uma correção inadequada.

**3. Ambiguidade global:** quando existem várias posições igualmente possíveis, representar a incerteza com uma única gaussiana pode ser inadequado.

## Resumo Geral

1. O robô estima sua pose usando o movimento.
2. Como o movimento tem erros, sua incerteza aumenta.
3. O EKF utiliza jacobianas para propagar essa incerteza em modelos não lineares.
4. Quando recebe uma medição, compara o esperado com o observado.
5. Utiliza o ganho de Kalman para decidir quanto corrigir a pose.
6. Atualiza tanto a pose quanto sua incerteza.

---

# Filtro de partículas e AMCL

&emsp;A principal ideia é: em vez de manter uma única hipótese de pose e sua incerteza, o filtro de partículas mantém várias hipóteses simultaneamente.

&emsp;Isso é especialmente útil quando o robô não sabe onde está ou quando o ambiente possui regiões muito semelhantes.

## 1. Localização de Monte Carlo (MCL)

&emsp;É um método que utiliza amostras aleatórias para estimar a pose do robô em um mapa conhecido.

### 1.1 O que é uma partícula?

&emsp;Uma partícula representa uma hipótese de pose, cada partícula possui um peso.

&emsp;Uma partícula representa uma pose completa:
\[x_i=(x_i,y_i,\theta_i)\]

&emsp;O peso indica o quanto aquela hipótese é compatível com as informações disponíveis.

&emsp;O conjunto de partículas aproxima a distribuição de probabilidade da pose do robô.

### 1.2 O que significa Monte Carlo?

&emsp;É utilizar amostras aleatórias para aproximar uma distribuição.

&emsp;Em vez de representar matematicamente todas as posições possíveis do robô, o sistema utiliza um conjunto finito de partículas.

## 2. Ciclo do filtro de partículas

1. **Inicializar**
   Criar partículas, ou seja, hipóteses de onde o robô pode estar.

2. **Predizer**
   Atualizar as partículas considerando o movimento do robô e os ruídos.

3. **Ponderar**
   Avaliar a compatibilidade de cada partícula com as medições dos sensores.

4. **Reamostrar**
   Selecionar partículas de acordo com seus pesos, dando mais cópias às hipóteses favorecidas.

## 2.1 Inicialização global × local

&emsp;Existem duas formas apresentadas na aula:

- Global: partículas são distribuídas pelo espaço livre do mapa, com diferentes orientações. É útil quando a posição inicial é desconhecida.

- Local: partículas são concentradas perto de uma pose inicial aproximada, considerando a incerteza fornecida.

## 3. Modelo de movimento: predição

&emsp;Quando o robô se movimenta, cada partícula precisa ser atualizada.

&emsp;Predição probabilística.

&emsp;O filtro propaga cada partícula utilizando a odometria, mas adiciona ruídos ao movimento. Por quê?

&emsp;Porque a odometria não é perfeita. Se o robô acredita que avançou 2 metros, ele não tem certeza de que avançou exatamente essa distância.

>Quanto maior o ruído, maior a dispersão das partículas após o movimento.

## 4. Modelo de medição: comparar com o mapa

&emsp;Depois da predição, o filtro precisa descobrir quais partículas representam posições mais compatíveis com o ambiente.

&emsp;Para isso, compara as medições do sensor com o mapa conhecido.

&emsp;Dois modelos:

### 4.1 Beam Model

&emsp;Compara a distância observada por um raio do sensor com a distância esperada pela geometria do mapa.

### 4.2 Likelihood Field

&emsp;Nesse modelo, o filtro transforma os pontos finais dos raios do LiDAR para o referencial do mapa e verifica a distância desses pontos até o obstáculo conhecido mais próximo.

&emsp;Quanto menor a distância entre o ponto final do raio do LiDAR e o obstáculo mais próximo no mapa, maior a compatibilidade daquela medição com a hipótese de pose. Portanto, maior tende a ser o peso da partícula.

## 5. Ponderação e normalização dos pesos

&emsp;Ponderação atualiza o peso de cada hipótese conforme a compatibilidade com as medições.

&emsp;Os pesos são atualizados conforme a probabilidade de observar as medições dos sensores caso o robô estivesse na pose representada por cada partícula.

&emsp;Depois, os pesos são normalizados para que a soma de todos seja igual a 1:

\[
\sum_^w_i=1
\]

&emsp;Assim, eles podem ser interpretados como probabilidades relativas e utilizados na reamostragem.

## 6. Reamostragem: hipóteses mais fortes ganham cópias

&emsp;Após a ponderação, o filtro pode realizar a reamostragem.

&emsp;A ideia é gerar uma nova população de partículas, selecionando as anteriores de acordo com seus pesos.

&emsp;Reamostragem repetida pode ser prejudicial porque pode eliminar hipóteses raras e reduzir a diversidade, concentrando a população em poucas partículas.

## 7. Degeneração e número efetivo de partículas

&emsp;Poucas partículas concentram praticamente toda a importância. 

&emsp;A perda de diversidade acontece quando a reamostragem gera muitas cópias de poucas hipóteses, eliminando outras possibilidades.

## 8. O problema do robô sequestrado

&emsp;Imagine que o filtro já convergiu e acredita que o robô está no corredor oeste.

&emsp;De repente, alguém transporta o robô para o corredor leste, mas o sistema não recebe uma atualização correspondente da odometria.

&emsp;O que acontece?
1. As partículas continuam concentradas no corredor oeste.
2. A posição real do robô passa a ser o corredor leste.
3. As hipóteses deixam de representar a pose verdadeira.
4. As medições do LiDAR começam a ser incompatíveis com as partículas existentes.

&emsp;Como tentar recuperar?
- Detectar incompatibilidade entre as observações e as hipóteses.
- Injetar partículas aleatórias no espaço livre.
- Reinicializar globalmente a localização.
- Coletar novas observações que ajudem a distinguir as regiões.
- Utilizar uma referência externa adicional, quando disponível.

*Por que o filtro não consegue necessariamente recuperar a localização após o robô ser sequestrado?*

<details><summary>Resposta</summary>

Porque, se nenhuma partícula representa a nova pose real, a ponderação e a reamostragem não conseguem criar essa hipótese. É necessário introduzir novas partículas ou reinicializar a localização.

</details>

## 9. AMCL: o que significa Adaptive?

&emsp;AMCL adapta a quantidade de partículas utilizando o mecanismo chamado KLD-sampling, buscando equilibrar a qualidade da representação e o custo computacional.

&emsp;O KLD-sampling adapta o número de partículas de acordo com a complexidade da distribuição de localização:

- Quando há maior incerteza ou várias hipóteses possíveis, pode ser necessário utilizar mais partículas.

- Quando o robô está bem localizado e as partículas estão concentradas, pode ser suficiente utilizar menos partículas.

&emsp;O AMCL corrige a posição estimada do robô em relação ao mapa, enquanto a odometria ou o EKF fornece o movimento local contínuo.

---

## Comparação

| EKF | Filtro de partículas |
|---|---|
| Representa a pose por uma distribuição Gaussiana. | Representa a pose por várias partículas. |
| Mantém uma média e uma covariância. | Mantém poses e pesos. |
| Representa uma hipótese principal. | Pode representar múltiplas hipóteses. |
| Utiliza Jacobianas para linearizar modelos. | Utiliza amostragem e ponderação probabilística. |