# Validação de Aprendizado - Sprint 4 M8 EC Navegação autônoma

**Grupo:** G4  
**Aluno(a):** Isabel Montenegro Ruela

---

## Perguntas

### 1. Navegação
*(cada item vale 0,1 — questão vale 0,3)*

**A)** Explique o que é uma heurística admissível no A* e o que acontece com o número de vértices explorados à medida que a heurística cresce de zero até o maior valor admissível.

**B)** Verdadeira ou falsa? Justifique. "Uma heurística que superestima um pouco o custo até o destino deixa o A* melhor: ele explora ainda menos vértices e continua devolvendo o caminho mais curto."

**C)** (1) Diga em que tarefa do robô do seu grupo faria sentido minimizar o tempo, e não a distância, e por quê. (2) Proponha uma heurística para o A* nessa tarefa, diga se ela é admissível e decida se vale trocar o critério de custo do planejador.

### 2. Linguagem
*(cada item vale 0,1 — questão vale 0,3)*

**A)** Explique como é o módulo do encoder do transformer: as duas subcamadas e o papel das conexões residuais com normalização.

**B)** Verdadeira ou falsa? Justifique. "No decoder do transformer, a máscara da self-attention serve só para economizar contas; sem ela, o modelo treinaria do mesmo jeito e geraria as mesmas traduções."

**C)** (1) Diga em que tarefa do robô do seu grupo o modelo responde ao passageiro com uma frase de várias palavras, e para quê. (2) Explique por que, ao escrever cada palavra, o modelo só olha as anteriores, e decida se isso limita o que o grupo pode pedir ao modelo nessa tarefa.

---

## Respostas

### 1. Navegação

**A)** Heurística admissível nunca superestima o custo real mínimo. A heurística é uma estimativa do quanto falta até chegar ao objetivo; se ela é zero, significa que o robô está no destino final, então ela é maior no ponto inicial de partida, quando não explorou vértices. Assim, o número de vértices explorados cresce à medida que o robô pode sair do maior valor admissível até chegar em zero.[cite: 8]

**B)** Falsa. Se a heurística superestima, o A* pode não encontrar um caminho ótimo e explorar ainda mais vértices.[cite: 8]

**C)** (1) A condução até a SSO de uma pessoa que está passando mal precisa ter o tempo como prioridade, por ser uma situação de emergência. (2) Uma heurística poderia ser a distância em linha reta (Euclidiana) dividida pela velocidade máxima do robô, o resultado seria tempo. Nesse mesmo exemplo de uma pessoa passando mal, se ela tiver mobilidade reduzida, o caminho de menor tempo pode não ser acessível para ela; então, o critério de custo do planejador pode variar com a necessidade de quem está sendo atendido.[cite: 8]

### 2. Linguagem

**A)** No encoder há a transformação dos tokens em vetores que são ajustados pelo mecanismo de atenção de acordo com sua relevância no contexto, além de cada token ser associado a uma posição por meio de funções harmônicas senoidais. No mecanismo de atenção, o produto escalar da matriz $Q$ (*Query* — o que é consultado) com a matriz $K$ (*Key* — apresenta as características relevantes do token para a consulta) indica que quanto mais próximos esses vetores, maior a correlação entre eles e, então, maior o peso na atenção. Esse valor é normalizado pela função softmax, que entrega os resultados em uma distribuição de probabilidades (soma dá 1), e o resultado é multiplicado e comparado com a matriz $V$ (*Value*), que entrega o valor do token.[cite: 9]

**B)** Falsa. O *self-attention* serve para cada token reconhecer a relevância de sentido com os outros tokens da sequência; no entanto, a máscara serve para que tokens do meio da frase aprendam seus pesos sem ver tokens de posição mais à frente — isso seria uma espécie de "vazamento de dados". Assim, a máscara da *self-attention* não se relaciona com economizar contas e o modelo não é treinado da mesma forma. Exemplo de uso é o GPT, que analisa tokens antecessores para prever a próxima palavra, sem olhar para os próximos tokens.[cite: 9]

**C)** (1) O robô pode responder o trajeto completo de estações mais baldeações que a pessoa precisa seguir. Ex.: "Vá na linha 10 sentido Palmeiras-Barra Funda, desça na Luz e lá vá para a linha 4-Amarela, nela desça na estação Pinheiros". (2) A partir dessa informação, o passageiro pode perguntar a que se refere "nela?", e o modelo precisa saber a que esse pronome "nela" se refere; o modelo pode alucinar se essa janela de contexto for muito grande e demorada a ser processada, ou pode responder certo. Então, até em frases maiores o modelo pode ficar limitado.[cite: 9]

---

## Feedback do professor

**Pontos fortes**
- Você explicou bem por que a máscara da self-attention do decoder existe: impedir que cada posição veja as palavras seguintes, o que seria um vazamento da resposta no treino, e deu o exemplo do GPT.
- Na questão de heurística, você concluiu corretamente que superestimar o custo tira do A* a garantia de caminho ótimo.

**Pontos a melhorar**
- Ao explicar o módulo do encoder, você descreveu bem a self-attention ($Q \cdot K$, softmax, soma ponderada dos $V$) e a codificação de posição, mas não citou o que a pergunta pedia: a segunda subcamada (feed-forward aplicada a cada posição) e as conexões residuais, em que a entrada de cada subcamada é somada à sua saída e depois normalizada.

**Sugestões**
- Releia no capítulo 15 do Ekman a seção *The Transformer* (Fig. 15-10), observando as duas subcamadas de cada módulo do encoder e o que envolve cada uma (residual mais normalização).

---

## Nota

**Total:** 0,55 / 0,60[cite: 8]

**1. Navegação** (0,30 / 0,30)[cite: 8]
- **A)** 0,10 / 0,10[cite: 8]
- **B)** 0,10 / 0,10[cite: 8]
- **C)** 0,10 / 0,10[cite: 8]

**2. Linguagem** (0,25 / 0,30)
- **A)** 0,05 / 0,10
- **B)** 0,10 / 0,10
- **C)** 0,10 / 0,10