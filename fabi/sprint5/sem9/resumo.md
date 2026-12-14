## 1. Pose e localização

Localização é o processo de estimar essa pose a partir de informações dos sensores e do movimento.

## 2. Localização relativa e absoluta

### 2.1. Localização relativa (Dead Reckoning)

Estima a pose atual a partir da pose anterior e do movimento observado.

Exemplo: o robô sabe que estava na posição \((2,3)\), avançou 2 metros e girou \(30^\circ\). Com essas informações, calcula sua nova pose.

Sensores utilizados:
- Encoders: medem o deslocamento das rodas.
- IMU: fornece informações de aceleração e velocidade angular.
- Odometria visual: estima o movimento por imagens.
- LiDAR: pode contribuir para estimar o movimento.

### 2.2. Localização absoluta

Relaciona o robô a uma referência conhecida, em vez de depender somente do movimento anterior.

Exemplos:
- GNSS: posição em um referencial geográfico.
- Landmarks conhecidos: objetos ou marcadores cuja posição é conhecida.

## 3. Erros sistemáticos × aleatórios

### 3.1. Erros sistemáticos

São erros determinísticos, repetíveis e que apresentam um viés.

Exemplos:
- Diâmetro real da roda diferente do valor configurado.
- Bitola incorreta.
- Desalinhamento das rodas.
- Offset do giroscópio.

### 4.1. Erros aleatórios

São imprevisíveis e, no modelo de ruído sem viés, possuem média zero.

Exemplos:
- Deslizamento das rodas.
- Irregularidades do piso.
- Quantização do encoder.
- Ruído elétrico.

## 5. A pose como variável aleatória: média e covariância

Até aqui, falamos da pose estimada como se fosse um valor exato. Mas o robô não tem certeza absoluta sobre sua posição.

A aula representa a pose como uma variável aleatória gaussiana:

\[\mathbf{x}\sim\mathcal{N}(\boldsymbol{\mu},P)\]