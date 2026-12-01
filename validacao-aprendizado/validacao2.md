# Validação de Aprendizado — Sprint 2
**M8 EC · Navegação autônoma**
- **Grupo:** G4
- **Aluno(a):** Isabel Montenegro Ruela

---

## Perguntas

### 1. Grafos
*(cada item vale 0,1 — questão vale 0,3)*

Encontrar a rota de um passageiro na rede da CPTM é percorrer um grafo. Responda aos itens a seguir.

**A)** Explique o que é uma **árvore geradora mínima** e como o algoritmo de **Prim** a constrói.

**B)** Analise a afirmação a seguir, dizendo se ela é verdadeira ou falsa como um todo e justificando conceitualmente a sua resposta: *"Na **árvore geradora mínima** de uma rede de trens, o caminho entre duas estações é sempre o **caminho mais curto** entre elas, porque a árvore só usa as arestas de menor peso."*

**C)** No projeto do seu grupo, não há árvore geradora mínima: o grafo é consultado a cada pedido para achar o caminho de menor tempo (ou de menos baldeações) entre a origem e o destino, e cada consulta é resolvida de forma independente. **Avalie** se uma **árvore geradora mínima** da rede serviria para responder às consultas de rota do seu projeto e que problema ela resolveria no lugar do caminho mínimo.

### 2. Linguagem
*(cada item vale 0,1 — questão vale 0,3)*

Para entender as dúvidas dos passageiros, o assistente precisa transformar texto em números. Responda aos itens a seguir.

**A)** Explique a **hipótese distribucional** e como o **word2vec (skip-gram)** aprende um vetor para cada palavra a partir dela.

**B)** Analise a afirmação a seguir, dizendo se ela é verdadeira ou falsa como um todo e justificando conceitualmente a sua resposta: *"No **word2vec**, o vetor de rei − homem + mulher é exatamente o vetor de rainha, o que mostra que os embeddings guardam as relações entre palavras de forma exata."*

**C)** No projeto do seu grupo, não há word2vec nem embedding em uso: o FAQ reconhece sinônimos por listas de palavras-chave escritas à mão e por semelhança de prefixo, enquanto a coleção vetorial do Qdrant já está criada com vetor denso e esparso, mas vazia e sem modelo de embeddings. **Avalie** como **embeddings** treinados com word2vec mudariam o tratamento de **sinônimos** no FAQ do seu grupo, e o que se ganharia e o que se perderia.

---

## Respostas

### 1. Grafos

**A)** Prim é um algoritmo que procura o caminho de menor custo passando por todos os vértices. Usado para construir a estrutura de árvore geradora mínima que também precisa atender a 3 critérios: percorrer todos os vértices, caminho de menor custo e não formar ciclos.

**B)** Falsa. Caminho mais curto em distância é diferente de caminho menos custoso em relação ao tempo. Além disso, a árvore geradora mínima é mais utilizada para percorrer todos os vértices e não para gerar caminho mais curto entre duas estações; a árvore pode visitar mais vértices do que o necessário.

**C)** Conectado ao item B, a árvore não resolve o problema de achar o menor tempo entre 2 estações, dado que esse problema não precisa que todos os vértices sejam visitados. Além disso, a árvore resolveria outro tipo de problema: visitar todas as estações pelo menor tempo, o que não é pedido no escopo do nosso projeto.

### 2. Linguagem

**A)** Embedding é transformar palavras em vetor, em que um vetor, no word2vec, possui diferentes valores numéricos para cada palavra de acordo com o contexto; não são valores fixos, isto é, hipótese distribucional. Além disso, o word2vec aprende a palavra e monta seu vetor de acordo com a semelhança de uso de outras palavras que são usadas em contextos parecidos.

**B)** Falsa. O word2vec não faz esse tipo de relação matemática exata entre os vetores, ele precisa de contexto; por exemplo, poderia analisar as duas frases: "a mulher líder do palácio" e "a rainha lidera o palácio", e concluir que "mulher líder" é usado no mesmo contexto que rainha, portanto possuem vetores parecidos, ou seja, são palavras semelhantes.

**C)** Considerando um bom treinamento, o sistema conseguiria reconhecer mais sinônimos, porque prever as possibilidades de variações linguísticas de um pedido como "ir ao banheiro / toilette / sanitário", "estou apertado", "quero fazer xixi" por meio de listas tem grandes chances de uma dessas possibilidades não constar na lista. Mesmo que todas as opções estiverem listadas, isso necessitaria maior processamento computacional de armazenamento. Então, o word2vec pode ampliar a eficiência de reconhecimento nos pedidos pelos sinônimos, e pode também reduzir processamento computacional. No entanto, se o sistema não tiver um bom reconhecimento dos sinônimos, ele pode não reconhecer a pergunta ou, pior, alucinar e responder errado prejudicando a experiência do projeto, atrapalhando o usuário.

---

## Feedback do professor

**Pontos fortes**
* Você distinguiu árvore geradora mínima de caminho mínimo e avaliou a aplicação ao projeto.
* Você analisou as limitações das analogias com word2vec e a aplicação dos embeddings ao FAQ.

**Pontos a melhorar**
* Linguagem, item A: você definiu a hipótese distribucional como 'valores não fixos, que mudam com o contexto'. O correto é que palavras em contextos parecidos têm significados parecidos. Você também não explicou como o skip-gram aprende o vetor: o modelo prevê as palavras da janela ao redor da palavra central e usa amostragem negativa. Sua resposta ficou em 'monta o vetor conforme a semelhança de uso'.

**Sugestões**
* Releia Ekman, cap. 13, *Continuous Skip-Gram Model* e *Optimized Continuous Skip-Gram Model to Further Reduce Computational Complexity* (p. 348–352), e escreva com suas palavras como o modelo prevê as palavras de contexto a partir da palavra central.

---

### Nota

**Total:** 0,50 / 0,60

**1. Grafos** (0,30 / 0,30)
- **A)** 0,10 / 0,10
- **B)** 0,10 / 0,10
- **C)** 0,10 / 0,10

**2. Linguagem** (0,20 / 0,30)
- **A)** 0,00 / 0,10
- **B)** 0,10 / 0,10
- **C)** 0,10 / 0,10