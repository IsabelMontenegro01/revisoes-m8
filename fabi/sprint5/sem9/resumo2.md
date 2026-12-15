# 1. EKF: estimando a posição e corrigindo os erros

&emsp;Imagine um robô que precisa percorrer os corredores de um prédio. Ele começa sabendo que está na entrada, mas, conforme se movimenta, não consegue saber exatamente onde está. Isso acontece porque os sensores não são perfeitos: as rodas podem deslizar, os encoders podem apresentar erros e a IMU pode ter ruídos.

&emsp;O robô utiliza a odometria para estimar seu movimento. Por exemplo, se acredita que avançou dois metros, atualiza sua posição considerando esse deslocamento. Mas existe uma questão importante: ele não sabe se realmente avançou exatamente dois metros. Talvez tenha avançado 1,95 m ou 2,05 m. Portanto, além de estimar sua posição, precisa estimar o quanto essa posição é confiável.

&emsp;É justamente essa a ideia central do EKF: **manter uma estimativa da pose do robô e uma medida da incerteza associada a ela.**

&emsp;Para isso, o EKF representa a localização por uma distribuição Gaussiana. A média representa a pose estimada, isto é, onde o robô acredita estar, enquanto a covariância representa a incerteza dessa estimativa. Podemos imaginar a média como o centro de uma elipse desenhada no mapa e a covariância como o tamanho e a orientação dessa elipse. Uma elipse pequena significa que o robô tem mais confiança na estimativa; uma elipse grande significa que existe mais incerteza.

&emsp;Agora, como o EKF atualiza essa informação? Ele funciona em um ciclo com duas etapas principais: predição e correção.

&emsp;Na **predição**, o robô utiliza o modelo de movimento e a odometria para calcular sua nova pose. Ao mesmo tempo, propaga a incerteza anterior e considera os ruídos do movimento. Assim, conforme o robô se movimenta sem receber referências externas, sua incerteza tende a aumentar. Por exemplo, se antes acreditava estar em uma posição com pouca margem de erro, depois de percorrer vários metros utilizando apenas a odometria pode estar menos confiante sobre onde realmente está.

&emsp;Mas o robô também pode observar referências conhecidas no ambiente, chamadas *landmarks*. Imagine que exista um marcador cuja posição no mapa é conhecida. Utilizando sua pose estimada, o robô consegue calcular qual deveria ser a distância e o ângulo desse marcador em relação a ele. Depois, compara essas medidas esperadas com aquilo que o sensor realmente observou.

&emsp;Essa diferença entre o que esperava observar e o que realmente observou permite corrigir a estimativa. É a etapa de **correção**.

&emsp;O EKF não simplesmente substitui a posição estimada pela posição indicada pelo sensor. Ele combina as duas informações considerando a incerteza de cada uma. Se a odometria está muito incerta e a medição do sensor é confiável, a correção dá mais importância à medição. Se a medição tem muito ruído, confia mais na estimativa anterior.

&emsp;É aqui que entra o ganho de Kalman: ele determina quanto a estimativa deve ser corrigida com base na confiança que o filtro tem em cada informação. Depois da correção, o EKF atualiza tanto a pose quanto sua covariância.

&emsp;Existe, porém, uma dificuldade: o movimento de um robô é não linear. Por exemplo, para calcular seu deslocamento, precisamos utilizar seno e cosseno da orientação. O Filtro de Kalman tradicional (KF) trabalha com modelos lineares, então não consegue lidar diretamente com esse comportamento. O EKF (Filtro de Kalman Estendido) resolve isso utilizando as **jacobianas**, que representam como pequenas variações nas entradas afetam as saídas de um modelo. Elas permitem aproximar localmente o comportamento das funções não lineares, utilizando uma aproximação de primeira ordem da série de Taylor.

&emsp;Assim, o EKF consegue trabalhar com modelos não lineares, mantendo uma representação Gaussiana da incerteza.

&emsp;Uma limitação importante é justamente essa representação: ele trabalha com uma única distribuição Gaussiana. Imagine que o robô esteja em um prédio com dois corredores visualmente idênticos e não saiba em qual deles está. Existem duas hipóteses possíveis, mas uma única Gaussiana pode não representar adequadamente essas duas possibilidades separadas.

&emsp;**Em resumo, o EKF acompanha uma estimativa principal de onde o robô está, calcula o quanto essa estimativa é incerta e a corrige sempre que recebe medições confiáveis.**

---

# 2. Filtro de partículas e AMCL: mantendo várias possibilidades de localização

&emsp;Agora imagine o mesmo robô, mas em uma situação diferente: ele foi colocado em um prédio e não sabe em qual corredor está. Existem vários corredores parecidos, então ele não consegue determinar sua localização imediatamente.

&emsp;Em vez de começar com uma única estimativa de pose, o filtro de partículas começa com várias possibilidades. Cada uma dessas possibilidades é representada por uma **partícula**, que corresponde a uma pose completa do robô: posição \(x\), posição \(y\) e orientação \(\theta\).

&emsp;Imagine que o robô tenha mil partículas espalhadas pelo mapa. Algumas estão no corredor oeste, outras no corredor leste e outras em diferentes regiões. Cada partícula representa uma hipótese de onde o robô poderia estar.

&emsp;Mas como o filtro descobre quais hipóteses são mais prováveis?

&emsp;É aí que entra o ciclo do filtro de partículas: inicialização, predição, ponderação e reamostragem.

&emsp;Na **inicialização**, o filtro cria as partículas. Se não souber onde o robô está, pode distribuí-las pelo espaço livre do mapa, o que chamamos de inicialização global. Se já tiver uma estimativa aproximada da posição inicial, pode concentrá-las ao redor dessa posição, fazendo uma inicialização local.

&emsp;Na **predição**, o robô se movimenta e o filtro atualiza todas as partículas de acordo com esse movimento. Para isso, utiliza a odometria, mas adiciona ruídos às atualizações. Isso é importante porque a odometria não representa o movimento exato: se o robô acredita que avançou dois metros, o deslocamento real pode ter sido um pouco diferente. Por isso, as partículas não se deslocam todas exatamente da mesma maneira. Elas se espalham, representando as diferentes possibilidades decorrentes da incerteza do movimento.

&emsp;Depois vem a **ponderação**. O robô possui um mapa conhecido e utiliza sensores, como o LiDAR, para observar o ambiente. O filtro verifica se as observações seriam compatíveis com a posição representada por cada partícula.

&emsp;Por exemplo, imagine uma partícula que afirma que o robô está em determinado corredor. A partir dessa hipótese, o filtro consegue prever onde deveriam estar as paredes e os obstáculos observados pelo LiDAR. Se as observações reais forem parecidas com o que o mapa prevê naquela posição, essa partícula recebe um peso alto. Se forem muito diferentes, recebe um peso baixo.

&emsp;O peso, portanto, representa o quanto aquela hipótese é compatível com as medições dos sensores.

&emsp;Existem diferentes maneiras de fazer essa comparação. No *Beam Model*, o filtro compara a distância observada pelo sensor com a distância esperada pela geometria do mapa. No *Likelihood Field*, observa os pontos finais dos raios do LiDAR e calcula a distância de cada ponto até o obstáculo conhecido mais próximo no mapa. Quanto menores essas distâncias, maior tende a ser a compatibilidade da hipótese.

&emsp;Depois da ponderação, acontece a **reamostragem**. O filtro cria uma nova população de partículas selecionando as anteriores de acordo com seus pesos. As partículas com pesos altos têm maior chance de serem selecionadas e, consequentemente, podem aparecer várias vezes na nova população. Já as partículas com pesos baixos têm menor chance de permanecer.

&emsp;Imagine que, entre mil partículas, 700 estejam no corredor oeste e 300 no corredor leste. Depois de observar o ambiente, o filtro percebe que as partículas do corredor leste são muito mais compatíveis com as medições. Na reamostragem, as partículas do corredor leste passam a ocupar uma parcela maior da população, enquanto muitas partículas do corredor oeste desaparecem.

&emsp;Esse processo acontece repetidamente. Conforme o robô se movimenta e recebe novas observações, as partículas vão se concentrando nas regiões mais compatíveis com o ambiente. Dessa maneira, o filtro consegue estimar a localização mesmo quando existem várias hipóteses possíveis inicialmente.

&emsp;Mas existe um problema: se a reamostragem for repetida muitas vezes, o filtro pode perder diversidade. Imagine que quase todas as partículas tenham sido copiadas de apenas duas ou três hipóteses. Mesmo que existissem outras possibilidades importantes, elas podem desaparecer. Isso é relacionado à degeneração e à perda de diversidade das partículas.

&emsp;Para acompanhar a concentração dos pesos, podemos utilizar o número efetivo de partículas. Ele indica quantas partículas estão efetivamente contribuindo para a estimativa. Quando poucas partículas concentram praticamente todo o peso, esse número diminui.

&emsp;Outro problema importante é o chamado **robô sequestrado**. Imagine que o filtro já tenha convergido e todas as partículas estejam concentradas no corredor oeste. De repente, alguém transporta o robô para o corredor leste, sem que o sistema receba uma atualização correspondente da odometria. Agora, todas as partículas representam posições incorretas. Mesmo que o LiDAR perceba que as observações não correspondem ao corredor oeste, a ponderação e a reamostragem não conseguem criar uma hipótese no corredor leste se nenhuma partícula estiver lá. Para recuperar a localização, é necessário introduzir novas partículas aleatórias ou reinicializar o filtro.

&emsp;É nesse contexto que entra o **AMCL**, que significa *Adaptive Monte Carlo Localization*. Ele é uma implementação de localização baseada em filtro de partículas que utiliza o mecanismo KLD-sampling para adaptar a quantidade de partículas necessárias. Quando a distribuição de localização é mais complexa, pode precisar de mais partículas para representá-la. Quando o robô está bem localizado e as partículas estão concentradas, pode trabalhar com menos partículas, economizando processamento.

&emsp;No funcionamento do robô, a odometria fornece informações sobre o movimento para atualizar as partículas, enquanto o LiDAR fornece observações que são comparadas com o mapa para avaliar quais hipóteses são mais prováveis.

&emsp;**Em resumo, o filtro de partículas mantém várias hipóteses de onde o robô pode estar, testa essas hipóteses contra o movimento e as observações do ambiente e aumenta a representação das que são mais compatíveis com a realidade. O AMCL adapta a quantidade de partículas para tornar esse processo mais eficiente.**


>Não confunda os algoritmos de localização com a odometria. A odometria fornece uma estimativa de quanto o robô se movimentou. O EKF e o filtro de partículas utilizam essa informação, junto com outras medições, para estimar onde o robô está.