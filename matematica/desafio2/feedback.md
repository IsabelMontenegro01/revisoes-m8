# Desafio de Matemática 2 — Backpropagation e Gradiente Descendente
**Módulo:** 2026.2B.EC08  
**ID:** 1637  
**Aluno(a):** Isabel Montenegro Ruela  
**Nota:** 9.5 / 10

---

## Resumo das Questões

| Questão | Sua Resposta | Gabarito | Nota | Observações |
| :--- | :--- | :--- | :--- | :--- |
| **Questão I** | `7` (1:V, 2:V, 4:V) | `7` (1:V, 2:V, 4:V) | 1.00 / 1.00 | — |
| **Questão II** | `7` (1:V, 2:V, 4:V) | `7` (1:V, 2:V, 4:V) | 1.00 / 1.00 | — |
| **Questão III** | `3` (1:V, 2:V, 4:F) | `3` (1:V, 2:V, 4:F) | 1.00 / 1.00 | — |
| **Questão IV** | `7` (1:V, 2:V, 4:V) | `7` (1:V, 2:V, 4:V) | 1.00 / 1.00 | — |
| **Questão V** | `7` (1:V, 2:V, 4:V) | `7` (1:V, 2:V, 4:V) | 1.00 / 1.00 | — |
| **Questão VI** | `7` (1:V, 2:V, 4:V) | `7` (1:V, 2:V, 4:V) | 1.00 / 1.00 | — |
| **Questão VII** | `6` (1:F, 2:V, 4:V) | `7` (1:V, 2:V, 4:V) | 0.50 / 1.00 | Classificações incorretas: `(1)` |
| **Questão VIII** | `d` | `d` | 1.00 / 1.00 | — |
| **Questão IX** | `c` | `c` | 1.00 / 1.00 | — |
| **Questão X** | `a` | `a` | 1.00 / 1.00 | — |

> *É seu direito entender eventuais erros e aprender com eles. Procure o(a) professor(a) ou o(a) monitor(a) para ver o seu desafio, entender o gabarito e esclarecer suas dúvidas.*

---

## Resolução Detalhada da Prova

### Questão I
* **(1) Verdadeiro.** Se todas as diferenças entre previsões e alvos são nulas, o gradiente do custo quadrático em relação às saídas é zero e, pela regra da cadeia, também são nulos os gradientes dos parâmetros nessa amostra.
* **(2) Verdadeiro.** O gradiente aponta a maior taxa local de aumento do custo; o seu oposto fornece a direção de descida local.
* **(4) Verdadeiro.** A regra da cadeia utiliza derivadas locais nos pontos avaliados; ativações como ReLU podem empregar uma convenção de subgradiente em pontos não diferenciáveis. Não é necessário que toda derivada seja contínua globalmente.

### Questão II
* **(1) Verdadeiro.** Mantendo $x$ e $b$ constantes, $\partial z / \partial w = x$, que é o valor recebido do neurônio anterior.
* **(2) Verdadeiro.** O delta local pode ser reutilizado para calcular $\partial C / \partial w = \delta x$ e $\partial C / \partial b = \delta$.
* **(4) Verdadeiro.** Um fator local nulo na regra da cadeia anula o gradiente transmitido por aquele caminho.

### Questão III
* **(1) Verdadeiro.** Passos muito grandes podem ultrapassar o mínimo, oscilar ou divergir; não há garantia de convergência mais rápida.
* **(2) Verdadeiro.** Como o passo é proporcional ao gradiente, sua magnitude tende a zero perto de pontos estacionários; isso não assegura mínimo global.
* **(4) Falso.** A subtração do gradiente faz o passo ocorrer na direção local de redução do custo.

### Questão IV
* **(1) Verdadeiro.** No ajuste perfeito, $a - y = 0$, portanto $C = 0$ e $\partial C / \partial a = 0$.
* **(2) Verdadeiro.** O resíduo é $8 - 12 = -4$.
* **(4) Verdadeiro.** Como $a - y = -4$, tem-se $C = (-4)^2 / 2 = 8$.

### Questão V
* **(1) Verdadeiro.** Como $\partial z / \partial b = 1$, resulta $\partial C / \partial b = -2$.
* **(2) Verdadeiro.** Com entrada $x = 0$, a regra $\partial C / \partial w = \delta x$ fornece zero, qualquer que seja o delta finito.
* **(4) Verdadeiro.** Como a ativação é linear, $\partial a / \partial z = 1$ e $\delta = -2$.

### Questão VI
* **(1) Verdadeiro.** O passo é $\Delta b = -0.1(-4.0) = 0.4$.
* **(2) Verdadeiro.** O peso atualizado é $w_{\text{novo}} = 8.0 + (-1.0) = 7.0$.
* **(4) Verdadeiro.** O bias atualizado é $b_{\text{novo}} = 3.0 + 0.4 = 3.4$.

### Questão VII
* **(1) Verdadeiro.** Como $\partial z_h / \partial b_h = 1$, tem-se $\partial C / \partial b_h = \delta_h = -12$.
* **(2) Verdadeiro.** Para $z_h > 0$, a ReLU é igual a $z_h$ e sua derivada é $1$.
* **(4) Verdadeiro.** O delta oculto é $\delta_h = (\partial C / \partial a_h) \cdot 1 = -12$.

### Questão VIII
A regra da cadeia fornece $\frac{\partial C}{\partial w} = \left(\frac{\partial C}{\partial a}\right)\left(\frac{\partial a}{\partial z}\right)\left(\frac{\partial z}{\partial w}\right)$.

1. Para o custo quadrático, $\frac{\partial C}{\partial a} = a - y = 4 - 6 = -2$.
2. A ativação linear fornece $\frac{\partial a}{\partial z} = 1$ e o potencial fornece $\frac{\partial z}{\partial w} = x = 4$.
3. Logo, $\frac{\partial C}{\partial w} = -2 \cdot 1 \cdot 4 = -8$.

Os distratores representam inversão do sinal, omissão da entrada, fator $2$ indevido e uso do erro quadrático sem derivação.

### Questão IX
A regra de atualização é $w_{\text{novo}} = w - \eta\left(\frac{\partial C}{\partial w}\right)$.

1. O módulo do passo é $\eta\left(\frac{\partial C}{\partial w}\right) = 0.20(10.00) = 2.00$.
2. Subtraindo o passo do peso atual, $w_{\text{novo}} = 9.00 - 2.00 = 7.00$.

Os distratores representam soma indevida do passo, inversão do sinal final, erro na casa decimal e confusão entre passo e peso atualizado.

### Questão X
Para um único caminho retrógrado, $\delta_h = \delta_{\text{out}} \, w_{\text{out}} \, f'(z_h)$.

1. Substituindo os valores, $\delta_h = 8.0(-3.0)(1)$.
2. A multiplicação fornece $\delta_h = -24.0$.

Os distratores representam perda de sinal, divisão no lugar de multiplicação, soma simples e anulação indevida da derivada.