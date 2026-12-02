# Desafio de Matemática 1 — Redes Neurais, Pesos e Ativações
**Módulo:** 2026.2B.EC08  
**ID:** 1630  
**Aluno(a):** Isabel Montenegro Ruela  
**Nota:** 9.5 / 10

---

## Resumo das Questões

| Questão | Sua Resposta | Gabarito | Nota | Observações |
| :--- | :--- | :--- | :--- | :--- |
| **Questão I** | `4` (1:F, 2:F, 4:V) | `4` (1:F, 2:F, 4:V) | 1.00 / 1.00 | — |
| **Questão II** | `3` (1:V, 2:V, 4:F) | `2` (1:F, 2:V, 4:F) | 0.50 / 1.00 | Classificações incorretas: `(1)` |
| **Questão III** | `5` (1:V, 2:F, 4:V) | `5` (1:V, 2:F, 4:V) | 1.00 / 1.00 | — |
| **Questão IV** | `6` (1:F, 2:V, 4:V) | `6` (1:F, 2:V, 4:V) | 1.00 / 1.00 | — |
| **Questão V** | `3` (1:V, 2:V, 4:F) | `3` (1:V, 2:V, 4:F) | 1.00 / 1.00 | — |
| **Questão VI** | `2` (1:F, 2:V, 4:F) | `2` (1:F, 2:V, 4:F) | 1.00 / 1.00 | — |
| **Questão VII** | `2` (1:F, 2:V, 4:F) | `2` (1:F, 2:V, 4:F) | 1.00 / 1.00 | — |
| **Questão VIII** | `b` | `b` | 1.00 / 1.00 | — |
| **Questão IX** | `e` | `e` | 1.00 / 1.00 | — |
| **Questão X** | `e` | `e` | 1.00 / 1.00 | — |

> *É seu direito entender eventuais erros e aprender com eles. Procure o(a) professor(a) ou o(a) monitor(a) para ver o seu desafio, entender o gabarito e esclarecer suas dúvidas.*

---

## Resolução Detalhada da Prova

### Questão I
* **(1) Falso.** A camada de saída sintetiza os processamentos intermediários em predições utilizáveis, gerando scores ou probabilidades associadas às classes de atendimento do robô.
* **(2) Falso.** A camada de entrada tem função meramente passiva: recebe os valores das variáveis sensoriais e os distribui para os pesos da primeira camada oculta, sem aplicar somatório com bias ou funções de ativação.
* **(4) Verdadeiro.** Existe uma dependência temporal e funcional estrita: os neurônios de uma camada $l$ necessitam dos valores de ativação da camada $l-1$ para calcular seus próprios potenciais de ativação.

### Questão II
* **(1) Falso.** É prática padrão incorporar o bias como um peso extra ($w_0 = b$) associado a uma entrada constante unitária fictícia ($x_0 = 1$), permitindo operações matriciais compactas.
* **(2) Verdadeiro.** Se todos os pesos forem zero, $w^\top x = 0$ para qualquer valor de $x$. O neurônio fica cego às variáveis de entrada e seu potencial linear torna-se exclusivamente $z = b$.
* **(4) Falso.** O vetor de pesos $w$ é ortogonal (perpendicular) à reta ou hiperplano de decisão $w^\top x + b = 0$, determinando a orientação angular da fronteira no espaço.

### Questão III
* **(1) Verdadeiro.** A composição sucessiva de funções afins lineares $W_2(W_1 x + b_1) + b_2$ resulta sempre em uma nova transformação afim $W' x + b'$. Sem não linearidade, a profundidade não agrega poder representacional.
* **(2) Falso.** Para $z > 0$, a derivada da ReLU é $1$, o que previne o desvanecimento do gradiente. Para $z \leq 0$, a saída é $0$, gerando esparsidade representacional benéfica ao processamento.
* **(4) Verdadeiro.** A função Sigmoide mapeia a reta real $(-\infty, +\infty)$ no intervalo contínuo $(0, 1)$, sendo amplamente utilizada para modelar probabilidades de pertinência a uma classe.

### Questão IV
* **(1) Falso.** O produto da primeira entrada com seu respectivo peso sináptico é: $2 \times 3 = 6$.
* **(2) Verdadeiro.** Como o potencial apurado é positivo ($z = 1 \geq 0$), a função degrau mapeia o neurônio diretamente para o estado ativo $1$.
* **(4) Verdadeiro.** Multiplicando o segundo estímulo pelo peso correspondente obtém-se: $-1 \times 2 = -2$.

### Questão V
* **(1) Verdadeiro.** No ponto nulo $z = 0$, a função retorna precisamente $\max(0, 0) = 0$.
* **(2) Verdadeiro.** Por homogeneidade positiva em $z > 0$: $\text{ReLU}(2 \times 4) = \text{ReLU}(8) = 8$.
* **(4) Falso.** Sendo $z_1 = 4 > 0$, a função ReLU opera em seu regime linear: $\max(0, 4) = 4$.

### Questão VI
* **(1) Falso.** Calculando a segunda linha: $(-1 \times 2) + (3 \times 1) + (-4) = -3$.
* **(2) Verdadeiro.** Calculando a primeira linha: $(2 \times 2) + (1 \times 1) + (-2) = 3$.
* **(4) Falso.** Aplicando $\text{ReLU}(3)$ obtém-se $3$, pois o valor é não-negativo.

### Questão VII
* **(1) Falso.** Substituindo os valores na camada de saída: $(2 \times 2) + (-1) = 3$.
* **(2) Verdadeiro.** Com $w_{\text{out}} = 0$, $z_{\text{out}} = (0 \times 2) + (-1) = -1$.
* **(4) Falso.** Calculando a entrada linear oculta: $(3 \times 1) + (-1 \times 2) + (1) = 2$.

### Questão VIII
Para calcular a probabilidade de saída:

1. Determina-se o potencial linear de ativação $z$:
$$z = w^\top x + b = (w_1 \cdot x_1) + (w_2 \cdot x_2) + b$$
$$z = (3.00 \times 2.00) + (-2.00 \times 3.00) + (0.00) = 6.00 + (-6.00) + (0.00) = 0$$

2. Aplica-se a função de ativação Sigmoide para $z = 0$:
$$\sigma(0) = \frac{1}{1 + e^{-0}} = \frac{1}{1 + 1} = \frac{1}{2} = 0,50$$

Portanto, a saída probabilística da rede é de exatamente $0,50$ ($50\%$).

### Questão IX
A propagação da camada densa computa a combinação linear entre entradas, pesos e bias:

1. Produto escalar e acréscimo do bias:
$$z = WX + b = (w_1 x_1 + w_2 x_2 + w_3 x_3) + b$$
$$z = (1 \times 2) + (2 \times 1) + (1 \times 3) + (-2)$$
$$z = 2 + 2 + 3 + (-2) = 7 + (-2) = 5$$

2. Aplicação da função ReLU:
$$a = \max(0, z) = \max(0, 5) = 5$$

O valor numérico propagado pelo neurônio é $5$.

### Questão X
Para obter o comando emitido pelo robô:

1. Calcula-se o potencial linear de saída:
$$z_{\text{out}} = (w_{o1} \cdot a_1) + (w_{o2} \cdot a_2) + b_{\text{out}}$$
$$z_{\text{out}} = (2 \times 3) + (-4 \times 1) + (1) = 6 + (-4) + (1) = 3$$

2. Aplica-se a regra de decisão pelo limiar:

Como $z_{\text{out}} = 3 \geq 0$, o neurônio produz a saída binária $y = 1$, acionando o Modo 1 (Navegação Guiada).