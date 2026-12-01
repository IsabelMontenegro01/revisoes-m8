# Validação de Aprendizado - Sprint 3 M8 EC Navegação autônoma

**Grupo:** G4  
**Aluno(a):** Isabel Montenegro Ruela

---

## Perguntas

### 1. Linguagem

**A)** Explique o que o encoder entrega ao decoder numa arquitetura encoder-decoder e por que isso atrapalha em frases longas.

**B)** Verdadeira ou falsa? Justifique. "Na atenção, os pesos são calculados uma vez para a frase de entrada e reaproveitados em todos os passos do decoder."

**C)** No seu projeto, o prompt do LLM é dividido em blocos com limites de tokens. (1) Descreva uma pergunta ao seu robô e o detalhe, recebido pelo LLM antes dela, de que a resposta depende. (2) Justifique pelo gargalo do encoder-decoder: resumir num texto curto tudo o que o LLM recebe perderia esse detalhe?

### 2. Navegação

**A)** Explique o que guardam os vértices, as arestas e as células quando a estação é um grafo ou um occupancy grid, e que pergunta de navegação cada um responde melhor.

**B)** Verdadeira ou falsa? Justifique. "Um grafo topológico, com lugares que o robô reconhece mas sem coordenadas, serve para planejar a sequência de lugares até o destino, mas suas arestas não dizem onde estão os obstáculos entre um lugar e outro."

**C)** No seu projeto, os destinos são uma lista sobre o mapa de ocupação. (1) Descreva uma decisão de navegação que o seu robô precisa tomar na estação. (2) Decida se um grafo de lugares ou uma grade de ocupação apoia melhor essa decisão e se o que o grupo usa basta.

---

## Respostas

### 1. Linguagem

**A)** Na arquitetura seq2seq, uma sequência é transformada em outra. O encoder recebe as informações da frase, realiza embedding, os vetores passam por uma arquitetura de rede recorrente (LSTM, GRU) e retorna os estados finais $h$ e $c$ em um único vetor que alimenta o decoder. Frases longas sendo representadas por um único vetor perdem informação de sentido, negações que alteram o contexto; muitas palavras entre as palavras principais podem fazer a arquitetura não relacionar e esquecer as palavras principais, gerando o problema denominado gargalo.

**B)** Falsa. A atenção permite que o decoder acesse cada etapa de resultados do encoder, então os pesos são reaproveitados em cada passo, e não em todos os passos de uma vez.

**C)** (1) Um exemplo de frase: "Eu não acho que preciso de ajuda para ir à SSO pois estou bem, mas quero ir ao banheiro." (2) Se os tokens cortarem o final da frase que pede para ir ao banheiro, a IA perderia essa necessidade requerida pelo passageiro, análogo ao gargalo do encoder-decoder que resume uma frase grande em um único vetor.

### 2. Navegação

**A)** 
* **Occupancy Grid:** mostram células que podem apresentar estados: livre, ocupado ou desconhecido. Responde se há obstáculo na região. Além disso, é uma representação geométrica.
* **Grafo:** dentro da estação, vértices são locais definidos como banheiro, saída, SSO. As arestas são os caminhos possíveis entre esses lugares, podendo ter pesos que indicam o tempo ou distância entre vértices. Responde caminhos possíveis de um ponto de partida a uma chegada.

**B)** Verdadeira. Um grafo topológico mostra os possíveis lugares de navegação sem detalhar se o caminho possui obstáculos ou está livre; essa última função é resolvida com uma grade de ocupação.

**C)** (1) Acompanhar o passageiro até a saída da estação. (2) O grafo de lugares mostra os caminhos possíveis — por exemplo, passando pela escada rolante ou elevador. No entanto, na execução de cada caminho existem pilastras, quiosques e lojas diferentes, que são obstáculos que o robô precisará contornar. Além disso, existe o caso do grafo de lugares mostrar um caminho geométrico possível, mas que passe por uma área restrita de funcionários. Desse modo, a decisão mais adequada é um mapa híbrido que contém o grafo de lugares, a grade de ocupação e também, para casos específicos, o mapa semântico que evidencie área restrita como uma área a não ser acessada por um passageiro.

---

## Feedback do professor

**Pontos fortes**
* Você acertou os três itens de Navegação e os itens A e C de Linguagem.
* Em Linguagem B, seu veredito (Falsa) está certo e você explicou bem que a atenção dá ao decoder acesso a cada etapa da saída do encoder.

**Pontos a melhorar**
* Em Linguagem B, sua justificativa está correta, mas não derruba a afirmação do enunciado. Você escreveu que os pesos são reaproveitados em cada passo, o que mantém a ideia de pesos calculados uma vez. O ponto central é que os pesos de atenção são recalculados a cada passo do decoder, a partir do estado do decoder, e cada palavra gerada presta atenção a partes diferentes da entrada.

**Sugestões**
* Releia, no capítulo 15 do Ekman, a seção *Attention in Sequence-to-Sequence Networks*, sobre como os pesos mudam a cada palavra gerada, e a revisão de linguagem da turma. Ao justificar um Falso, refaça o argumento até ele contradizer a frase do enunciado.

---

### Nota

**Total:** 0,55 / 0,60

**1. Linguagem** (0,25 / 0,30)
- **A)** 0,10 / 0,10
- **B)** 0,05 / 0,10
- **C)** 0,10 / 0,10

**2. Navegação** (0,30 / 0,30)
- **A)** 0,10 / 0,10
- **B)** 0,10 / 0,10
- **C)** 0,10 / 0,10