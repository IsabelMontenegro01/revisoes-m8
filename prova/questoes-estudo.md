# Simulado — Prova Regular do Módulo 8

&emsp;Questões de estudo criadas a partir dos resumos listados em [revisao.md](revisao.md), seguindo o estilo da prova regular de 2025 (12/12/2025).

## Como usar

- Cada questão tem a resposta escondida em **"Ver resposta"**. Tente resolver antes de abrir.
- As questões estão agrupadas por área, na mesma ordem do índice de revisão.
- No fim há um **gabarito rápido** e um **mapa de divergências** entre a prova de 2025 e o conteúdo deste ano.

## O estilo da prova de 2025

&emsp;A prova do ano passado tinha **20 questões objetivas (A–E)** e **2 discursivas**. Os formatos que mais apareceram:

| Formato | Exemplo em 2025 |
|---|---|
| Caso + conceito | "Considerando a atitude de Ricardo e os cinco tipos de poder..." (Q1) |
| Depoimento + teoria | Fala de um participante após team building, para identificar a disfunção de Lencioni (Q2) |
| Texto de apoio + "é correto afirmar" | Jornada do cliente, omnichannel (Q3) |
| Avalie as afirmações I, II, III | Design System, phygital, curva de adoção (Q4, Q5, Q6, Q9, Q15) |
| Asserção-razão ("I PORQUE II") | Gradiente descendente (Q10) |
| Cálculo "sem calculadora" | Feedforward com ReLU e sigmoide (Q11), curva de adoção (Q8) |
| Dimensões de matrizes | Z = WX + b (Q12) |
| Execução de algoritmo | Dijkstra após 2 iterações (Q16), busca gulosa (Q20) |
| Comparação de estruturas | BFS × DFS, matriz × lista de adjacências (Q17, Q18, Q19) |
| Discursiva com cálculo | RNN passo a passo (D1), matriz de adjacências + DFS (D2) |

&emsp;Distribuição em 2025: **Liderança 2, Negócios 5, Design 2, Matemática 4, Computação 7**. Computação e Matemática juntas valeram mais da metade das objetivas e as duas discursivas.

---

# 1. Liderança

### Questão L1

&emsp;Marina é analista júnior em uma startup de robótica e não ocupa nenhum cargo de gestão. Mesmo assim, quando a equipe precisa decidir qual algoritmo de localização usar, todos esperam a opinião dela: Marina publicou dois artigos sobre AMCL e resolveu, sozinha, a falha de localização que travou o último piloto. Além disso, é muito querida pelos colegas, que costumam dizer que "querem trabalhar do jeito que ela trabalha". Na última reunião, o diretor (que tem a palavra final sobre o orçamento) propôs uma solução diferente, mas a equipe acabou seguindo a sugestão de Marina.

&emsp;Considerando os cinco tipos de poder apresentados por Tajra e Santos, a influência de Marina fundamenta-se, principalmente, nos poderes:

a) Legítimo e Especialista.
b) Especialista e Carismático.
c) Premiador e Carismático.
d) Legítimo e Coercitivo.
e) Coercitivo e Especialista.

<details><summary>Ver resposta</summary>

**Resposta: B.** O conhecimento técnico reconhecido (artigos, solução da falha) é **poder especialista**; a admiração e a identificação dos colegas ("querem trabalhar do jeito que ela trabalha") é **poder carismático** (de referência). Marina não tem cargo (descarta o legítimo), não concede recompensas (descarta o premiador) e não pune ninguém (descarta o coercitivo). O caso também mostra a diferença entre poder **formal** (o diretor) e **informal** (Marina).

</details>

### Questão L2

&emsp;Durante uma facilitação, um integrante de uma equipe de desenvolvimento afirmou:

> "Nas reuniões de planejamento, todo mundo concorda com tudo. Ninguém levanta a mão para discordar da arquitetura proposta, e a reunião acaba rápido e num clima ótimo. Mas, depois, nos corredores e no chat privado, metade do time diz que a solução não vai funcionar."

&emsp;Considerando as cinco disfunções de um time de Patrick Lencioni, o depoimento evidencia principalmente:

a) A falta de atenção aos resultados, pois os membros priorizam o próprio ego ao não defender suas ideias em público.
b) A evitação de responsabilidade, pois os membros não cobram uns aos outros pelos padrões de desempenho combinados.
c) O medo de conflitos, pois o clima agradável nas reuniões é uma harmonia artificial que esconde discordâncias reais, que só aparecem fora do espaço de decisão.
d) A falta de comprometimento, pois a equipe chegou a um consenso claro e todos apoiam publicamente as decisões tomadas.
e) A falta de confiança, pois a invulnerabilidade faz com que os membros admitam abertamente os seus erros nas reuniões.

<details><summary>Ver resposta</summary>

**Resposta: C.** O sintoma clássico do **medo de conflitos** é a **harmonia artificial**: concordância aparente na reunião e crítica "nos corredores". A (D) se contradiz (falta de comprometimento tem como sintoma a **ambiguidade**, não um consenso claro). A (E) também se contradiz: invulnerabilidade é justamente **não** admitir erros. Lembre que, pela pirâmide, o medo de conflitos costuma ter raiz na falta de confiança, mas o sintoma descrito é o do nível 2.

</details>

### Questão L3

&emsp;Sobre a pirâmide de Lencioni, avalie as asserções a seguir e a relação proposta entre elas:

I. Uma equipe que tenta resolver a falta de atenção aos resultados criando metas coletivas mais agressivas, sem tratar a falta de confiança entre os membros, tende a não obter o efeito desejado

PORQUE

II. as disfunções estão organizadas em uma pirâmide em que cada nível depende do anterior, e a falta de confiança é a base que alimenta as demais disfunções.

A respeito dessas asserções, assinale a opção correta.

a) As asserções I e II são proposições verdadeiras, e a II é uma justificativa correta da I.
b) As asserções I e II são proposições verdadeiras, mas a II não é uma justificativa correta da I.
c) A asserção I é uma proposição verdadeira, e a II é uma proposição falsa.
d) A asserção I é uma proposição falsa, e a II é uma proposição verdadeira.
e) As asserções I e II são proposições falsas.

<details><summary>Ver resposta</summary>

**Resposta: A.** "Sem resolver a base, não adianta atacar o topo." A cadeia é: sem confiança → sem vulnerabilidade → sem conflito produtivo → sem comprometimento → sem cobrança → foco em status e ego. A II explica exatamente por que a I acontece.

</details>

### Questão L4

&emsp;Leia o texto a seguir:

> Em janeiro de 1986, engenheiros já haviam observado erosão nos anéis de vedação dos foguetes em voos anteriores. Como os voos tinham terminado sem acidentes, a erosão passou a ser tratada como "risco aceitável". Na véspera do lançamento da Challenger, a recomendação técnica de adiar foi revertida após pressão hierárquica.

&emsp;Com base no texto e nas discussões sobre relações de poder, avalie as afirmações:

I. O caso ilustra a normalização do desvio (Diane Vaughan): um comportamento fora das regras de segurança, repetido sem consequências imediatas, deixou de ser percebido como desvio por quem estava dentro da organização.
II. A normalização do desvio é, essencialmente, um erro individual de um engenheiro negligente, e por isso pode ser resolvida com a substituição das pessoas envolvidas.
III. Uma hierarquia baseada em expertise e com baixa distância de poder, como propõe Lindy Greer, tornaria mais provável que a recomendação técnica fosse ouvida.

É correto o que se afirma em:

a) I, apenas.
b) II, apenas.
c) I e III, apenas.
d) II e III, apenas.
e) I, II e III.

<details><summary>Ver resposta</summary>

**Resposta: C.** I está correta (definição de Vaughan). II está errada: o material destaca que a normalização do desvio **não é um erro individual**; envolve **aceitação organizacional**. III está correta: as sugestões de Greer (expertise, áreas de domínio, triângulo em vez de escada, menor distância de poder) existem justamente para que quem entende do assunto seja ouvido. Tríade: **respeito + confiança → segurança**.

</details>

### Questão L5

&emsp;Em um time de robótica, Paulo percebe que um colega está sobrecarregado e oferece parte das suas horas de laboratório para ajudá-lo; Júlia organiza o quadro de tarefas para que ninguém trabalhe em duplicidade; e Renato, após uma discussão acalorada entre dois colegas, conversa com cada um para entender a origem do desacordo antes de propor uma solução.

&emsp;Segundo os cinco Cs de McShane e Von Glinow, as atitudes de Paulo, Júlia e Renato correspondem, respectivamente, a:

a) Conforto, Comunicação e Cooperação.
b) Cooperação, Coordenação e Resolução de conflitos.
c) Coordenação, Cooperação e Conforto.
d) Cooperação, Comunicação e Coordenação.
e) Conforto, Coordenação e Comunicação.

<details><summary>Ver resposta</summary>

**Resposta: B.** Compartilhar recursos e acomodar o outro = **cooperação**; alinhar o trabalho e manter a equipe no caminho = **coordenação**; diagnosticar as fontes do conflito e escolher o estilo de resolução = **resolução de conflitos**.

</details>

---

# 2. Negócios

### Questão N1

&emsp;Leia o texto, adaptado de Verhoef, Kannan e Inman (2015):

> Durante anos, varejistas trataram a loja, o site e o catálogo como negócios paralelos, cada um com sua meta, seu orçamento e seu gestor. Com a chegada do mobile e das redes sociais, essa separação ficou insustentável: o cliente pesquisa em um canal, compra em outro e reclama em um terceiro.

&emsp;A partir do texto e dos autoestudos, é correto afirmar que:

a) A diferença entre multicanal e omnichannel está no número de canais: uma empresa passa a ser omnichannel quando ultrapassa cinco canais de venda.
b) No modelo multicanal, o objetivo principal é a experiência total do cliente; no omnichannel, é maximizar a venda de cada canal individualmente.
c) O omnichannel é a gestão sinérgica dos canais e pontos de contato para otimizar a experiência do cliente e o desempenho entre os canais, e a pergunta da empresa passa a ser como o cliente se moveu entre os canais até comprar.
d) O comportamento de pesquisar em um canal e comprar em outro é um problema exclusivo de empresas multicanal, e desaparece quando a empresa adota o omnichannel.
e) Redes sociais e mobile não são considerados pontos de contato na gestão omnichannel, pois não realizam vendas diretamente.

<details><summary>Ver resposta</summary>

**Resposta: C.** É a definição dos autores. (A) Errada: a diferença é de **lógica de gestão** (silo × integração), não de quantidade. (B) Inverte os objetivos. (D) O *research shopping* é comportamento do cliente, não some com o omnichannel; o omnichannel passa a **gerenciá-lo**. (E) O material inclui explicitamente redes sociais e mobile como pontos de contato.

</details>

### Questão N2

&emsp;Considere dois consumidores:

- **Ana** passa a semana comparando preços e avaliações de uma bicicleta elétrica no celular e, no sábado, vai à loja física testar o modelo e o compra lá.
- **Bruno** vai à mesma loja, testa a bicicleta com a ajuda do vendedor e, ainda no corredor, compra o mesmo modelo em um marketplace pelo celular, por um preço menor.

&emsp;Os comportamentos de Ana e Bruno são, respectivamente:

a) Showrooming e webrooming.
b) Webrooming e showrooming.
c) Omnichannel e multicanal.
d) Phygital e figital.
e) Webrooming e webrooming, pois ambos usaram a internet.

<details><summary>Ver resposta</summary>

**Resposta: B.** **Webrooming**: pesquisa online, compra na loja (Ana). **Showrooming**: examina na loja, compra online, muitas vezes em outro varejista (Bruno). Os dois são formas de *research shopping* (Verhoef, Neslin e Vroomen, 2007). Dado de apoio: 97% pesquisam online antes de ir à loja (CNDL/SPC, 2019).

</details>

### Questão N3

&emsp;Sobre os conceitos de phygital e figital, avalie as afirmações:

I. Para Wided Batat, o phygital deve ser tratado como um campo da experiência do cliente, e não apenas como uma lógica de canal; ela propõe substituir os 7Ps por um mix experiencial, os 7Es.
II. Para Silvio Meira, o figital é o espaço formado pela articulação de três dimensões: física, digital e social.
III. Segundo Meira, no longo prazo todo o varejo físico se tornará digital, e o figital é apenas uma fase de transição.

É correto o que se afirma em:

a) I, apenas.
b) II, apenas.
c) I e II, apenas.
d) II e III, apenas.
e) I, II e III.

<details><summary>Ver resposta</summary>

**Resposta: C.** I e II reproduzem as duas lentes do material (Batat: experiência; Meira: espaço de negócios). III é falsa: Meira afirma que **nem tudo se tornará digital, nem no longo prazo**; os espaços físico, digital e social articulados formam o figital.

</details>

### Questão N4

&emsp;Uma rede de farmácias quer instalar totens com reconhecimento facial na entrada das lojas para oferecer descontos personalizados aos clientes já cadastrados no app. Considerando as barreiras e os limites da personalização omnichannel discutidos em aula, assinale a alternativa correta:

a) Como o objetivo é oferecer desconto, o cliente se beneficia e, portanto, a coleta do dado biométrico dispensa base legal.
b) O dado biométrico é classificado pela LGPD como dado pessoal sensível, o que exige base legal e transparência; além disso, a jornada personalizada não pode piorar a experiência de quem não usa o app ou prefere o atendimento tradicional.
c) Quanto mais notificações e pop-ups o totem exibir, maior será a conversão, pois o cliente é exposto a mais ofertas.
d) A principal barreira à personalização é técnica; problemas de organização e cultura, como metas separadas por canal, não interferem no projeto.
e) A loja física já coleta tantos dados quanto o online, por isso o totem não traz informação nova.

<details><summary>Ver resposta</summary>

**Resposta: B.** LGPD, art. 5º, II: dado biométrico é **sensível**. Os três limites do material: privacidade, excesso de notificação (C errada) e quem fica de fora. (D) Errada: as três barreiras da McKinsey são tecnologia, experiência/equipe e **organização e cultura**. (E) Errada: a loja física é justamente onde "o cliente muitas vezes não é reconhecido; nenhum dado é coletado".

</details>

### Questão N5

&emsp;Segundo a IFR (*World Robotics 2025*, dados de 2024), as vendas de robôs de serviço profissionais chegaram a quase 200 mil unidades (+9%). Transporte e logística cresceram 14% (102,9 mil unidades), enquanto hospitalidade (guia e informação ao público) caiu 11%. No mesmo ano, o Goldman Sachs elevou de US$ 6 bilhões para US$ 38 bilhões a previsão para o mercado de humanoides em 2035.

&emsp;Com base nesses dados, avalie as afirmações:

I. A logística concentra o mercado real porque envolve tarefas repetitivas, em ambiente controlado e com retorno fácil de medir.
II. A previsão de US$ 38 bilhões para humanoides em 2035 indica que esse já é hoje um mercado consolidado, com vendas concretas na mesma ordem de grandeza.
III. A queda da categoria de hospitalidade é coerente com a dificuldade de robôs que interagem com pessoas em ambientes imprevisíveis, como mostram os pilotos em estações (muitos pilotos, pouca escala).

É correto o que se afirma em:

a) I, apenas.
b) II, apenas.
c) I e III, apenas.
d) II e III, apenas.
e) I, II e III.

<details><summary>Ver resposta</summary>

**Resposta: C.** O ponto central da aula é separar **previsão de mercado** de **mercado real**: uma estimativa para 2035 não equivale a vendas hoje (II falsa). "Robô que carrega caixa vende mais do que robô que conversa com gente" (I e III).

</details>

### Questão N6

&emsp;Uma operadora de metrô decide aplicar o método pre-mortem antes de lançar robôs de orientação com IA generativa. Sobre esse método, avalie as asserções e a relação proposta entre elas:

I. No pre-mortem, a equipe assume que o projeto já fracassou e precisa explicar por quê, o que facilita a crítica ao plano

PORQUE

II. declarar o fracasso como fato elimina a necessidade de definir indicadores, já que as causas do fracasso passam a ser conhecidas com certeza.

a) As asserções I e II são proposições verdadeiras, e a II é uma justificativa correta da I.
b) As asserções I e II são proposições verdadeiras, mas a II não é uma justificativa correta da I.
c) A asserção I é uma proposição verdadeira, e a II é uma proposição falsa.
d) A asserção I é uma proposição falsa, e a II é uma proposição verdadeira.
e) As asserções I e II são proposições falsas.

<details><summary>Ver resposta</summary>

**Resposta: C.** I está correta (Gary Klein, 2007): declarar o fracasso como fato libera a **crítica sem ameaça** e combate o excesso de confiança. II está errada: uma das entregas do pre-mortem é justamente o **sinal de alerta**, um **indicador preditivo** que avisaria, antes do fracasso, que ele estava chegando.

</details>

### Questão N7

&emsp;Uma empresa de robôs autônomos de limpeza planeja sua entrada em uma rede com **4.000 supermercados**, usando a curva de adoção de Rogers e Moore:

- Inovadores: 2,5%
- Adotantes iniciais (visionários): 13,5%
- Maioria inicial (pragmáticos): 34%
- Maioria tardia (conservadores): 34%
- Retardatários (céticos): 16%

&emsp;Depois de seis meses, os dados foram: **70% dos inovadores**, **30% dos adotantes iniciais** e **5% da maioria inicial** já adotaram o robô. Quantos supermercados, ao todo, já adotaram?

a) 162
b) 232
c) 300
d) 640
e) 2.000

<details><summary>Ver resposta</summary>

**Resposta: C.**
- Inovadores: 2,5% × 4.000 = 100 → 70% = **70**
- Adotantes iniciais: 13,5% × 4.000 = 540 → 30% = **162**
- Maioria inicial: 34% × 4.000 = 1.360 → 5% = **68**
- Total: 70 + 162 + 68 = **300**

A (B) esquece a maioria inicial (70 + 162). A (D) soma os segmentos inteiros do mercado inicial (100 + 540). Repare que a empresa já começou a cruzar o **abismo** (chasm) de Moore, pois existe adoção na maioria inicial.

</details>

### Questão N8

&emsp;Uma startup lança um exoesqueleto para operadores de armazém. Para acelerar a adoção, ela oferece um período de teste gratuito de 15 dias em um único turno (I) e publica vídeos comparando a fadiga dos operadores com e sem o equipamento (II). Além disso, redesenha o produto para que ele seja vestido em menos de um minuto, sem treinamento (III).

&emsp;Segundo as cinco qualidades de uma inovação de Rogers, as ações I, II e III atuam, respectivamente, sobre:

a) Vantagem relativa, compatibilidade e observabilidade.
b) Experimentabilidade, observabilidade e complexidade.
c) Observabilidade, experimentabilidade e vantagem relativa.
d) Compatibilidade, complexidade e experimentabilidade.
e) Experimentabilidade, vantagem relativa e compatibilidade.

<details><summary>Ver resposta</summary>

**Resposta: B.** Testar em pequena escala reduz o risco = **experimentabilidade**. Resultados visíveis = **observabilidade**. Mais simples de entender e usar = menor **complexidade**. Lembre também: "propaganda espalha informação, mas conversas espalham adoção" (redes entre pares).

</details>

### Questão N9

&emsp;Everett Rogers e Geoffrey Moore descreveram a difusão de inovações. Sobre esse modelo, avalie as afirmações:

I. Segundo Rogers, quem muda são as inovações, não as pessoas: o sucesso depende de a inovação evoluir (reinvenção) para atender grupos cada vez mais exigentes.
II. Uma estratégia adequada é tentar mover as pessoas de um segmento para outro, transformando retardatários em inovadores por meio de propaganda.
III. A maioria inicial quer produtos completos, testados, dentro de padrões e usados por conhecidos; por isso, a validação por pares e por líderes de opinião é decisiva para cruzar o abismo.

Está(ão) correta(s):

a) Apenas I.
b) Apenas II.
c) Apenas I e III.
d) Apenas II e III.
e) I, II e III.

<details><summary>Ver resposta</summary>

**Resposta: C.** II é falsa: o material alerta que **não se deve tentar mover pessoas entre segmentos**, porque o tipo de adotante depende do contexto (alguém pode ser pioneiro em um assunto e retardatário em outro).

</details>

### Questão N10

&emsp;A Michelin lançou o pneu *run-flat* PAX, que permitia rodar com o pneu furado. A tecnologia funcionava, mas exigia aros especiais e um novo equipamento de reparo, que as oficinas precisariam comprar. As oficinas, que lucravam mais substituindo pneus do que consertando, não aderiram, e o produto fracassou.

&emsp;À luz da visão de ecossistema de Ron Adner, o fracasso do PAX é melhor explicado por:

a) Risco de coinovação, pois as oficinas não tinham capacidade técnica de operar o novo equipamento.
b) Risco de cadeia de adoção, pois um parceiro essencial (as oficinas) não tinha disposição ou incentivo para mudar o que fazia, e ninguém liderou esse alinhamento.
c) Falta de vantagem competitiva, pois o pneu era tecnicamente inferior aos concorrentes.
d) Visão de ecossistema por afiliação, pois a Michelin tinha poucos parceiros cadastrados em sua plataforma.
e) Destruição criativa, pois o PAX substituiu completamente os pneus tradicionais.

<details><summary>Ver resposta</summary>

**Resposta: B.** O problema não era capacidade (coinovação), e sim **incentivo**: substituir era mais lucrativo do que consertar. Adner define o ecossistema como **estrutura de alinhamento** em torno de uma proposta de valor; participar não é o mesmo que estar alinhado. Há ainda a **interdependência assimétrica**: a Michelin dependia mais das oficinas do que elas dela. A estratégia de ecossistema busca **alinhamento**, não apenas vantagem competitiva.

</details>

### Questão N11

&emsp;Segundo Carlota Perez, cada revolução tecnológica tem um big-bang, um insumo barato, produtos-vitrine e uma infraestrutura. Assinale a alternativa que associa corretamente a revolução aos seus elementos:

a) 2ª revolução (vapor e ferrovias): big-bang no microprocessador Intel; insumo barato: semicondutores; infraestrutura: internet.
b) 4ª revolução (petróleo, automóvel e produção em massa): big-bang no Ford Modelo T (1908); insumo barato: petróleo e plásticos; infraestrutura: estradas e eletricidade.
c) 5ª revolução (informação e telecomunicações): big-bang na usina Bessemer; insumo barato: aço; infraestrutura: ferrovias transcontinentais.
d) 1ª revolução (industrial): big-bang na locomotiva Rocket; insumo barato: carvão; infraestrutura: ferrovias nacionais.
e) 3ª revolução (aço e eletricidade): big-bang na fábrica de Arkwright; insumo barato: energia hidráulica; infraestrutura: canais.

<details><summary>Ver resposta</summary>

**Resposta: B.** As demais trocam os elementos entre revoluções. Sequência correta: 1ª Arkwright (1771), energia hidráulica, canais; 2ª Rocket (1829), carvão, ferrovias nacionais; 3ª Bessemer/Carnegie (1875), aço, ferrovias transcontinentais e rotas marítimas; 4ª Modelo T (1908), petróleo, estradas; 5ª microprocessador Intel (1971), semicondutores, internet.

</details>

### Questão N12

&emsp;Sobre Schumpeter, Perez e o paradigma tecnoeconômico, avalie as afirmações:

I. Para Schumpeter, invenção é uma descoberta técnica, enquanto inovação é a introdução comercial de algo novo, feita pelo empreendedor.
II. Na destruição criativa, a parte destrutiva é condição para colher os ganhos da inovação, o que ajuda a explicar a resistência que grandes inovações enfrentam.
III. O paradigma tecnoeconômico favorece igualmente todas as inovações, inclusive as incompatíveis com ele, e por isso facilita a chegada da revolução seguinte.

É correto o que se afirma em:

a) I, apenas.
b) III, apenas.
c) I e II, apenas.
d) II e III, apenas.
e) I, II e III.

<details><summary>Ver resposta</summary>

**Resposta: C.** III é falsa: o paradigma funciona como **mecanismo de inclusão e exclusão**, favorecendo inovações compatíveis e desencorajando as incompatíveis. Por excesso de adaptação, o paradigma que favorece uma revolução **atrapalha** a seguinte.

</details>

### Questão N13

&emsp;Uma fabricante consolidada de robôs industriais vende braços robóticos de alta precisão para montadoras, e a cada ano lança modelos mais rápidos e mais caros para seus clientes mais rentáveis. Uma startup passa a vender braços robóticos simples e baratos, "bons o suficiente", para pequenas padarias e oficinas que **nunca tiveram** automação, porque as soluções existentes eram caras e complexas demais. A fabricante consolidada não vê ameaça nesse movimento.

&emsp;Segundo Christensen, a estratégia da startup corresponde a:

a) Inovação incremental, pois melhora o produto dentro de um quadro de soluções já aceito.
b) Disrupção de baixo custo (por baixo), pois atende o cliente atendido em excesso pela fabricante consolidada.
c) Disrupção de novo mercado (por fora), pois compete contra o não consumo com um produto mais simples e barato.
d) Inovação radical, pois todo produto mais barato rompe com o passado.
e) Não há disrupção possível, pois a startup tem menos recursos que a fabricante consolidada.

<details><summary>Ver resposta</summary>

**Resposta: C.** O alvo são clientes que **nem eram clientes** (não consumo): disrupção **por fora**. Seria **por baixo** se a startup atendesse os clientes menos exigentes que **já compram** da fabricante e são atendidos em excesso. (E) Errada: ter menos recursos é justamente o perfil da entrante. Lembre: disrupção é **processo**, não produto; só se confirma se a entrante subir e os clientes principais migrarem.

</details>

### Questão N14

&emsp;Norman e Verganti organizam os tipos de inovação segundo a mudança de **tecnologia** e a mudança de **significado**. Um fabricante usa a mesmíssima tecnologia de um aspirador robô doméstico, mas o reposiciona como "companhia para idosos que moram sozinhos", que circula pela casa e avisa a família se não detectar movimento por muitas horas. Esse caso corresponde a:

a) *Market-pull*, pois tecnologia e significado se mantêm.
b) *Technology-push*, pois muda a tecnologia e mantém o significado.
c) *Meaning-driven*, pois a tecnologia se mantém e o significado muda.
d) *Technology epiphany*, pois mudam tecnologia e significado.
e) *Hill climbing*, pois é resultado de ciclos de teste com usuários que levam a uma inovação radical.

<details><summary>Ver resposta</summary>

**Resposta: C.** Mesma tecnologia, novo "porquê" de o produto existir. (E) Errada: o *hill climbing* (melhoria contínua centrada no usuário) leva ao topo do morro local, mas **não** a algo radicalmente novo.

</details>

### Questão N15

&emsp;Sobre inovação incremental e radical (Norman e Verganti), avalie as afirmações:

I. A inovação radical costuma nascer pior que as soluções existentes, e é a inovação incremental que a torna boa o bastante para ser adotada.
II. Pelos critérios de Dahlin e Behrens, uma inovação é radical quando é nova, única e adotada; os dois primeiros critérios medem a radicalidade, e o terceiro mede o sucesso.
III. A lâmpada de Edison é exemplo de que inovações radicais surgem do nada, sem antecessores.

a) Somente I está correta.
b) Somente I e II estão corretas.
c) Somente II está correta.
d) Somente II e III estão corretas.
e) I, II e III estão corretas.

<details><summary>Ver resposta</summary>

**Resposta: B.** III é falsa: Edison **não inventou** a lâmpada. Aumentou a vida útil e montou o sistema inteiro (usinas, distribuição, fiação, soquetes). "Nada nasce do nada": o radical está em como as peças se juntam.

</details>

---

# 3. Design

### Questão D1

&emsp;Em um estudo da Georgia Tech (2016), 37 de 42 participantes seguiram um robô-guia durante uma simulação de emergência, mesmo depois de ele ter errado o caminho antes, ignorando as saídas sinalizadas.

&emsp;Considerando os conceitos estudados sobre confiança em robôs, o resultado ilustra principalmente:

a) Confiança calibrada, pois os participantes confiaram na medida do que o robô realmente fazia.
b) Vale da estranheza, pois a semelhança quase humana do robô gerou repulsa.
c) *Overtrust*, efeito do encanto, em que as pessoas confiam além do que o robô merece, a ponto de seguir quem já errou.
d) Confiança de menos, efeito do medo, que afasta justamente quem precisa de ajuda.
e) Usuário quimera, pois os participantes eram consumidores, recursos, trabalhadores e produtos ao mesmo tempo.

<details><summary>Ver resposta</summary>

**Resposta: C.** "Confiar não é ser confiável." A meta de projeto é a **confiança calibrada**: o robô diz o que sabe, o que não sabe e quando chamar a SSO. O estudo é o exemplo clássico de **confiança demais**.

</details>

### Questão D2

&emsp;Um robô de orientação em uma estação funciona de forma totalmente autônoma 99% do tempo. Quando surge um caso que ele não sabe resolver, ele aciona um agente da SSO, que nos últimos meses quase nunca precisou intervir. Em um teste, o agente levou muito mais tempo do que o previsto para entender a situação e assumir o atendimento.

&emsp;Avalie as afirmações:

I. O atraso é coerente com o problema *out-of-the-loop*: quanto mais o robô faz sozinho, mais o humano demora a assumir.
II. Pelo modelo de consciência situacional de Endsley, o agente precisa perceber o que acontece, entender o que significa e prever o que vem a seguir, e cada etapa consome tempo.
III. A solução recomendada é tornar o robô totalmente autônomo, eliminando o takeover, já que equipes de resgate preferem robôs sem intervenção humana.

É correto o que se afirma em:

a) I, apenas.
b) III, apenas.
c) I e II, apenas.
d) II e III, apenas.
e) I, II e III.

<details><summary>Ver resposta</summary>

**Resposta: C.** III é falsa: segundo Murphy (2004), equipes de resgate **recusavam** robôs totalmente autônomos, porque o humano precisa poder intervir. O risco do takeover está no **intervalo entre o pedido e a ação do humano**.

</details>

### Questão D3

&emsp;Uma equipe desenhou a máquina de estados do robô da estação com os estados *Ocioso*, *Atendendo*, *Conduzindo*, *Aguardando operador* e *Com a SSO*. Na revisão, foram apontados os seguintes problemas:

1. No estado *Aguardando operador*, o robô espera indefinidamente até que um agente aceite o atendimento.
2. Se o link cair durante *Conduzindo*, não há transição definida.
3. Depois que a SSO resolve o caso, o robô volta automaticamente a *Ocioso*, sem confirmação.

&emsp;Os problemas 1, 2 e 3 violam, respectivamente, as regras de:

a) Gatilho, timeout e estado seguro.
b) Timeout, estado seguro e devolução.
c) Estado seguro, devolução e gatilho.
d) Devolução, gatilho e timeout.
e) Timeout, devolução e estado seguro.

<details><summary>Ver resposta</summary>

**Resposta: B.** Regras do diagrama de takeover: (1) **gatilho**: toda transição diz o que a dispara; (2) **timeout**: nenhum estado espera o humano para sempre; (3) **estado seguro**: alcançável de qualquer estado (perda de link leva ao estado seguro: para, sinaliza e escala); (4) **devolução**: o atendimento volta ao robô com confirmação.

</details>

### Questão D4

&emsp;Uma equipe propõe que o robô da estação sinalize "preciso de ajuda" apenas acendendo um LED vermelho, e "vou virar à direita" apenas acendendo um LED amarelo, ambos no topo do robô. Sobre essa proposta, assinale a alternativa correta:

a) A proposta é adequada, pois a luz é vista de longe e funciona bem em qualquer iluminação.
b) A proposta é adequada, desde que as cores sejam bem saturadas, pois cores diferentes tornam os sinais inconfundíveis.
c) A proposta falha porque usa um único canal e diferencia os sinais só pela cor; cada sinal deveria usar pelo menos dois canais, e sinais que podem aparecer juntos deveriam diferir em pelo menos duas coisas, como ritmo, som, movimento ou duração.
d) A proposta falha apenas porque o LED vermelho deveria ser substituído por uma tela, que é o canal mais universal.
e) A proposta falha porque robôs sem rosto não precisam de eHMI; basta o robô parar quando alguém se aproximar.

<details><summary>Ver resposta</summary>

**Resposta: C.** Regras: **pelo menos dois canais por sinal** e **nada só por cor** (uma pessoa cega não percebe luz; uma pessoa daltônica falha com "luz vermelha"). Sinais **inconfundíveis**: mudar pelo menos duas coisas; "mudar só a cor não conta". (D) Errada: o canal mais universal é o **movimento**; a tela só funciona para quem está olhando. (E) Errada: robô sem sinal é considerado **socialmente inaceitável** (Hetherington, 2021).

</details>

### Questão D5

&emsp;Em testes do robô de orientação, foram medidos os seguintes tempos médios para responder a uma pergunta por voz:

| Etapa | Tempo |
|---|---:|
| VAD (detectar fim da fala) | 250 ms |
| STT (fala → texto) | 350 ms |
| LLM (gerar resposta) | 1.400 ms |
| TTS (texto → voz) | 300 ms |

&emsp;Sabendo que, entre pessoas, a resposta começa em cerca de 200 ms, assinale a alternativa correta:

a) O passageiro espera 1,4 s em silêncio, pois só o LLM conta como tempo de espera; a solução é trocar o LLM.
b) O passageiro espera 2,3 s em silêncio, cerca de 11 vezes o tempo de uma conversa humana; a solução recomendada é emitir um sinal rápido ("te ouvi") na camada rápida, antes da resposta completa.
c) O passageiro espera 2,3 s, mas como as etapas acontecem em paralelo, o tempo percebido é o da etapa mais lenta (1,4 s).
d) O passageiro espera 0,6 s, pois VAD e STT são as únicas etapas percebidas.
e) O tempo é irrelevante, pois o passageiro sabe que está falando com uma máquina.

<details><summary>Ver resposta</summary>

**Resposta: B.** As etapas acontecem **uma depois da outra**, então o tempo em silêncio é a **soma**: 250 + 350 + 1.400 + 300 = **2.300 ms = 2,3 s** (2.300 / 200 ≈ 11,5). Cada intenção do robô tem **gatilho, prazo e sinal**, e o sinal rápido deve vir antes da resposta.

</details>

### Questão D6

&emsp;No statechart do robô, a equipe definiu a seguinte ordem de prioridade: 0 emergência, 1 falha segura e modo degradado, 2 condução, 3 atendimento, 4 ocioso. Enquanto o robô conduz uma passageira até o elevador, ela diz "estou passando mal".

&emsp;Sobre o comportamento esperado e os recursos do statechart, avalie as afirmações:

I. Por preempção, o evento de maior prioridade (emergência) interrompe o estado *Condução* em qualquer ponto, e o statechart precisa especificar para onde o robô volta depois.
II. Com estados compostos, uma única seta "emergência" saindo do estado *Atendendo* vale para todos os seus estados internos.
III. Regiões paralelas impedem que o robô sinalize para quem passa enquanto conversa com a passageira, pois só um estado pode estar ativo por vez.

a) Somente I está correta.
b) Somente I e II estão corretas.
c) Somente II está correta.
d) Somente II e III estão corretas.
e) I, II e III estão corretas.

<details><summary>Ver resposta</summary>

**Resposta: B.** III é falsa: **regiões paralelas** são justamente duas máquinas ao mesmo tempo (uma da conversa e outra da sinalização para quem passa). Os três recursos que o statechart (Harel, 1987) acrescenta à máquina de estados simples: estados compostos, regiões paralelas e condições nas transições.

</details>

### Questão D7

&emsp;Uma equipe quer verificar duas coisas antes de construir o robô: (1) se, dado o robô em *Ocioso*, quando uma pessoa chega a menos de 1,5 m, então ele gira para ela em até 500 ms; e (2) se pedestres, inclusive pessoas com deficiência, entendem que a faixa de luz piscando significa "vou parar". Os testes mais adequados para (1) e (2) são, respectivamente:

a) Mágico de Oz e *harness*.
b) *Harness* (dado / quando / então) e Mágico de Oz.
c) Pre-mortem e *harness*.
d) Mágico de Oz e Mágico de Oz.
e) *Harness* e pre-mortem.

<details><summary>Ver resposta</summary>

**Resposta: B.** O **harness** testa **comportamento**: o robô faz o que a especificação manda? O **Mágico de Oz** testa **compreensão**: as pessoas entendem o sinal? Nele, um humano escondido opera a máquina (como no Ghost Driver, em que o "carro autônomo" era uma pessoa fantasiada de banco).

</details>

### Questão D8

&emsp;Uma empresa considera dar ao robô da estação um rosto de silicone extremamente realista, com expressões faciais quase humanas. Com base no vale da estranheza (Mori, 1970), a recomendação mais coerente é:

a) Buscar a semelhança total com o humano, pois a afinidade cresce sempre com a semelhança.
b) Mirar no "primeiro pico" de afinidade, com uma aparência amigável mas claramente de máquina, pois o "quase perfeito" pode gerar repulsa, e o movimento aprofunda o vale.
c) Usar o rosto realista apenas com o robô em movimento, pois o movimento reduz a repulsa.
d) Ignorar a aparência, pois ela não tem relação com a confiança do passageiro.
e) Substituir o rosto por uma tela com texto, pois o vale da estranheza se aplica apenas a robôs com rosto.

<details><summary>Ver resposta</summary>

**Resposta: B.** Conselho do próprio Mori: mirar no primeiro pico, não na semelhança total. O movimento **aprofunda** o vale (C errada). E cada reação (encanto, ameaça, medo) altera o quanto confiamos (D errada).

</details>

### Questão D9

&emsp;Às 18h, uma passageira diz ao robô "não tô me sentindo bem", mas pede só a localização do banheiro. O modelo de linguagem classifica a frase com baixa confiança, e o agente mais próximo está a 40 m. Considerando os princípios de projeto estudados, assinale a alternativa correta:

a) O robô deve obedecer ao pedido e indicar o banheiro, pois a 2ª Lei de Asimov (obedecer) tem prioridade sobre a 1ª.
b) O robô deve conduzir a passageira até a SSO sem avisar ninguém, pois isso economiza tempo.
c) O robô deve encerrar o atendimento, já que a confiança da classificação é baixa.
d) O caso envolve a segurança de uma pessoa e, portanto, deve passar por um humano: o robô pode parar, sinalizar e acionar a SSO, mas não deve conduzir quem relatou mal súbito sem avisar a SSO.
e) O robô deve responder apenas com o LLM, pois os passageiros esperam que um chatbot de IA entenda qualquer pergunta.

<details><summary>Ver resposta</summary>

**Resposta: D.** Regra: **o que é irreversível ou envolve a segurança de uma pessoa passa por um humano**. "Conduzir quem relatou mal súbito sem avisar a SSO" está na lista do que o robô **nunca** faz sem um humano. (A) Errada: na hierarquia de Asimov, a 1ª Lei (não ferir) vem antes da 2ª (obedecer). (E) descreve o risco da **herança de interface**: quando o modelo mental diverge do sistema, a pessoa erra com confiança.

</details>

---

# 4. Matemática

&emsp;Esta seção se baseia principalmente nos **Desafios de Matemática 1 e 2** (`matematica/desafio1/desafio1.pdf` e `matematica/desafio2/desafio2.pdf`): o mesmo contexto do robô de serviço na estação, os mesmos tipos de afirmação e cálculos feitos sem calculadora. Os desafios usam dois formatos:

- **Soma:** cada afirmação vale (1), (2) ou (4), e você informa a soma das corretas (de 0 a 7).
- **Seleção:** uma alternativa correta.

&emsp;Na prova regular, o formato é A–E. Por isso, a maioria das questões abaixo está em A–E, mas algumas mantêm o formato **soma** para você treinar dos dois jeitos.

## 4.1 Redes neurais, pesos e ativações (Desafio 1)

### Questão M1 (teórica)

&emsp;O pipeline de um robô de serviço autônomo usa uma rede feedforward multicamadas (MLP) para classificar as intenções dos passageiros em uma estação. Sobre a estrutura e o fluxo de sinais dessa rede, avalie as afirmações:

I. Os neurônios da camada de entrada calculam somas ponderadas com bias e aplicam funções não lineares antes de repassar o sinal.
II. A camada de saída retroage diretamente sobre os sensores físicos para recalibrar o ganho de leitura em tempo real.
III. Na execução matricial, uma camada intermediária só inicia o processamento depois que todos os neurônios da camada imediatamente anterior concluíram suas ativações.

É correto o que se afirma em:

a) I, apenas.
b) II, apenas.
c) III, apenas.
d) I e III, apenas.
e) I, II e III.

<details><summary>Ver resposta</summary>

**Resposta: C.** I é falsa: a camada de entrada só **recebe e repassa** os dados (cada unidade representa uma característica); quem calcula z = Wx + b e aplica a ativação são as camadas ocultas e a de saída. II é falsa: no feedforward, o sinal vai da entrada para a saída **sem retornar** às camadas anteriores, e a saída não age sobre sensores. III é verdadeira: A_nova = g(W·A + B) depende da saída inteira da camada anterior. No formato soma do desafio, a resposta seria **4**.

</details>

### Questão M2 (teórica, formato soma)

&emsp;A equipe calibra os neurônios do módulo de triagem de emergências do robô. Avalie as afirmações sobre o papel dos pesos e do bias:

(1) Na implementação matricial, o bias pode ser modelado como uma camada oculta adicional formada por neurônios sem conexões sinápticas.
(2) Se todos os pesos de um neurônio forem exatamente zero (w = 0), o potencial linear z fica constante e igual a b, e o neurônio se torna insensível às variações das entradas.
(4) No plano das entradas (x1, x2), o vetor de pesos não nulo [w1; w2] define apenas o deslocamento da reta de decisão, sem influenciar sua inclinação.

Informe a soma das afirmações corretas.

<details><summary>Ver resposta</summary>

**Resposta: SOMA = 2.**
- (1) Falsa. O truque matricial é tratar o bias como um **peso extra ligado a uma entrada fixa igual a 1** (x0 = 1), e não como uma camada oculta.
- (2) Verdadeira. z = 0·x1 + 0·x2 + b = b, qualquer que seja a entrada.
- (4) Falsa. É o contrário: os **pesos** definem a **orientação (inclinação)** da reta w1x1 + w2x2 + b = 0, e o **bias** a **desloca**. Exemplo: com w = [1; 1], a reta é x2 = −x1 − b; mudar b desloca a reta sem girá-la, e mudar a proporção entre w1 e w2 gira a reta.

Atenção: no seu Desafio 1, essa questão foi respondida como 1, mas o correto é 2. Vale revisar esse ponto.

</details>

### Questão M3 (teórica)

&emsp;Sobre as funções de ativação nas camadas ocultas e de saída do robô, avalie as afirmações:

I. Pela composição de transformações afins, uma rede com várias camadas que usa apenas ativações lineares equivale a uma única transformação afim e, por isso, não consegue resolver problemas não linearmente separáveis, como o XOR.
II. A ReLU, f(z) = max(0, z), limita a saída ao intervalo simétrico entre −1 e +1.
III. A sigmoide, σ(z) = 1/(1 + e^(−z)), comprime os valores no intervalo aberto (0, 1), o que permite interpretar a saída como uma probabilidade.

É correto o que se afirma em:

a) I, apenas.
b) II, apenas.
c) I e III, apenas.
d) II e III, apenas.
e) I, II e III.

<details><summary>Ver resposta</summary>

**Resposta: C.** No formato soma: (1) + (4) = **5**. II descreve a **tanh** (−1 a 1). A ReLU vai de **0 até +∞**. Por que I é verdadeira: W2(W1x + b1) + b2 = (W2W1)x + (W2b1 + b2), que é uma única matriz e um único vetor. Sem não linearidade, empilhar camadas não aumenta o poder da rede.

</details>

### Questão M4 (cálculo)

&emsp;No módulo de percepção do robô, um neurônio pondera a intensidade acústica (x1 = 4) e a proximidade de passageiros (x2 = 1), com pesos w = [1; −3] e bias b = −2. Avalie as afirmações:

I. A contribuição do primeiro sensor (w1·x1) vale 4, e a do segundo (w2·x2) vale −3.
II. O potencial linear do neurônio é z = −1.
III. Com a função degrau (f(z) = 1 se z ≥ 0; f(z) = 0 se z < 0), o neurônio ativa a resposta operacional (saída 1).
IV. Com a ReLU, a saída do neurônio seria 0.

Assinale a alternativa correta.

a) Somente I e II são verdadeiras.
b) Somente I, II e IV são verdadeiras.
c) Somente II e III são verdadeiras.
d) Somente III e IV são verdadeiras.
e) Todas as afirmativas são verdadeiras.

<details><summary>Ver resposta</summary>

**Resposta: B.** z = 1·4 + (−3)·1 − 2 = 4 − 3 − 2 = **−1**. Degrau(−1) = **0** (III falsa). ReLU(−1) = max(0, −1) = **0** (IV verdadeira). Cuidado com o sinal do bias: esquecê-lo daria z = 1 e saída 1.

</details>

### Questão M5 (cálculo, formato soma)

&emsp;O sistema de desvio de obstáculos usa neurônios ocultos com ReLU. Dois neurônios dessa camada geram potenciais brutos z1 = 3 e z2 = −2. Avalie:

(1) Se o potencial de um neurônio fosse exatamente z = 0, a ReLU computaria 0.
(2) Se todos os pesos e o bias do primeiro neurônio forem multiplicados por 2 (seu potencial passa a 2·z1), a nova saída ativada será 6.
(4) Se todos os pesos e o bias do segundo neurônio forem multiplicados por 2, sua saída ativada passa a ser −4.

Informe a soma das afirmações corretas.

<details><summary>Ver resposta</summary>

**Resposta: SOMA = 3.**
- (1) Verdadeira: ReLU(0) = max(0, 0) = 0.
- (2) Verdadeira: 2·3 = 6 → ReLU(6) = 6. Para potenciais positivos, a ReLU é linear: multiplicar a entrada por um fator positivo multiplica a saída pelo mesmo fator.
- (4) Falsa: 2·(−2) = −4 → ReLU(−4) = **0**. A ReLU nunca devolve valor negativo.

</details>

### Questão M6 (cálculo)

&emsp;O processamento embarcado de telemetria propaga uma camada oculta com Z = WX + B e ReLU elemento a elemento. O vetor de leituras é X = [2; 3], e:

W = [[1, −2], [3, 1]] (linha 1 = neurônio 1; linha 2 = neurônio 2) e B = [1; −4]

&emsp;O vetor de potenciais Z e o vetor ativado A são, respectivamente:

a) Z = [−3; 5] e A = [0; 5]
b) Z = [−3; 5] e A = [−3; 5]
c) Z = [3; 5] e A = [3; 5]
d) Z = [−4; 9] e A = [0; 9]
e) Z = [11; −1] e A = [11; 0]

<details><summary>Ver resposta</summary>

**Resposta: A.**
- z1 = 1·2 + (−2)·3 + 1 = 2 − 6 + 1 = **−3** → ReLU = 0
- z2 = 3·2 + 1·3 − 4 = 6 + 3 − 4 = **5** → ReLU = 5

(D) esquece o bias (−4; 9). (E) usa as **colunas** de W no lugar das linhas. Lembre: em Z = WX + B, cada **linha** de W corresponde a um neurônio.

</details>

### Questão M7 (cálculo)

&emsp;O subsistema de freio de emergência usa uma MLP com duas entradas, um neurônio oculto com ReLU e um neurônio de saída **linear**. A entrada é x = [1; 2]. Na camada oculta, w_h = [3; −1] e b_h = 1. Na saída, w_out = 2 e b_out = −1. Avalie as afirmações:

I. O potencial linear do neurônio oculto é z_h = 2.
II. O potencial de saída é z_out = w_out·a_h + b_out = 3.
III. Se o peso de saída fosse reduzido a zero (w_out = 0), a saída final seria −1.

Está(ão) correta(s):

a) Apenas I.
b) Apenas II.
c) Apenas I e II.
d) Apenas II e III.
e) I, II e III.

<details><summary>Ver resposta</summary>

**Resposta: E.** z_h = 3·1 + (−1)·2 + 1 = 2 → a_h = ReLU(2) = 2. z_out = 2·2 − 1 = **3** (saída linear, então a saída é 3). Com w_out = 0: z_out = 0·2 − 1 = **−1**, só o bias sobra (o mesmo raciocínio da afirmação (2) da Questão M2).

</details>

### Questão M8 (cálculo)

&emsp;Resolva os três itens, todos do robô da estação, e assinale a alternativa com os três resultados corretos:

1. Um neurônio de triagem tem entradas x = [1; 2], pesos w = [4; −2], bias b = 0 e saída sigmoide σ(z) = 1/(1 + e^(−z)). Qual é a probabilidade de saída?
2. Um neurônio anticolisão recebe X = [3; 1; 2], com pesos W = [2; −1; 1], bias b = −4 e ReLU. Qual é a ativação?
3. O neurônio final de decisão recebe as ativações a1 = 2 e a2 = 3, com pesos w1 = 1 e w2 = −2 e bias b = 3. Se z_out > 0, o robô entra em Navegação Guiada (y = 1); caso contrário, em Modo Ocioso (y = 0). Qual é o modo?

a) 1) 0,50; 2) 3; 3) Modo Ocioso, com z_out = −1.
b) 1) 1,00; 2) 3; 3) Navegação Guiada, com z_out = 1.
c) 1) 0,50; 2) 7; 3) Navegação Guiada, com z_out = 11.
d) 1) 0,00; 2) 0; 3) Modo Ocioso, com z_out = −1.
e) 1) 0,25; 2) 5; 3) Modo Ocioso, com z_out = −3.

<details><summary>Ver resposta</summary>

**Resposta: A.**
1. z = 4·1 + (−2)·2 + 0 = 0 → σ(0) = 1/(1 + e⁰) = 1/(1 + 1) = **0,50**. Essa é a "conta sem calculadora" mais comum: sempre que z = 0, a sigmoide vale 0,5.
2. z = 2·3 + (−1)·1 + 1·2 − 4 = 6 − 1 + 2 − 4 = **3** → ReLU = 3. (C) esquece o bias (7).
3. z_out = 1·2 + (−2)·3 + 3 = 2 − 6 + 3 = **−1** ≤ 0 → **Modo Ocioso**. (C) ignora o sinal de w2 (2 + 6 + 3 = 11).

</details>

## 4.2 Backpropagation e gradiente descendente (Desafio 2)

### Questão M9 (teórica)

&emsp;No treinamento supervisionado do modelo de intenções do robô, a equipe usa custo quadrático e retropropagação. Avalie as afirmações:

I. Quando o custo quadrático de uma amostra é exatamente zero e as derivadas locais existem, os gradientes dos parâmetros associados a essa amostra também são nulos.
II. Geometricamente, o gradiente do custo aponta para a direção de maior aumento local, e o seu oposto orienta a minimização.
III. Para calcular gradientes através das ativações, a implementação precisa das derivadas locais, ou de uma convenção de subgradiente nos pontos em que a derivada não existe (como a ReLU em z = 0).

É correto o que se afirma em:

a) I, apenas.
b) II, apenas.
c) I e II, apenas.
d) II e III, apenas.
e) I, II e III.

<details><summary>Ver resposta</summary>

**Resposta: E.** No formato soma: 1 + 2 + 4 = **7**.
- I: com C = (a − y)²/2, a derivada ∂C/∂a = (a − y). Se o custo é zero, a = y e ∂C/∂a = 0; pela regra da cadeia, todos os gradientes dessa amostra são multiplicados por zero.
- II: é por isso que a atualização é w − η·∂C/∂w (vai **contra** o gradiente).
- III: a ReLU não tem derivada em z = 0, e as bibliotecas adotam uma convenção (normalmente 0).

</details>

### Questão M10 (teórica)

&emsp;No módulo de controle motor do robô, um neurônio usa z = w·x + b, a = f(z) e custo C. Avalie as asserções e a relação proposta entre elas:

I. O termo intermediário δ = ∂C/∂z pode ser calculado uma única vez e reutilizado nos gradientes do peso e do bias

PORQUE

II. pela regra da cadeia, ∂C/∂w = δ·∂z/∂w = δ·x e ∂C/∂b = δ·∂z/∂b = δ·1, já que a derivada de z em relação a w é a entrada x e em relação a b é 1.

a) As asserções I e II são proposições verdadeiras, e a II é uma justificativa correta da I.
b) As asserções I e II são proposições verdadeiras, mas a II não é uma justificativa correta da I.
c) A asserção I é uma proposição verdadeira, e a II é uma proposição falsa.
d) A asserção I é uma proposição falsa, e a II é uma proposição verdadeira.
e) As asserções I e II são proposições falsas.

<details><summary>Ver resposta</summary>

**Resposta: A.** Os dois gradientes compartilham o fator δ; muda só o último fator (x para o peso, 1 para o bias). Por isso, **o gradiente do bias é igual ao próprio δ**. Consequência importante: se a derivada local da ativação for zero (por exemplo, ReLU com z < 0), δ = 0 e a contribuição de gradiente desse caminho é nula.

</details>

### Questão M11 (teórica)

&emsp;O otimizador embarcado ajusta os pesos com a regra w_novo = w − η·∂C/∂w, com η > 0. Avalie as afirmações:

I. Uma taxa de aprendizagem excessivamente alta pode causar oscilações ou divergência durante o ajuste.
II. Com taxa fixa e um gradiente que tende a zero, o tamanho do passo também tende a zero, mesmo sem garantia de ter chegado ao mínimo global.
III. O sinal negativo da regra faz o parâmetro caminhar obrigatoriamente no mesmo sentido do gradiente do custo.

É correto o que se afirma em:

a) I, apenas.
b) III, apenas.
c) I e II, apenas.
d) II e III, apenas.
e) I, II e III.

<details><summary>Ver resposta</summary>

**Resposta: C.** No formato soma: 1 + 2 = **3**. III é falsa: o sinal negativo faz o parâmetro andar no sentido **oposto** ao gradiente. II é verdadeira porque o passo é η·∂C/∂w: se o gradiente vai a zero (em um mínimo local, num ponto de sela ou numa região plana), o passo some, e o gradiente descendente não garante o mínimo global.

</details>

### Questão M12 (cálculo, formato soma)

&emsp;O módulo de navegação usa um neurônio de saída linear para prever um índice de velocidade segura. Nesta amostra, a saída é a = 13, o alvo é y = 10, e o custo instantâneo é C = (a − y)²/2. Avalie:

(1) Se a saída passasse a coincidir com o alvo (a = y), o custo e a derivada ∂C/∂a seriam ambos nulos.
(2) O resíduo a − y vale −3.
(4) O custo instantâneo dessa amostra vale 4,5.

Informe a soma das afirmações corretas.

<details><summary>Ver resposta</summary>

**Resposta: SOMA = 5.**
- (1) Verdadeira: C = 0 e ∂C/∂a = a − y = 0.
- (2) Falsa: a − y = 13 − 10 = **+3** (o sinal importa! −3 seria y − a).
- (4) Verdadeira: C = 3²/2 = 9/2 = **4,5**.

Repare que o "/2" existe para simplificar a derivada: ∂C/∂a = 2(a − y)/2 = a − y.

</details>

### Questão M13 (cálculo)

&emsp;O classificador de alerta do robô calcula z = w·x + b, a = z (saída linear) e C = (a − y)²/2. Para a amostra x = 2, w = 4, b = 1 e y = 6, os valores de δ = ∂C/∂z, ∂C/∂b e ∂C/∂w são, respectivamente:

a) 3, 3 e 6
b) −3, −3 e −6
c) 3, 6 e 3
d) 9, 9 e 18
e) 3, 1 e 2

<details><summary>Ver resposta</summary>

**Resposta: A.**
- Feedforward: z = 4·2 + 1 = 9 → a = 9.
- δ = ∂C/∂a · ∂a/∂z = (a − y)·1 = 9 − 6 = **3**.
- ∂C/∂b = δ·1 = **3**.
- ∂C/∂w = δ·x = 3·2 = **6**.

(B) troca o sinal do resíduo (y − a). (D) usa a saída no lugar do resíduo. Mais um treino, no estilo da questão VIII do desafio: com x = 4, a = 4 e y = 6, ∂C/∂w = (4 − 6)·4 = **−8**.

</details>

### Questão M14 (cálculo)

&emsp;O otimizador de triagem executa um passo de gradiente descendente com Δp = −η·g_p e p_novo = p + Δp. Os valores atuais são w = 5, b = −2, g_w = −6, g_b = 4 e η = 0,5. Avalie as afirmações:

I. O passo aplicado ao peso vale Δw = +3.
II. O novo peso é w = 2.
III. O passo aplicado ao bias vale Δb = −2, e o novo bias é b = −4.

Está(ão) correta(s):

a) Apenas I.
b) Apenas II.
c) Apenas I e III.
d) Apenas II e III.
e) I, II e III.

<details><summary>Ver resposta</summary>

**Resposta: C.**
- Δw = −0,5·(−6) = **+3** → w_novo = 5 + 3 = **8** (II falsa: 2 seria 5 − 3, sinal invertido).
- Δb = −0,5·4 = **−2** → b_novo = −2 − 2 = **−4**.

Regra prática: **gradiente negativo → o parâmetro sobe; gradiente positivo → o parâmetro desce.** Treino rápido no estilo do desafio: w = 9, ∂C/∂w = 10, η = 0,2 → w_novo = 9 − 2 = **7**.

</details>

### Questão M15 (cálculo)

&emsp;Na rede de navegação do robô, um neurônio oculto com ReLU alimenta um único neurônio de saída. O delta de saída é δ_out = 2, o peso da conexão é w_out = −3, o potencial oculto está na região positiva (z_h > 0) e o peso oculto analisado recebe a entrada x_h = 5. Avalie as afirmações:

I. Na região positiva da ReLU, a derivada ∂a_h/∂z_h vale 1.
II. O delta oculto é δ_h = δ_out·w_out·ReLU′(z_h) = −6.
III. O gradiente do bias oculto vale −6, e o gradiente do peso oculto vale −30.
IV. Se o potencial oculto estivesse na região negativa (z_h < 0), todos esses gradientes seriam nulos.

Assinale a alternativa correta.

a) Somente I e II são verdadeiras.
b) Somente II e III são verdadeiras.
c) Somente I, II e III são verdadeiras.
d) Somente III e IV são verdadeiras.
e) Todas as afirmativas são verdadeiras.

<details><summary>Ver resposta</summary>

**Resposta: E.**
- ReLU′(z) = 1 para z > 0 e 0 para z < 0.
- δ_h = 2·(−3)·1 = **−6**.
- ∂C/∂b_h = δ_h = **−6**; ∂C/∂w_h = δ_h·x_h = −6·5 = **−30**.
- Com z_h < 0, ReLU′ = 0 → δ_h = 0 → nada se atualiza nesse neurônio. É o mecanismo dos **neurônios mortos (dying ReLU)**.

É a retropropagação para camadas anteriores: pegar o delta da camada seguinte, multiplicar pelo peso da conexão (somar, se houver vários) e multiplicar pela derivada da ativação do neurônio atual.

</details>

### Questão M16 (cálculo)

&emsp;Um neurônio oculto com ativação **sigmoide** alimenta um único neurônio de saída. O delta de saída é δ_out = 0,5, o peso da conexão é w_out = 4, e a ativação oculta no ponto analisado é a_h = 0,5. Sabendo que σ′(z) = σ(z)·(1 − σ(z)), o delta do neurônio oculto é:

a) 2,0
b) 0,5
c) 0,25
d) −0,5
e) 0,0

<details><summary>Ver resposta</summary>

**Resposta: B.** σ′ = 0,5·(1 − 0,5) = **0,25**, que é o **maior valor possível** da derivada da sigmoide. δ_h = 0,5·4·0,25 = **0,5**. (A) esquece a derivada da ativação (0,5·4 = 2). Como σ′ ≤ 0,25, cada camada sigmoide multiplica o gradiente por no máximo 0,25, e isso explica o **desaparecimento do gradiente** em redes profundas com sigmoide. Para treinar a versão do desafio: δ_out = 8, w_out = −3, f′ = 1 → δ_h = **−24**.

</details>

## 4.3 Atenção e embeddings (Transformers)

### Questão M17

&emsp;No mecanismo de self-attention, considere três tokens com embeddings de dimensão d = 2, e Q = K = V = E:

| Token | Vetor |
|---|---|
| trem | (1, 0) |
| atraso | (0, 1) |
| plataforma | (1, 1) |

&emsp;Usando Attention(Q, K, V) = softmax(QKᵀ / √d_k)·V, √2 ≈ 1,41, e^0,71 ≈ 2,03 e e^0 = 1, os pesos de atenção da linha do token "trem" (sobre trem, atraso e plataforma) são aproximadamente:

a) (0,33; 0,33; 0,33)
b) (0,50; 0,00; 0,50)
c) (0,40; 0,20; 0,40)
d) (0,20; 0,40; 0,40)
e) (1,00; 0,00; 1,00)

<details><summary>Ver resposta</summary>

**Resposta: C.**
- Produtos escalares de "trem" (1, 0): com trem = 1; com atraso = 0; com plataforma = 1.
- Divisão por √2: (0,71; 0; 0,71).
- Exponenciais: (2,03; 1; 2,03), soma = 5,06.
- Softmax: 2,03 / 5,06 ≈ **0,40**; 1 / 5,06 ≈ **0,20**; 0,40.

(E) são os escores antes da softmax (não somam 1). (B) zera o "atraso", mas e^0 = 1, não 0: a softmax nunca dá peso exatamente zero (só o mascaramento com −∞ faz isso).

</details>

### Questão M18

&emsp;Sobre a fórmula softmax(QKᵀ / √d_k)·V, avalie as afirmações:

I. A divisão por √d_k evita que, em dimensões altas, os produtos escalares fiquem muito grandes e empurrem a softmax para regiões saturadas, com gradientes muito pequenos.
II. Para uma sequência de N tokens, a matriz de atenção tem dimensão N × N, e por isso o custo cresce com o quadrado do comprimento do contexto.
III. A multiplicação final por V produz embeddings contextualizados, em que cada vetor é uma média ponderada dos vetores de todos os tokens.
IV. Em modelos que geram texto, como o GPT, posições futuras recebem peso 1 antes da softmax, para que o modelo preste mais atenção a elas.

Assinale a alternativa correta.

a) Somente I e II são verdadeiras.
b) Somente II e IV são verdadeiras.
c) Somente I, II e III são verdadeiras.
d) Somente III e IV são verdadeiras.
e) Todas as afirmativas são verdadeiras.

<details><summary>Ver resposta</summary>

**Resposta: C.** IV é falsa: no **mascaramento causal**, as posições futuras recebem **−∞** antes da softmax, o que **zera** seus pesos; o modelo não pode olhar para o futuro.

</details>

### Questão M19

&emsp;Na codificação posicional senoidal com dimensão d = 4, θ = pos / 10000^(2i/d), PE(pos, 2i) = sen(θ) e PE(pos, 2i+1) = cos(θ). Para a posição pos = 2, os valores de θ para i = 0 e i = 1 são, respectivamente:

a) 2 e 2
b) 2 e 0,02
c) 0,02 e 2
d) 2 e 0,2
e) 0 e 2

<details><summary>Ver resposta</summary>

**Resposta: B.** i = 0: θ = 2 / 10000⁰ = **2** (frequência alta, varia rápido). i = 1: θ = 2 / 10000^(2/4) = 2 / 100 = **0,02** (frequência baixa, varia devagar). O vetor posicional é (sen 2, cos 2, sen 0,02, cos 0,02) ≈ (0,91; −0,42; 0,02; 1,00), e ele é **somado** ao embedding. Como os ponteiros de um relógio: as dimensões rápidas distinguem posições vizinhas e as lentas distinguem posições distantes.

</details>

### Questão M20

&emsp;Sobre embeddings e a motivação do Transformer, assinale a alternativa correta:

a) No one-hot encoding, palavras de significado parecido ficam mais próximas umas das outras.
b) O embedding inicial (tabela de consulta) já resolve palavras polissêmicas como "manga", pois cada sentido recebe um vetor diferente.
c) O Transformer mantém a recorrência das LSTMs, mas acrescenta atenção para paralelizar o processamento.
d) Os embeddings são vetores densos que aproximam palavras de significado semelhante, e o mecanismo de atenção ajusta esses vetores de acordo com o contexto da frase.
e) Os eixos dos embeddings de modelos reais são definidos manualmente, como "doce ↔ salgado".

<details><summary>Ver resposta</summary>

**Resposta: D.** (A) No one-hot, todos os vetores são ortogonais e equidistantes. (B) O embedding inicial é estático: a mesma palavra sempre recebe o mesmo vetor; é a atenção que contextualiza. (C) O Transformer **elimina** a recorrência. (E) Os eixos são **aprendidos** e nem sempre têm interpretação humana.

</details>

---


# 5. Computação

## 5.1 Robótica (Fabi)

### Questão C1

&emsp;Em um robô de serviço desenvolvido em ROS 2, três situações precisam ser implementadas:

1. Um LiDAR envia leituras de distância 10 vezes por segundo, e três nós diferentes precisam dessas leituras.
2. Um nó precisa perguntar ao nó de localização qual é a posição atual do robô e aguardar a resposta, que chega rapidamente.
3. O passageiro pede ao robô que o leve até o banheiro; a tarefa leva vários minutos, precisa informar o progresso e pode ser cancelada.

&emsp;Os mecanismos de comunicação mais adequados para 1, 2 e 3 são, respectivamente:

a) Service, Topic e Action.
b) Topic, Service e Action.
c) Action, Service e Topic.
d) Topic, Action e Service.
e) Service, Action e Topic.

<details><summary>Ver resposta</summary>

**Resposta: B.** **Topic**: publicação/assinatura contínua, vários subscribers. **Service**: solicitação e resposta, para operações rápidas. **Action**: tarefas demoradas, com feedback e possibilidade de cancelamento. A troca de mensagens entre nós é feita pelo **DDS**, que oferece configurações de **QoS**.

</details>

### Questão C2

&emsp;Sobre SLAM, AMCL e Nav2, avalie as afirmações:

I. O SLAM é indicado quando o robô entra em um ambiente ainda não mapeado, pois constrói o mapa e estima a localização simultaneamente.
II. O AMCL estima a posição do robô em um mapa que já existe.
III. No Nav2, o Controller calcula a rota até o destino a partir do mapa, enquanto o Planner transforma essa rota em velocidades para os motores.
IV. No Nav2, o Navigator coordena o processo: recebe o objetivo, aciona Planner e Controller, acompanha o progresso e trata falhas, cancelamentos e recuperação.

Assinale a alternativa correta.

a) Somente I e II são verdadeiras.
b) Somente I, II e IV são verdadeiras.
c) Somente II e III são verdadeiras.
d) Somente III e IV são verdadeiras.
e) Todas as afirmativas são verdadeiras.

<details><summary>Ver resposta</summary>

**Resposta: B.** III inverte os papéis: o **Planner** calcula o caminho; o **Controller** transforma o caminho em movimento (velocidades).

</details>

### Questão C3

&emsp;Um drone de inspeção representa sua orientação com ângulos de Euler na convenção ZYX. Durante uma manobra, o pitch chega a +90°, e o sistema passa a não conseguir distinguir rotações de roll e de yaw. Sobre essa situação, assinale a alternativa correta:

a) Trata-se de deriva (drift) do giroscópio, corrigida com a calibração dos encoders.
b) Trata-se de gimbal lock: os eixos associados a roll e yaw ficam alinhados e perde-se a independência entre essas rotações; matrizes de rotação ou quaternions contornam essa singularidade.
c) Trata-se de uma restrição não holonômica, que impede o deslocamento lateral do drone.
d) Trata-se de um problema de escala da odometria visual monocular, resolvido com uma câmera estéreo.
e) O problema não ocorre em 3D, pois a pose em 3D tem apenas três parâmetros: x, y e θ.

<details><summary>Ver resposta</summary>

**Resposta: B.** **Gimbal lock** em pitch ±90° (ZYX). Alternativas: matriz de rotação 3 × 3 ou quaternion (q_x, q_y, q_z, q_w). (E) Errada: (x, y, θ) é a pose em **2D**.

</details>

### Questão C4

&emsp;Um robô diferencial estima sua pose apenas por encoders e giroscópio. Depois de 20 minutos circulando em um corredor, sua posição estimada está 1,5 m deslocada da real. Ao reconhecer um marcador AprilTag de posição conhecida, o sistema de localização corrige a estimativa. Sobre essa situação, assinale a alternativa correta:

a) O referencial `map` é o que acumula deriva e nunca recebe correções, enquanto `odom` é corrigido pelos landmarks.
b) O erro vem só do acelerômetro, já que encoders medem diretamente a posição global do robô.
c) O referencial `odom` é local e contínuo e pode derivar (raio incorreto da roda, escorregamento, viés do giroscópio); o referencial `map` é global e pode receber correções de localização, como a vinda do landmark.
d) O robô diferencial pode corrigir o erro deslocando-se lateralmente, pois não tem restrição não holonômica.
e) O landmark é uma representação topológica, pois armazena lugares como nós e conexões como arestas.

<details><summary>Ver resposta</summary>

**Resposta: C.** Encoders medem a **rotação das rodas**, não a posição global (B errada). Erro acumulado = **deriva**. `base_link` é o referencial do próprio robô. (D) Errada: o robô diferencial **tem** restrição não holonômica (o omnidirecional com rodas mecanum é que se desloca lateralmente). (E) Errada: landmarks são uma representação **geométrica**.

</details>

### Questão C5

&emsp;Em um grid de ocupação, uma célula livre está a 6 unidades na horizontal e 8 unidades na vertical do obstáculo mais próximo. O par (distância L1, distância L2) dessa célula é:

a) (10, 14)
b) (14, 10)
c) (14, 14)
d) (48, 10)
e) (7, 5)

<details><summary>Ver resposta</summary>

**Resposta: B.** L1 (Manhattan) = 6 + 8 = **14**. L2 (Euclidiana) = √(36 + 64) = √100 = **10**. A L2 nunca é maior que a L1. Na simulação da aula, a L1 achou 26,0 m e a L2 achou 20,7 m, porque a L2 permite diagonais.

</details>

### Questão C6

&emsp;Um robô de hospital precisa: (1) decidir em qual ala e andar deve ir, entre dezenas de prédios; (2) atravessar um corredor sem bater em macas; (3) saber que uma área livre do mapa é uma sala de isolamento onde não pode entrar. Os tipos de mapa que atendem melhor a 1, 2 e 3 são, respectivamente:

a) Geométrico, topológico e semântico.
b) Topológico, geométrico e semântico.
c) Semântico, topológico e geométrico.
d) Topológico, semântico e geométrico.
e) OctoMap, nuvem de pontos e occupancy grid.

<details><summary>Ver resposta</summary>

**Resposta: B.** **Topológico**: lugares como nós e conexões como arestas, compacto e bom para planejamento global. **Geométrico** (ex.: occupancy grid): posições, distâncias e ocupação, para desviar de obstáculos. **Semântico**: o significado das regiões. A combinação dos três é um **mapa híbrido**. O mapa semântico não substitui a geometria.

</details>

### Questão C7

&emsp;Sobre representações tridimensionais do ambiente, avalie as afirmações:

I. Uma nuvem de pontos informa automaticamente quais regiões estão livres ou desconhecidas, pois representa todo o espaço vazio entre os pontos.
II. O mapa 2,5D armazena a altura do terreno em cada posição (x, y), mas não representa o espaço tridimensional completo.
III. A Octree divide um volume em oito partes e subdivide apenas as regiões que exigem mais resolução; o OctoMap usa essa estrutura e mantém uma ocupação probabilística, atualizada conforme chegam novas medições.

É correto o que se afirma em:

a) I, apenas.
b) II, apenas.
c) I e III, apenas.
d) II e III, apenas.
e) I, II e III.

<details><summary>Ver resposta</summary>

**Resposta: D.** I é falsa: a nuvem de pontos registra **amostras geométricas** e **não** informa automaticamente o que é livre ou desconhecido; quem organiza o espaço em estados (livre, ocupado, desconhecido) é o occupancy grid.

</details>

### Questão C8

&emsp;Durante a execução do A*, a lista aberta contém os nós abaixo, com o custo acumulado g(n) e a heurística h(n):

| Nó | g(n) | h(n) |
|---|---:|---:|
| P | 4 | 9 |
| Q | 7 | 4 |
| R | 2 | 12 |
| S | 9 | 3 |

&emsp;Qual nó o A* expande primeiro, e qual nó uma busca gulosa (*greedy best-first*) expandiria primeiro?

a) A*: R; gulosa: S.
b) A*: Q; gulosa: S.
c) A*: S; gulosa: S.
d) A*: Q; gulosa: R.
e) A*: P; gulosa: Q.

<details><summary>Ver resposta</summary>

**Resposta: B.** f = g + h: P = 4 + 9 = 13; **Q = 7 + 4 = 11**; R = 2 + 12 = 14; S = 9 + 3 = 12. O A* expande o menor f: **Q**. A busca gulosa olha só h: S (3) < Q (4) < P (9) < R (12), então expande **S**. O Dijkstra olharia só g e escolheria **R** (g = 2). Cuidado com a pegadinha: S parece o melhor porque está "quase chegando", mas já gastou muito para chegar até ali.

</details>

### Questão C9

&emsp;Sobre heurísticas e algoritmos de busca, avalie as asserções e a relação proposta entre elas:

I. Em um grid em que o robô se move apenas na horizontal e na vertical, com custo 1 por célula, a distância Euclidiana até o objetivo é uma heurística admissível para o A*

PORQUE

II. uma heurística é admissível quando nunca superestima o custo real mínimo que falta para chegar ao destino, e a distância em linha reta nunca é maior que o menor caminho feito só com movimentos horizontais e verticais.

a) As asserções I e II são proposições verdadeiras, e a II é uma justificativa correta da I.
b) As asserções I e II são proposições verdadeiras, mas a II não é uma justificativa correta da I.
c) A asserção I é uma proposição verdadeira, e a II é uma proposição falsa.
d) A asserção I é uma proposição falsa, e a II é uma proposição verdadeira.
e) As asserções I e II são proposições falsas.

<details><summary>Ver resposta</summary>

**Resposta: A.** L2 ≤ L1 sempre, e o custo real mínimo nesse grid é pelo menos a L1. Logo, a L2 nunca superestima: é admissível. Uma heurística admissível permite ao A* encontrar a solução ótima. A heurística no objetivo vale zero.

</details>

### Questão C10

&emsp;Um robô de estação navega com um mapa incompleto. No meio do percurso, o sensor detecta uma parede que não estava no mapa. Sobre o uso do D* Lite nessa situação, assinale a alternativa correta:

a) O D* Lite descarta toda a busca anterior e recalcula o caminho do zero, como o A* repetido.
b) O D* Lite calcula os custos da posição atual do robô até o objetivo, por isso precisa refazer tudo quando o robô se move.
c) Após a atualização dos custos afetados, as células em que g(u) ≠ rhs(u) ficam inconsistentes e entram em uma fila de prioridade para reavaliação; só o necessário é recalculado, e a correção se propaga até o robô.
d) O D* Lite é sempre mais rápido que o A*, independentemente de quanto o mapa muda ou de quantas vezes o objetivo muda.
e) O D* Lite é o planejador global padrão do Nav2.

<details><summary>Ver resposta</summary>

**Resposta: C.** rhs(u) = mín sobre os vizinhos v de [c(u, v) + g(v)]. g = rhs → consistente. (B) Errada: no D* Lite, a busca começa **pelo objetivo**, o que permite reaproveitar valores quando o robô se move. (D) Errada: se o objetivo muda com frequência ou as mudanças são grandes, o A* pode ser melhor. (E) Errada: o Nav2 **não usa D*** como padrão; replaneja periodicamente do zero.

</details>

### Questão C11

&emsp;Um braço robótico tem 4 juntas, e cada ângulo de junta é discretizado em 50 valores. Já um robô móvel em um mapa de 20 m × 20 m é representado por um grid de células de 0,5 m. O número de estados do braço e o número de células do robô móvel são, respectivamente:

a) 200 e 80
b) 2.500 e 1.600
c) 6.250.000 e 1.600
d) 6.250.000 e 800
e) 312.500.000 e 400

<details><summary>Ver resposta</summary>

**Resposta: C.** Braço: 50⁴ = 6.250.000 combinações (o total é o **produto** das divisões em cada eixo). Robô móvel: (20 / 0,5)² = 40 × 40 = 1.600 células. É a **maldição da dimensionalidade**: grids ficam inviáveis com muitos graus de liberdade, e por isso surgem os planejadores por amostragem (PRM e RRT).

</details>

### Questão C12

&emsp;Sobre PRM e RRT, avalie as afirmações:

I. O PRM constrói um roadmap em forma de grafo, que pode ser reaproveitado em várias consultas no mesmo ambiente; para cada consulta, conectam-se início e objetivo ao grafo e executa-se Dijkstra ou A*.
II. O PRM é probabilisticamente completo: existe um número fixo de amostras que sempre garante encontrar o caminho, se ele existir.
III. O RRT constrói uma árvore que cresce a partir da posição inicial, avançando do nó mais próximo (q_near) em direção a uma amostra aleatória (q_rand); o RRT tradicional encontra um caminho viável, mas não necessariamente ótimo.
IV. Em duas salas ligadas por uma porta muito estreita, poucas amostras na passagem podem deixar o grafo do PRM dividido em componentes desconectadas.

Assinale a alternativa correta.

a) Somente I e II são verdadeiras.
b) Somente I, III e IV são verdadeiras.
c) Somente II e III são verdadeiras.
d) Somente III e IV são verdadeiras.
e) Todas as afirmativas são verdadeiras.

<details><summary>Ver resposta</summary>

**Resposta: B.** II é falsa: completude probabilística significa que a probabilidade de encontrar o caminho **tende a 1** conforme as amostras aumentam; **não** existe um número fixo que sempre garanta. O **RRT\*** é a variante que converge para o ótimo.

</details>

## 5.2 Grafos (Murilo)

### Questão C13

&emsp;Considere o grafo direcionado e ponderado abaixo, em que se deseja o custo do caminho mínimo de A para cada vértice com o algoritmo de Dijkstra:

| Aresta | Peso | Aresta | Peso |
|---|---:|---|---:|
| A → B | 4 | C → D | 5 |
| A → C | 1 | C → E | 8 |
| B → D | 1 | D → E | 3 |
| C → B | 2 | D → F | 6 |
| | | E → F | 1 |

&emsp;Considere que −1 representa custo "infinito". A estimativa de custo **após duas iterações** (dois vértices retirados da fila) é:

a) A: 0, B: 4, C: 1, D: −1, E: −1, F: −1
b) A: 0, B: 3, C: 1, D: 6, E: 9, F: −1
c) A: 0, B: 3, C: 1, D: 4, E: 9, F: −1
d) A: 0, B: 3, C: 1, D: 4, E: 7, F: 8
e) A: 0, B: 4, C: 1, D: 5, E: 8, F: −1

<details><summary>Ver resposta</summary>

**Resposta: B.**
- **Iteração 1** (retira A, custo 0): relaxa A → B = 4 e A → C = 1. Estado: B 4, C 1.
- **Iteração 2** (retira C, menor custo aberto = 1): relaxa C → B: 1 + 2 = 3 < 4 → B = 3; C → D: 1 + 5 = 6; C → E: 1 + 8 = 9. Estado: **A 0, B 3, C 1, D 6, E 9, F −1**.
- Continuando: retira B (3) → D = 4; retira D (4) → E = 7, F = 10; retira E (7) → F = 8. Resultado final = alternativa (D).

(A) é o estado após 1 iteração; (C), após 3; (D), o final. Cuidado: na prova de 2025 essa questão (Q16) foi a que você marcou como errada; o segredo é **escolher sempre o vértice aberto de menor custo** e **relaxar só as arestas que saem dele**.

</details>

### Questão C14

&emsp;Considere o grafo não direcionado a seguir, representado por lista de adjacências:

| Vértice | Vizinhos |
|---|---|
| r | s, v |
| s | r, w |
| t | u, w, x |
| u | t, x, y |
| v | r |
| w | s, t, x |
| x | t, u, w, y |
| y | u, x |

&emsp;A partir do vértice r, usando ordem alfabética para desempatar e controle de estados repetidos, as sequências de vértices descobertos pela BFS e pela DFS são, respectivamente:

a) BFS: r, s, v, w, t, x, u, y — DFS: r, s, w, t, u, x, y, v
b) BFS: r, s, w, t, u, x, y, v — DFS: r, s, v, w, t, x, u, y
c) BFS: r, s, v, w, t, x, u, y — DFS: r, s, v, w, t, u, x, y
d) BFS: r, v, s, w, x, t, y, u — DFS: r, v, s, w, x, y, u, t
e) BFS e DFS: r, s, v, w, t, x, u, y

<details><summary>Ver resposta</summary>

**Resposta: A.**
- **BFS (fila, FIFO):** r → descobre s, v. Processa s → w. Processa v → nada novo. Processa w → t, x. Processa t → u. Processa x → y. Ordem: **r, s, v, w, t, x, u, y** (por níveis).
- **DFS (pilha/recursão, LIFO):** r → s → w → t → u → x → y; y não tem vizinhos novos, volta (backtracking) até r, que ainda tem v. Ordem: **r, s, w, t, u, x, y, v**.

Repare que a DFS só visita v no final, por causa do backtracking.

</details>

### Questão C15

&emsp;Sobre BFS, DFS e Dijkstra, assinale a alternativa correta:

a) A BFS encontra o caminho de menor tempo em qualquer grafo, pois sempre explora os vizinhos mais próximos primeiro.
b) A DFS usa fila (FIFO) e, por isso, garante o caminho com menor número de arestas.
c) Em um grafo em que todas as arestas têm o mesmo peso, a BFS encontra o caminho com menor número de arestas, assim como o Dijkstra; com pesos diferentes, a quantidade de arestas não basta e é preciso o Dijkstra.
d) O Dijkstra funciona corretamente com pesos negativos, pois revisa os vértices já fechados quando encontra um caminho mais barato.
e) Na DFS, uma aresta de retorno leva sempre a um vértice ainda não visitado.

<details><summary>Ver resposta</summary>

**Resposta: C.** (A) Só vale para número de arestas, não para tempo ou distância com pesos diferentes. (B) DFS usa **pilha** (LIFO). (D) O Dijkstra **não** aceita pesos negativos, justamente porque não revisa vértices fechados. (E) Isso é a **aresta de árvore**; a **aresta de retorno** liga o vértice atual a um **ancestral** ainda ativo (indica ciclo).

</details>

### Questão C16

&emsp;Uma operadora quer ligar 5 estações (A, B, C, D, E) com fibra óptica pelo menor custo total, sem ciclos. Os custos possíveis são:

| Ligação | Custo | Ligação | Custo |
|---|---:|---|---:|
| A–B | 3 | C–D | 2 |
| A–C | 1 | C–E | 6 |
| B–C | 7 | D–E | 4 |
| B–D | 5 | | |

&emsp;Usando o algoritmo de Prim a partir de A, o custo total da árvore geradora mínima e a ordem das arestas escolhidas são:

a) 10; A–C, C–D, A–B, D–E
b) 10; A–C, A–B, C–D, D–E
c) 12; A–C, C–D, B–D, D–E
d) 13; A–C, A–B, B–D, D–E
e) 8; A–C, C–D, A–B

<details><summary>Ver resposta</summary>

**Resposta: A.** Árvore = {A}. Menor aresta saindo da árvore: A–C (1). Árvore {A, C}: candidatas A–B 3, C–D 2, C–E 6, B–C 7 → C–D (2). Árvore {A, C, D}: A–B 3, D–E 4, B–D 5, C–E 6 → A–B (3). Árvore {A, B, C, D}: D–E 4 → D–E. Total = 1 + 2 + 3 + 4 = **10**, com V − 1 = 4 arestas. (B) tem o custo certo, mas a ordem errada: o Prim escolhe a menor aresta **que expande a árvore atual**, e no segundo passo C–D (2) é menor que A–B (3). (E) deixa E isolado.

</details>

### Questão C17

&emsp;Uma min-heap está armazenada no vetor [4, 7, 6, 9, 8, 10]. Insere-se o número 5. Em seguida, em **outra** min-heap, [1, 3, 2, 7, 4, 5], remove-se o menor elemento. Os vetores finais são, respectivamente:

a) [4, 5, 6, 9, 8, 10, 7] e [2, 3, 5, 7, 4]
b) [4, 7, 5, 9, 8, 10, 6] e [2, 3, 5, 7, 4]
c) [4, 7, 6, 9, 8, 10, 5] e [3, 2, 5, 7, 4]
d) [5, 7, 4, 9, 8, 10, 6] e [2, 3, 4, 7, 5]
e) [4, 7, 5, 9, 8, 10, 6] e [5, 3, 2, 7, 4]

<details><summary>Ver resposta</summary>

**Resposta: B.**
- **Inserção (sift up):** o 5 entra na próxima posição livre (índice 6), cujo pai é o índice 2 (valor 6). 5 < 6 → troca: [4, 7, 5, 9, 8, 10, 6]. Novo pai é o 4 (raiz); 4 < 5 → para.
- **Remoção (sift down):** sai o 1; o último elemento (5) vai para a raiz: [5, 3, 2, 7, 4]. Filhos de 5: 3 e 2 → troca com o **menor filho** (2): [2, 3, 5, 7, 4]. O 5 agora não tem filhos → para.

Dica de índices: filhos de i ficam em 2i + 1 e 2i + 2; o pai de i fica em ⌊(i − 1)/2⌋.

</details>

### Questão C18

&emsp;Sobre representações de grafos e filas de prioridade, avalie as afirmações:

I. A lista de adjacências é a mais indicada para grafos esparsos, pela eficiência em memória, e a matriz de adjacências é adequada a grafos densos.
II. A matriz de adjacências permite verificar se existe aresta entre dois vértices em tempo constante.
III. Em uma min-heap, o valor de cada pai é menor ou igual ao de seus filhos, e a árvore deve ser completa, preenchida da esquerda para a direita.
IV. Uma fila de prioridade sempre remove os elementos na ordem de chegada (FIFO).

Assinale a alternativa correta.

a) Somente I e II são verdadeiras.
b) Somente I, II e III são verdadeiras.
c) Somente II e IV são verdadeiras.
d) Somente III e IV são verdadeiras.
e) Todas as afirmativas são verdadeiras.

<details><summary>Ver resposta</summary>

**Resposta: B.** IV é falsa: a fila de prioridade remove pela **prioridade**, não pela ordem de chegada. I e II aparecem na Q18 de 2025 (alternativas B e C). Espaço: matriz O(V²); lista O(V + E).

</details>

## 5.3 Processamento de linguagem natural (Jeff)

### Questão C19

&emsp;Considere o corpus de quatro documentos já pré-processados:

- D1: robô estação robô
- D2: estação trem
- D3: robô trem trem
- D4: estação passageiro

&emsp;Usando TF como contagem absoluta e IDF(t) = log₂(N / DF(t)), assinale a alternativa correta:

a) TF-IDF(robô, D1) = 1, pois o TF de "robô" em D1 é 1.
b) TF-IDF(estação, D2) = 0, pois "estação" aparece em todos os documentos.
c) TF-IDF(trem, D3) = 2 e TF-IDF(passageiro, D4) = 2.
d) IDF(passageiro) = 0, pois a palavra aparece em apenas um documento.
e) TF-IDF(robô, D1) = 4, pois TF = 2 e IDF = 2.

<details><summary>Ver resposta</summary>

**Resposta: C.**
- robô: DF = 2 → IDF = log₂(4/2) = 1; TF(D1) = 2 → TF-IDF = **2**.
- estação: DF = 3 (D1, D2, D4, **não** está em D3) → IDF = log₂(4/3) ≈ 0,415; não é zero.
- trem: DF = 2 → IDF = 1; TF(D3) = 2 → **2**.
- passageiro: DF = 1 → IDF = log₂(4) = **2**; TF(D4) = 1 → **2**.

IDF = 0 só quando a palavra aparece em **todos** os documentos. Palavra rara = IDF alto.

</details>

### Questão C20

&emsp;Sobre pré-processamento e representações de texto, avalie as afirmações:

I. Em uma tarefa de análise de sentimento, remover "não" como stop word pode inverter o sentido de frases como "não gostei do produto".
II. O stemming procura a forma de dicionário da palavra (lema), enquanto a lematização corta sufixos e pode gerar fragmentos.
III. O Bag of Words não considera a ordem das palavras; bigramas acrescentam um pouco de informação contextual, permitindo distinguir "tomei café, não chá" de "tomei chá, não café".
IV. O BPE começa com caracteres e junta repetidamente o par mais frequente, o que ajuda a representar palavras que não apareceram exatamente daquela forma no treinamento.

Assinale a alternativa correta.

a) Somente I e II são verdadeiras.
b) Somente II e IV são verdadeiras.
c) Somente I, III e IV são verdadeiras.
d) Somente III e IV são verdadeiras.
e) Todas as afirmativas são verdadeiras.

<details><summary>Ver resposta</summary>

**Resposta: C.** II inverte os conceitos: **stemming** corta partes da palavra (estudando → estud); **lematização** busca o lema (estudando → estudar).

</details>

### Questão C21

&emsp;Na frase "bebi café quente agora", com janela de contexto 1, quantos pares (entrada, contexto) o Word2Vec skip-gram gera, e qual alternativa descreve corretamente skip-gram e CBOW?

a) 4 pares; o skip-gram recebe o contexto e prevê a palavra central, e o CBOW faz o contrário.
b) 6 pares; o skip-gram recebe a palavra central e prevê as vizinhas, e o CBOW recebe as palavras do contexto e prevê a palavra central.
c) 8 pares; skip-gram e CBOW são a mesma arquitetura com nomes diferentes.
d) 6 pares; o skip-gram gera um peso para cada palavra em cada documento, como o TF-IDF.
e) 3 pares; o CBOW produz um vetor por documento, e o skip-gram, um vetor por frase.

<details><summary>Ver resposta</summary>

**Resposta: B.** Pares: (bebi, café), (café, bebi), (café, quente), (quente, café), (quente, agora), (agora, quente) = **6**. As palavras das pontas têm um vizinho e as do meio têm dois: 1 + 2 + 2 + 1 = 6. O embedding de cada palavra é sua linha na **W_in** após o treinamento; a pontuação é W_in(i)·W_out(j), e a softmax transforma as pontuações em probabilidades.

</details>

### Questão C22

&emsp;No Word2Vec com duas dimensões, a palavra de entrada "café" tem W_in = (1, 2). As linhas de W_out de três palavras candidatas são: quente = (2, 1), chá = (−1, 1) e bebi = (0, 3). Pela pontuação s = W_in · W_out, a ordem da mais provável para a menos provável, após a softmax, é:

a) quente, bebi, chá
b) bebi, quente, chá
c) chá, quente, bebi
d) quente, chá, bebi
e) As três têm a mesma probabilidade, pois a softmax normaliza os valores.

<details><summary>Ver resposta</summary>

**Resposta: B.** s(quente) = 1·2 + 2·1 = 4; s(chá) = 1·(−1) + 2·1 = 1; s(bebi) = 1·0 + 2·3 = **6**. A softmax é monótona: preserva a ordem das pontuações. Ordem: bebi (6) > quente (4) > chá (1).

</details>

### Questão C23

&emsp;Uma rede Keras para classificar frases tem: Embedding com vocabulário de 50 palavras e dimensão 8; SimpleRNN com 16 unidades; Dense(1) com sigmoide. O total de parâmetros treináveis e o que acontece com esse total se as frases passarem de 10 para 30 palavras são:

a) 817; o total não muda, pois os mesmos pesos são reutilizados em todas as posições da sequência.
b) 817; o total triplica, pois há uma célula por palavra.
c) 674; o total não muda.
d) 1.217; o total triplica.
e) 417; o total não muda.

<details><summary>Ver resposta</summary>

**Resposta: A.**
- Embedding: 50 × 8 = **400**
- SimpleRNN: (d × u) + (u × u) + u = (8 × 16) + (16 × 16) + 16 = 128 + 256 + 16 = **400**
- Dense: 16 + 1 = **17**
- Total: **817**

É a **mesma célula** usada em todas as palavras; o comprimento da frase não altera os parâmetros. Bônus: uma LSTM no lugar da SimpleRNN teria 4 conjuntos de pesos (esquecer, entrada, saída e valor novo): 4 × 400 = 1.600.

</details>

### Questão C24

&emsp;Uma empresa usa uma rede recorrente para classificar avaliações de clientes. Frases como "o atendimento, apesar de todos os atrasos, das filas e da confusão no balcão, não foi ruim" estão sendo mal classificadas, porque a rede perde a informação do "não" e de palavras do início da frase. Sobre essa situação, avalie as afirmações:

I. Uma SimpleRNN tem dificuldade de preservar informações quando a sequência é longa, pois depende de um único estado atualizado a cada palavra.
II. Na LSTM, a porta de esquecimento com valores próximos de 1 mantém a informação no cell state (c), permitindo carregar dependências de longo prazo.
III. Na GRU, segundo a convenção do material, a porta de atualização próxima de 1 mantém o estado anterior, e a porta de reinício próxima de 0 ignora o passado ao calcular o valor novo.
IV. A GRU tem menos componentes que a LSTM e, por isso, sempre aprende mais rápido e com melhores resultados.

Assinale a alternativa correta.

a) Somente I e II são verdadeiras.
b) Somente I, II e III são verdadeiras.
c) Somente II e IV são verdadeiras.
d) Somente III e IV são verdadeiras.
e) Todas as afirmativas são verdadeiras.

<details><summary>Ver resposta</summary>

**Resposta: B.** IV é falsa: o material diz explicitamente que ter menos componentes **não significa necessariamente** aprender mais rápido ou ter melhores resultados. Lembre as fórmulas da LSTM: c = esquecer × c_anterior + entrada × valor novo; h = saída × tanh(c). As portas usam sigmoide (recurrent_activation) e o valor novo usa tanh (activation).

</details>

### Questão C25

&emsp;Em uma camada LSTM do Keras que processa frases de 13 palavras, com 32 unidades, a equipe precisa (1) empilhar uma segunda LSTM depois dela e (2) passar os estados finais h e c para o decoder de um Seq2Seq. As configurações necessárias são, respectivamente:

a) return_sequences=False e return_state=False.
b) return_sequences=True (saída com forma (None, 13, 32)) e return_state=True.
c) return_state=True e return_sequences=True (saída com forma (None, 32)).
d) stateful=True e return_sequences=False.
e) return_sequences=False (saída com forma (None, 13, 32)) e stateful=True.

<details><summary>Ver resposta</summary>

**Resposta: B.** Para alimentar outra camada recorrente, é preciso a **sequência completa** de estados h: return_sequences=True → (None, 13, 32). Para entregar os estados finais h e c ao decoder: return_state=True. O `stateful` serve para manter estados **entre lotes**, outra coisa.

</details>

### Questão C26

&emsp;Em um modelo Seq2Seq de tradução sem atenção, o encoder é uma LSTM com 64 unidades que lê frases de até 30 palavras. Sobre esse modelo e o mecanismo de atenção, assinale a alternativa correta:

a) O decoder recebe os 30 estados do encoder, um por palavra, e escolhe em qual prestar atenção.
b) O encoder entrega ao decoder apenas os estados finais h e c (128 números no total) para representar a frase inteira, o que é um gargalo; com atenção, o decoder pode consultar os estados do encoder de todas as palavras a cada passo.
c) O decoder começa com estados zerados e recebe a frase em português palavra por palavra.
d) O token `<pad>` indica que a tradução terminou.
e) A tradução é feita substituindo cada palavra pela correspondente na mesma posição, por isso a entrada e a saída precisam ter o mesmo tamanho.

<details><summary>Ver resposta</summary>

**Resposta: B.** 64 de h + 64 de c = 128 números. (C) O decoder começa com h e c **do encoder** e recebe a palavra anterior **em inglês** (no primeiro passo, `<ini>`). (D) `<pad>` é preenchimento; `<fim>` indica o término. (E) Seq2Seq existe justamente porque a tradução não é posicional ("café quente" → "hot coffee").

</details>

### Questão C27

&emsp;Um modelo GPT calcula, para o próximo token, as probabilidades: sol 0,45; frio 0,30; calor 0,15; chuva 0,10. Sobre as estratégias de decoding, assinale a alternativa correta:

a) Com temperatura baixa (T < 1), o modelo passa a se comportar exatamente como o greedy decoding.
b) Com greedy decoding, o modelo sorteia o próximo token de acordo com as probabilidades.
c) Com temperatura alta (T > 1), a probabilidade fica mais distribuída entre os tokens e as respostas ficam mais variadas; a temperatura não altera o conhecimento do modelo, só a forma de escolher os tokens.
d) Com random sampling, "chuva" nunca pode ser escolhido, pois tem a menor probabilidade.
e) Com T = 1, a distribuição é concentrada no token mais provável.

<details><summary>Ver resposta</summary>

**Resposta: C.** (A) Temperatura baixa **concentra** a probabilidade, mas o modelo **ainda sorteia**; não é o mesmo que greedy. (B) Isso é o random sampling; o greedy sempre pega "sol". (D) No random sampling, "chuva" tem 10% de chance. (E) T = 1 mantém a distribuição original.

</details>

### Questão C28

&emsp;Sobre a arquitetura do Transformer e do GPT, avalie as afirmações:

I. O GPT é um Transformer decoder-only, treinado no pretraining para prever o próximo token, com o erro medido pela cross-entropy loss e os pesos ajustados por backpropagation.
II. A máscara causal impede que um token acesse posições futuras; sem ela, o modelo "colaria" a resposta durante o treinamento.
III. No bloco do Transformer, a atenção processa individualmente cada token, enquanto a rede feedforward permite que os tokens troquem informações entre si.
IV. As conexões residuais somam a entrada ao resultado da camada (saída = entrada + transformação), preservando informações e facilitando o treinamento de redes profundas.

Assinale a alternativa correta.

a) Somente I e II são verdadeiras.
b) Somente I, II e IV são verdadeiras.
c) Somente II e III são verdadeiras.
d) Somente III e IV são verdadeiras.
e) Todas as afirmativas são verdadeiras.

<details><summary>Ver resposta</summary>

**Resposta: B.** III inverte os papéis: a **atenção** permite que os tokens troquem informações; a **feedforward** processa cada token individualmente. Ordem do bloco: LayerNorm → Multi-Head Attention → residual → LayerNorm → Feedforward → residual.

</details>

### Questão C29

&emsp;Uma transportadora quer ir de Manaus a São Paulo usando busca gulosa, escolhendo sempre o vizinho com a menor estimativa de distância até o destino. As conexões e as estimativas são:

| Cidade | Vizinhos | Estimativa até SP (km) |
|---|---|---:|
| Manaus | Porto Velho, Belém | 2.700 |
| Porto Velho | Manaus, Cuiabá, Palmas | 2.450 |
| Belém | Manaus, Palmas | 2.460 |
| Palmas | Porto Velho, Belém, Goiânia | 1.500 |
| Cuiabá | Porto Velho, Goiânia | 1.320 |
| Goiânia | Palmas, Cuiabá, São Paulo | 810 |
| São Paulo | Goiânia | 0 |

&emsp;O caminho encontrado é:

a) Manaus → Belém → Palmas → Goiânia → São Paulo
b) Manaus → Porto Velho → Palmas → Goiânia → São Paulo
c) Manaus → Porto Velho → Cuiabá → Goiânia → São Paulo
d) Manaus → Porto Velho → Cuiabá → Goiânia → Palmas → São Paulo
e) Manaus → Belém → Palmas → Porto Velho → Cuiabá → Goiânia → São Paulo

<details><summary>Ver resposta</summary>

**Resposta: C.** Manaus: Porto Velho (2.450) < Belém (2.460) → Porto Velho. Porto Velho: Cuiabá (1.320) < Palmas (1.500) → Cuiabá. Cuiabá: Goiânia (810) → Goiânia. Goiânia: São Paulo (0). A busca gulosa olha **só a estimativa (h)**, ignorando o custo real das estradas; por isso o caminho pode não ser o mais curto. O A* usaria f = g + h.

</details>

---

# 6. Discursivas

### Discursiva 1 — RNN passo a passo

&emsp;Uma empresa de saneamento usa uma RNN com um único neurônio para prever o consumo do próximo mês. A cada mês, o neurônio recebe o consumo x_t e o estado anterior h_(t−1), e calcula h_t = ReLU(w1·x_t + w2·h_(t−1) + b1). A previsão é y_t = w3·h_t + b2. O estado inicial é h0 = 0.

- w1 = 0,5 (entrada → neurônio)
- w2 = 1,0 (estado anterior → neurônio)
- b1 = −1,0
- w3 = 2,0 (estado → previsão)
- b2 = 0

&emsp;Histórico do cliente: mês 1 = 4 m³; mês 2 = 6 m³; mês 3 = 2 m³.

a) Calcule h1, h2 e h3, mostrando os passos.
b) Qual é a previsão para o mês 4?
c) Explique por que a RNN usa os **mesmos** pesos em todos os meses e o que muda de um passo para o outro.

<details><summary>Ver resposta</summary>

a)
- h1 = ReLU(0,5·4 + 1,0·0 − 1) = ReLU(1) = **1**
- h2 = ReLU(0,5·6 + 1,0·1 − 1) = ReLU(3) = **3**
- h3 = ReLU(0,5·2 + 1,0·3 − 1) = ReLU(3) = **3**

b) y = w3·h3 + b2 = 2·3 + 0 = **6 m³**

c) É a **mesma célula** aplicada a cada passo; os pesos são o que a rede aprendeu no treinamento e não mudam durante a leitura. O que muda a cada passo é a **entrada** e o **estado** (h), que carrega a informação dos meses anteriores. É por isso que o número de parâmetros não depende do tamanho da sequência.

**Para conferir a discursiva de 2025** (w1 = 0,5; w2 = 2,0; b1 = 5; w3 = 0,1; consumos 5, 10, 15): h1 = 0,5·5 + 0 + 5 = 7,5; h2 = 0,5·10 + 2·7,5 + 5 = 25; h3 = 0,5·15 + 2·25 + 5 = 62,5; previsão = 0,1·62,5 = **6,25 m³**.

</details>

### Discursiva 2 — Matriz de adjacências, BFS e DFS

&emsp;Use o grafo não direcionado da Questão C14 (vértices r, s, t, u, v, w, x, y).

a) Monte a matriz de adjacências (ordem alfabética nas linhas e colunas).
b) Mostre a sequência de vértices descobertos por uma DFS com controle de estados repetidos, a partir de r, usando a ordem alfabética para desempatar. Mostre o estado da pilha (ou das chamadas recursivas) em cada passo.
c) Repita para a BFS, mostrando o estado da fila.

<details><summary>Ver resposta</summary>

a)

| | r | s | t | u | v | w | x | y |
|---|---|---|---|---|---|---|---|---|
| **r** | 0 | 1 | 0 | 0 | 1 | 0 | 0 | 0 |
| **s** | 1 | 0 | 0 | 0 | 0 | 1 | 0 | 0 |
| **t** | 0 | 0 | 0 | 1 | 0 | 1 | 1 | 0 |
| **u** | 0 | 0 | 1 | 0 | 0 | 0 | 1 | 1 |
| **v** | 1 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| **w** | 0 | 1 | 1 | 0 | 0 | 0 | 1 | 0 |
| **x** | 0 | 0 | 1 | 1 | 0 | 1 | 0 | 1 |
| **y** | 0 | 0 | 0 | 1 | 0 | 0 | 1 | 0 |

A matriz de um grafo não direcionado é **simétrica**.

b) DFS (pilha de chamadas):
1. visitar(r) → pilha [r]
2. vizinho s → [r, s]
3. vizinho w → [r, s, w]
4. vizinho t → [r, s, w, t]
5. vizinho u → [r, s, w, t, u]
6. vizinho x → [r, s, w, t, u, x]
7. vizinho y → [r, s, w, t, u, x, y]
8. y sem vizinhos novos → backtracking até r → vizinho v → [r, v]

Sequência: **r, s, w, t, u, x, y, v**

c) BFS (fila):
1. fila [r] → retira r, descobre s, v → [s, v]
2. retira s, descobre w → [v, w]
3. retira v → [w]
4. retira w, descobre t, x → [t, x]
5. retira t, descobre u → [x, u]
6. retira x, descobre y → [u, y]
7. retira u, retira y → []

Sequência: **r, s, v, w, t, x, u, y**

</details>

### Discursiva 3 — Dijkstra completo

&emsp;Usando o grafo da Questão C13, execute o Dijkstra a partir de A até o fim. Monte uma tabela com, em cada iteração, o vértice retirado da fila, o vetor de distâncias e o vetor de antecessores. No final, indique o caminho mínimo de A até F.

<details><summary>Ver resposta</summary>

| Iteração | Retirado | A | B | C | D | E | F |
|---|---|---|---|---|---|---|---|
| 0 | — | 0 | ∞ | ∞ | ∞ | ∞ | ∞ |
| 1 | A | 0 | 4 (A) | 1 (A) | ∞ | ∞ | ∞ |
| 2 | C | 0 | 3 (C) | 1 (A) | 6 (C) | 9 (C) | ∞ |
| 3 | B | 0 | 3 (C) | 1 (A) | 4 (B) | 9 (C) | ∞ |
| 4 | D | 0 | 3 (C) | 1 (A) | 4 (B) | 7 (D) | 10 (D) |
| 5 | E | 0 | 3 (C) | 1 (A) | 4 (B) | 7 (D) | 8 (E) |
| 6 | F | 0 | 3 (C) | 1 (A) | 4 (B) | 7 (D) | 8 (E) |

Seguindo os antecessores de trás para frente: F ← E ← D ← B ← C ← A. Caminho mínimo: **A → C → B → D → E → F**, custo **8**.

</details>

### Discursiva 4 — Self-attention à mão

&emsp;Usando os vetores da Questão M17 (trem (1, 0), atraso (0, 1), plataforma (1, 1)), com Q = K = V = E:

a) Calcule a matriz QKᵀ (3 × 3).
b) Divida por √2 e aplique a softmax na linha do token "plataforma" (use e^0,71 ≈ 2,03 e e^1,41 ≈ 4,10).
c) Calcule o embedding contextualizado de "plataforma" e explique o que mudou.

<details><summary>Ver resposta</summary>

a)

| | trem | atraso | plataforma |
|---|---|---|---|
| **trem** | 1 | 0 | 1 |
| **atraso** | 0 | 1 | 1 |
| **plataforma** | 1 | 1 | 2 |

b) Linha de "plataforma" ÷ √2: (0,71; 0,71; 1,41). Exponenciais: (2,03; 2,03; 4,10), soma = 8,16. Softmax: (0,25; 0,25; **0,50**).

c) Novo vetor = 0,25·(1, 0) + 0,25·(0, 1) + 0,50·(1, 1) = (0,25 + 0,50; 0,25 + 0,50) = **(0,75; 0,75)**. O vetor manteve a direção (1, 1), mas ficou **mais curto**, porque passou a ser uma média ponderada que inclui "trem" e "atraso". Em geral, a atenção aproxima os vetores entre si: cada palavra absorve um pouco do contexto da frase.

</details>

### Discursiva 5 — Backpropagation completo (estilo Desafio 2)

&emsp;Uma rede do robô tem uma entrada x, um neurônio oculto com ReLU e um neurônio de saída **linear**:

- z_h = w1·x + b1, a_h = ReLU(z_h)
- a = w2·a_h + b2
- C = (a − y)²/2

&emsp;Valores: x = 2, w1 = 0,5, b1 = 0, w2 = 3, b2 = −1, alvo y = 4, taxa η = 0,1.

a) Faça o feedforward e calcule o custo.
b) Calcule δ_out, ∂C/∂w2, ∂C/∂b2, δ_h, ∂C/∂w1 e ∂C/∂b1.
c) Atualize os quatro parâmetros com um passo de gradiente descendente.
d) Refaça o feedforward com os novos parâmetros. O custo diminuiu? O que isso diz sobre a taxa de aprendizagem?

<details><summary>Ver resposta</summary>

a) z_h = 0,5·2 + 0 = 1 → a_h = 1. a = 3·1 − 1 = **2**. C = (2 − 4)²/2 = **2**.

b)
- δ_out = a − y = 2 − 4 = **−2**
- ∂C/∂w2 = δ_out·a_h = −2·1 = **−2**; ∂C/∂b2 = δ_out = **−2**
- δ_h = δ_out·w2·ReLU′(z_h) = −2·3·1 = **−6**
- ∂C/∂w1 = δ_h·x = −6·2 = **−12**; ∂C/∂b1 = δ_h = **−6**

c)
- w2 = 3 − 0,1·(−2) = **3,2**
- b2 = −1 − 0,1·(−2) = **−0,8**
- w1 = 0,5 − 0,1·(−12) = **1,7**
- b1 = 0 − 0,1·(−6) = **0,6**

Todos os gradientes são negativos, então todos os parâmetros **sobem** (a saída estava abaixo do alvo).

d) z_h = 1,7·2 + 0,6 = 4 → a_h = 4. a = 3,2·4 − 0,8 = **12**. C = (12 − 4)²/2 = **32**. O custo **aumentou** de 2 para 32: a saída passou do alvo (de 2 para 12, quando o alvo era 4). A direção estava certa, mas o passo foi grande demais. Isso ilustra a afirmação da Questão M11: uma taxa de aprendizagem alta demais causa oscilação ou divergência. Com η = 0,01, a nova saída seria ≈ 2,95 e o custo cairia para ≈ 0,56.

</details>

---

# Gabarito rápido

| Liderança | Negócios | Design | Matemática | Computação |
|---|---|---|---|---|
| L1 B | N1 C | D1 C | M1 C | C1 B · C16 A |
| L2 C | N2 B | D2 C | M2 soma 2 | C2 B · C17 B |
| L3 A | N3 C | D3 B | M3 C | C3 B · C18 B |
| L4 C | N4 B | D4 C | M4 B | C4 C · C19 C |
| L5 B | N5 C | D5 B | M5 soma 3 | C5 B · C20 C |
|  | N6 C | D6 B | M6 A | C6 B · C21 B |
|  | N7 C | D7 B | M7 E | C7 D · C22 B |
|  | N8 B | D8 B | M8 A | C8 B · C23 A |
|  | N9 C | D9 D | M9 E | C9 A · C24 B |
|  | N10 B |  | M10 A | C10 C · C25 B |
|  | N11 B |  | M11 C | C11 C · C26 B |
|  | N12 C |  | M12 soma 5 | C12 B · C27 C |
|  | N13 C |  | M13 A | C13 B · C28 B |
|  | N14 C |  | M14 C | C14 A · C29 C |
|  | N15 B |  | M15 E | C15 C |
|  |  |  | M16 B |  |
|  |  |  | M17 C |  |
|  |  |  | M18 C |  |
|  |  |  | M19 B |  |
|  |  |  | M20 D |  |

---

# Divergências entre 2025 e o conteúdo deste ano

| Tema | Prova de 2025 | Material deste ano | O que fazer |
|---|---|---|---|
| Liderança | Tipos de poder, Lencioni | Igual, mais Challenger, Greer e os 5 Cs | Estudar tudo; formato deve se repetir |
| Negócios: figital e omnichannel | Jornada do cliente, quadrantes phygital | Igual, com Verhoef, Lemon & Verhoef, Batat × Meira, LGPD | Alta chance de repetir |
| Negócios: mercado e inovação | CAGR de AMRs, curva de adoção, abismo | Mercado de robôs (IFR), pre-mortem, Perez, Adner, Christensen, Norman & Verganti | Conteúdo novo: tipos de inovação e ecossistemas |
| Design | Design System, DesignOps, carga cognitiva, acessibilidade | Confiança, takeover, statecharts, eHMI | **Mudou bastante:** priorize o material deste ano |
| Matemática | Gradiente descendente, feedforward, dimensões, softmax na atenção | Desafios 1 e 2: pesos e bias, ativações, Z = WX + B, regra da cadeia, deltas e passos de gradiente descendente; mais atenção e codificação posicional | Treine os cálculos sem calculadora e o formato soma dos desafios |
| Computação: NLP | LSTM, FAISS, BERT | TF-IDF, Word2Vec, RNN/LSTM/GRU, Seq2Seq, Transformer, decoding | FAISS não aparece no material deste ano; TF-IDF e Word2Vec sim |
| Computação: grafos | Dijkstra, BFS/DFS, representação, busca gulosa | Igual, mais Prim, heap e A* | Treine a execução passo a passo |
| Computação: robótica | Não caiu | ROS 2, SLAM/AMCL, Nav2, pose, odometria, mapas, D* Lite, PRM/RRT | **Conteúdo novo:** deve aparecer na prova |
