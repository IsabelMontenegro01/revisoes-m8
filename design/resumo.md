# Estudo: Robôs em Espaços Públicos — Confiança, Takeover e eHMI (semanas 2, 4 e7)

## 1. Introdução

&emsp;Este estudo trata de um robô de serviço autônomo, com IA generativa, que atende passageiros em estações da CPTM. Reúne três temas encadeados: **por que confiamos (ou não) em robôs** (do Golem aos androides), **o que acontece quando o robô chega ao limite** (herança de interface, feedback sensorial e takeover) e **como um robô sem rosto comunica suas intenções** no espaço público (eHMI, pontos de contato e statecharts).

### Ideia central

&emsp;O robô vai falhar em público, e o projeto deve preparar isso: **confiança calibrada** (nem de menos, nem de mais), **um humano capaz de assumir** (takeover) e **sinais claros e acessíveis** que mostrem ao passageiro o que o robô está fazendo.

## 2. Do Golem aos androides: por que confiamos em robôs

&emsp;Projetar máquinas "à nossa imagem" desperta reações antigas, e cada uma muda o quanto confiamos no robô.

| Reação | Ideia | Exemplos |
|---|---|---|
| **Encanto** | Quando a máquina imita a vida, nos apegamos a ela | No século XVIII, o pato de Vaucanson (parecia comer e digerir), o Escritor de Jaquet-Droz e o Turco (1770, que "jogava" xadrez com um humano escondido). Hoje, assistentes de IA que conversam e consolam |
| **Ameaça** | Quando age por conta própria, tememos perder o controle | O Golem de Praga, que obedece ao pé da letra e foge ao controle; a peça *R.U.R.* (Čapek, 1920), que criou a palavra "robô" (de *robota*, trabalho forçado) |
| **Medo** | Quando fica quase humano, sentimos repulsa | **Vale da estranheza** (Mori, 1970): a afinidade cresce com a semelhança, até que o "quase perfeito" vira repulsa. Movimento aprofunda o vale. Conselho de Mori: mirar no primeiro pico, não na semelhança total |
| **Confiança** | Cada reação altera o quanto confiamos | Estudo da Georgia Tech (2016): 37 de 42 participantes seguiram um robô-guia que já tinha errado, ignorando as saídas sinalizadas numa emergência |
| **Matéria** | O robô é um objeto material, com dados e cadeia por trás | Crawford e Joler (*Anatomy of an AI System*): o **usuário "quimera"** é consumidor, recurso (dados), trabalhador (treina a IA) e produto. Exemplo: a DeepMind obteve registros de 1,6 milhão de pacientes do NHS, e o meta-valor (modelos de IA) virou propriedade privada |

&emsp;**Encanto:** mudou a tecnologia, não a reação, pois nos apegamos ao que parece vivo. Se a máquina "finge sentir" e a confiança é quebrada, a responsabilidade é de quem acreditou ou de quem projetou a ilusão?

&emsp;**Ameaça:** a resposta ao medo da criatura que escapa ao criador foi dar-lhe regras. As **Três Leis da Robótica** (Asimov, 1942) mandam:

(1) não ferir um humano nem, por omissão, deixar que sofra mal; 
(2) obedecer às ordens humanas, exceto se contrariarem a 1ª; 
(3) proteger a própria existência, desde que não contrarie as anteriores. 

Na estação, as leis entram em conflito: se um passageiro diz "não me sinto bem" mas pede só o banheiro, vence proteger (1ª) ou obedecer (2ª)?

### 2.1 Confiança calibrada

&emsp;**Confiar não é ser confiável.** O objetivo é confiar **na medida do que o robô realmente faz**.

| Confiança de menos | Calibrada | Confiança demais |
|---|---|---|
| Efeito do medo: afasta justamente quem precisa de ajuda | O robô diz o que sabe, o que não sabe e quando chamar a SSO | Efeito do encanto e do *overtrust*: cria um vínculo projetado por alguém e faz seguir quem já errou (37 de 42) |

### 2.2 Princípios de projeto para confiabilidade

&emsp;Como as "leis" de um robô da estação:

- **o que ele sempre deve fazer** por quem precisa de ajuda;
- **o que ele nunca deve prometer**;
- **o que deve dizer quando falhar ou não souber**;
- uma **lei zero**: saber de onde vêm e para onde vão seus dados e suas peças.

## 3. Herança de interface, feedback sensorial e takeover

### 3.1 O problema

&emsp;O robô vai falhar em público (pergunta não compreendida, emergência relatada, link perdido), muitas vezes no horário de pico. O requisito do projeto é **encaminhar à SSO**: conduzir o passageiro até a SSO quando possível, ou acioná-la remotamente quando não for. Exemplo: às 18h, uma passageira diz "não tô me sentindo bem", o modelo de linguagem classifica a frase com baixa confiança e o agente mais próximo está a 40 m, atendendo outra ocorrência. As opções são responder com o LLM, levar a passageira à SSO, parar ao lado e sinalizar, ou chamar a SSO e esperar.

### 3.2 Herança de interface

&emsp;Passageiros chegam com **modelos mentais** vindos de outras tecnologias (Nielsen Norman Group): do **totem** esperam toque e resposta imediata; do **assistente de voz**, palavra de ativação e resposta em segundos; do **chatbot de IA**, que entenda qualquer pergunta; do **app de mapa**, rotas e baldeações em tempo real. **Risco:** quando o modelo mental diverge do sistema, a pessoa erra com confiança.

### 3.3 Feedback sensorial

&emsp;Baseado em Wang et al. (2024), três regras:

1. **Redundância:** todo alerta crítico sai em pelo menos **dois canais** (para quem não ouve o som não existe; para quem não vê, o LED não existe);
2. **Escalonamento:** a intensidade cresce com a criticidade e com o tempo sem resposta;
3. **Canal certo:** o som perde para o trem e a luz perde para o sol na plataforma.

| Evento | Passageiro vê e ouve | Se o canal falhar |
|---|---|---|
| Pergunta não compreendida | Tela com opções de toque e "vou chamar um agente" | Sem reação em segundos, mostra o aviso por escrito (ou fala, se estava só na tela) |
| Emergência detectada | LED de alerta, voz clara e instrução na tela; alerta crítico à SSO em mais de um canal | Escala para a central ou o rádio da estação |
| Perda de conexão | LED de "aguarde" e frase local; aviso de link perdido | Entra no estado seguro, sem depender do LLM |

### 3.4 A dinâmica do takeover

&emsp;**Takeover** é o sistema devolver o controle ao humano. O risco está no **intervalo entre o pedido e a ação do humano**. A **consciência situacional** (Endsley, 1995) tem três níveis: **perceber** o que acontece, **entender** o que significa e **prever** o que vem. O ponto-chave: **quanto mais o robô faz sozinho, mais o humano demora a assumir** (problema do *out-of-the-loop*).

&emsp;Lições de robôs de resgate (Murphy, 2004): 
(1) as equipes recusavam robôs totalmente autônomos, pois o humano precisa poder intervir; 
(2) o comportamento **sem link** é decisão de projeto (um robô se perdeu ao perder o sinal); 
(3) cada robô exigia duas pessoas, então a **carga do operador** precisa ser medida.

### 3.5 Casos reais na Ásia

| Deu errado | Deu certo |
|---|---|
| **Henn na Hotel** (Japão): "operado por robôs" desde 2015, aposentou em 2019 mais da metade dos 243 robôs | **Skylark/Bellabot** (2021): robôs levam e recolhem pratos |
| **Pepper** (SoftBank): produção parada em 2020, com funções limitadas e pouca confiabilidade | **Dawn Avatar Café** (Tóquio): robôs OriHime-D pilotados pela internet por pessoas com deficiência física |
| **Estação de Tóquio** (JR East, 2019): sem resposta, o robô SEMMI disse que não havia estudado o suficiente | **Aeroporto de Incheon** (2018): 14 robôs AIRSTAR orientam passageiros em 4 idiomas |

&emsp;O que os casos de sucesso têm em comum: **o robô faz uma tarefa estreita, ou há um humano pilotando**.

### 3.6 O que o robô decide sozinho

| Pode decidir sozinho | Nunca sem um humano |
|---|---|
| Parar e sinalizar; responder dúvidas de rotina; orientar a procurar o agente mais próximo; voltar ao ponto base | Encerrar um atendimento de emergência; ignorar um relato de importunação sexual; conduzir quem relatou mal súbito sem avisar a SSO |

&emsp;**Regra:** o que é irreversível ou envolve a segurança de uma pessoa passa por um humano.

### 3.7 Máquina de estados

&emsp;Uma **máquina de estados** descreve o robô como **estados** (situações), **gatilhos** (o que dispara uma mudança) e **transições** (as setas), com **prazos**. A catraca da estação é um exemplo: está travada ou liberada, e o bilhete válido ou a passagem do passageiro mudam o estado. Regras do diagrama de takeover:

1. **Gatilho:** toda transição diz o que a dispara;
2. **Timeout:** nenhum estado espera o humano para sempre;
3. **Estado seguro:** deve ser alcançável a partir de qualquer estado;
4. **Devolução:** o atendimento volta ao robô com confirmação.

&emsp;**Máquina de referência:** em operação autônoma o robô alterna entre *Ocioso* (frases pré-programadas), *Atendendo* (diálogo por voz e toque) e *Conduzindo* (leva ao ponto de interesse). Um gatilho de takeover leva a *Aguardando operador*; se a SSO aceita, vai a *Com a SSO* (o agente assume) e, com devolução confirmada, o robô retoma. Perda de link ou falta de resposta no prazo levam ao **estado seguro** (para, sinaliza e escala). Todo caminho termina em um agente da SSO ou no estado seguro.

&emsp;**Pontos de teste do diagrama:** o link cai no meio da condução até o elevador; o robô pede takeover e o agente não aceita; no meio de uma dúvida de baldeação, a passageira relata importunação sexual.

## 4. eHMI, pontos de contato e convivência no espaço público

### 4.1 O que é eHMI

&emsp;**eHMI** (*External Human-Machine Interface*) é o conjunto de sinais que uma máquina autônoma usa para se comunicar com quem está **fora** dela. Substitui o olhar, o aceno e a buzinada do motorista. Exemplos:

- **Ghost Driver** (Nottingham, 2023): testou rosto, texto e faixa de LED; o LED foi o menos claro;
- **Ford e Virginia Tech** (2017): barra de luz no para-brisa (vai parar, vai arrancar, dirigindo sozinho);
- **Jaguar Land Rover** (2018): "olhos virtuais" que olham para o pedestre ("eu vi você");
- **Mercedes F 015** (2015): faixa de pedestres projetada a laser no asfalto;
- **Robôs móveis** (Hetherington, 2021): setas no chão e luzes indicando direção.

&emsp;O robô do projeto não tem olhos, rosto nem projetor. Como alguém sabe que ele viu, ouviu ou vai virar?

### 4.2 Pontos de contato

&emsp;A jornada do passageiro tem pontos de contato, e em cada um **o sinal do robô é a resposta à dúvida do passageiro**:

| Ponto de contato | Dúvida do passageiro |
|---|---|
| Ocioso | O robô está livre para me ajudar? |
| Aproximação | O robô me notou? |
| Escuta | O robô está me ouvindo? |
| Processando | O robô entendeu ou travou? |
| Resposta | O robô está falando comigo? |
| Condução | Devo seguir o robô? Ele vai me esperar? |
| Chegada | Chegamos? O robô vai embora? |
| Emergência | Alguém vem me ajudar? Fico aqui? |

### 4.3 Dois públicos

&emsp;O robô comunica-se com **quem é atendido ou conduzido** (fui ouvido? o que acontece agora? devo seguir?) e com **quem só passa** (para onde ele vai? vai virar ou parar? posso passar na frente?). Segundo Hetherington et al. (2021), um robô sem nenhum sinal é considerado **socialmente inaceitável**; segundo Kayukawa et al. (2022), o risco de colisão vem de quem está em volta e não percebe que alguém está sendo guiado.

### 4.4 Tempo de reação

&emsp;A fala do robô passa por quatro etapas, uma depois da outra: **VAD** (percebe que a pessoa parou de falar), **STT** (transforma fala em texto), **LLM** (pensa e escreve a resposta) e **TTS** (transforma o texto em voz). A **soma** é o tempo que o passageiro espera em silêncio. Entre pessoas, a resposta começa em cerca de **200 ms**. Por isso, cada intenção do robô tem um **gatilho**, um **prazo** e um **sinal**, e o sinal rápido ("te ouvi") deve vir antes da resposta, na camada rápida. Exemplo (robô de limpeza de supermercado): cliente a 1,5 m, prazo de até 300 ms, o robô para e acende a luz, indicando "vi você, vou parar".

### 4.5 Sinais e canais

&emsp;**Sinal** é o que acontece; **canal** é por onde chega.

| Canal | Característica |
|---|---|
| **Movimento** | O mais universal; funciona para quem não ouve e, de perto, para quem não vê bem |
| **Som** | Alcança quem não está olhando; compete com o ruído de trem e anúncios |
| **Luz** | Vista de longe; compete com a iluminação forte da estação |
| **Tela** | Texto e ícones precisos, mas só para quem está olhando para ela |

&emsp;Regras de projeto:

- **Pelo menos dois canais por sinal**, e **nada só por cor** (uma pessoa cega não percebe só luz; uma daltônica falha com "luz vermelha");
- **Sinais inconfundíveis:** entre dois sinais que podem aparecer juntos, mude **pelo menos duas coisas** (ritmo, som, movimento ou duração). Por exemplo, "vou virar" (pisca só a luz do lado da curva, bipe curto, segue andando devagar) × "preciso de ajuda" (todas as luzes piscam, alarme contínuo, robô parado). Mudar só a cor não conta;
- **Funcionar no ambiente:** o sinal não pode se perder no barulho, na luz forte nem na pressa.

### 4.6 Statecharts

&emsp;O **statechart** (Harel, 1987) é o "fluxo de protótipo" do robô: em que estado está, o que o faz mudar e o que mostra em cada um. Conceitos, com analogia de interface:

| Conceito | Numa interface | No robô |
|---|---|---|
| Estado | Botão normal, hover, carregando | Limpando, voltando à base, fora de serviço |
| Transição | "On click" no protótipo | Cliente chegou perto → o robô dá passagem |
| Interrupção | Modal de alerta sobre qualquer tela | Alguém entra na frente: o robô para |
| Tempo-limite | "Sua sessão expirou" | A pessoa não sai da frente em 30 s → o robô desvia |
| Estado seguro | Tela "Algo deu errado" | Para, sinaliza e chama a SSO |

&emsp;Os statecharts acrescentam três recursos à máquina de estados simples:

1. **Estados compostos:** uma única seta "emergência" saindo do estado *Atendendo* vale para todos os estados internos;
2. **Regiões paralelas:** duas máquinas ao mesmo tempo, uma da conversa (escuta, processando, resposta, condução) e outra da sinalização para quem passa (parado, vai mover, em movimento);
3. **Condições nas transições:** por exemplo, [pessoa a menos de 1,2 m] → ceder passagem; a seta só dispara se a condição for verdadeira.

&emsp;**Prioridade e preempção:** um evento de maior prioridade interrompe o estado atual em qualquer ponto. Uma ordem possível: 0 emergência, 1 falha segura e modo degradado, 2 condução, 3 atendimento, 4 ocioso. Se a pessoa diz "estou passando mal" durante a condução, o robô para e sai de *Condução* para *Emergência*. O statechart precisa dizer **para onde ele volta** depois.

### 4.7 Verificação: testar antes de construir

&emsp;No **protótipo Mágico de Oz**, um humano opera a máquina escondido (o "carro autônomo" do Ghost Driver era uma pessoa fantasiada de banco). A tecnologia ainda não existe, mas já se testa se o pedestre entende o sinal. Há dois testes, com perguntas distintas:

| Teste de comportamento (*harness*) | Teste de compreensão (Mágico de Oz) |
|---|---|
| O robô faz o que a especificação manda? Formato **dado / quando / então**: dado o robô em *Ocioso*, quando uma pessoa chega a menos de 1,5 m, então ele gira para ela em até 500 ms | As pessoas entendem o que o robô quis dizer? Define-se **hipótese, participantes** (incluindo pessoas com deficiência), **procedimento, métrica** (acerto, tempo, confusões) e **critério de sucesso** |

&emsp;Casos de comportamento a cobrir: perda de conexão, preempção (emergência durante a condução) e o sinal de "processando" começando antes de o LLM responder.

## 5. Conceitos que você precisa dominar

- **Vale da estranheza (Mori):** repulsa diante de semelhança quase perfeita com o humano.
- **Confiança calibrada:** confiar na medida do que o robô realmente faz.
- **Overtrust:** confiar demais, seguindo o robô mesmo depois de ele errar.
- **Usuário quimera:** consumidor, recurso, trabalhador e produto ao mesmo tempo.
- **Três Leis da Robótica (Asimov):** regras para evitar que a criatura escape ao controle.
- **Modelo mental / herança de interface:** expectativas trazidas de outras tecnologias.
- **Redundância, escalonamento e canal certo:** regras de feedback sensorial.
- **Takeover:** devolução do controle ao humano; risco no intervalo até ele agir.
- **Consciência situacional (Endsley):** perceber, entender e prever.
- **Out-of-the-loop:** quanto mais o robô faz sozinho, mais o humano demora a assumir.
- **Estado seguro:** estado alcançável de qualquer ponto, onde o robô para, sinaliza e escala.
- **Máquina de estados:** estados, gatilhos, transições e prazos.
- **eHMI:** interface externa que comunica as intenções de uma máquina a quem está fora dela.
- **Ponto de contato:** momento da jornada em que o robô precisa dar um sinal.
- **Sinal × canal:** o que acontece × por onde chega (mínimo de dois canais, nunca só cor).
- **VAD, STT, LLM e TTS:** etapas da fala do robô; a soma é o tempo em silêncio.
- **Statechart (Harel):** máquina de estados com estados compostos, regiões paralelas e condições.
- **Preempção:** evento de maior prioridade que interrompe o estado atual.
- **Mágico de Oz:** protótipo operado por humano escondido para testar compreensão.
- **Harness (dado / quando / então):** teste automatizado de comportamento do robô.

## 6. Resumo geral

&emsp;Desde o Golem até os androides, projetar máquinas à nossa imagem provoca encanto, ameaça e medo, e essas reações moldam a confiança. O desafio é a **confiança calibrada**: nem o medo que afasta quem precisa de ajuda, nem o *overtrust* que faz seguir um robô que já errou. Por trás do robô há ainda dados e cadeias de valor, de modo que o projeto também responde pelo uso da informação.

&emsp;Como o robô vai falhar em público, é preciso projetar **quem assume**. Isso exige conhecer os modelos mentais que o passageiro traz, dar feedback sensorial redundante e adequado ao ambiente, e garantir um **takeover** previsível, com timeouts, estado seguro e devolução confirmada. O robô pode decidir sozinho o que é rotineiro e reversível; o que é irreversível ou afeta a segurança de uma pessoa passa por um humano.

&emsp;Por fim, como o robô não tem rosto, a **eHMI** precisa dizer, em cada ponto de contato, o que ele viu, ouviu e vai fazer, para quem é atendido e para quem só passa. Os sinais devem ser rápidos (a conversa humana responde em cerca de 200 ms), inconfundíveis e acessíveis (mínimo de dois canais, nunca só cor). O comportamento é especificado em **statecharts**, com prioridades e interrupções, e verificado com testes de comportamento e de compreensão (Mágico de Oz).

### Sequência mental para memorizar

**Reações ao robô (encanto, ameaça, medo) → confiança calibrada → o robô vai falhar → modelos mentais → feedback redundante → takeover (estado seguro, timeout, devolução) → o que decide sozinho × o que exige humano → eHMI (pontos de contato, dois públicos, ≈200 ms) → sinal × canal → statechart com prioridade → verificação (harness e Mágico de Oz).**