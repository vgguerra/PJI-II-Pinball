[Voltar ao índice](../README.md)

# 02. Hardware

Tudo que é eletrônico no projeto: o que é preciso ter, como as peças se ligam, qual pino é o quê e
o que ainda falta projetar. As referências de designador (U1, D1, CF01 e por aí) são as mesmas do
esquemático.

## 2.1 O que é necessário ter

Nada disso está montado ainda. A lista serve para quem vai comprar e montar.

### O controlador

| Item | Observação |
|---|---|
| Raspberry Pi 4 | Qualquer quantidade de RAM serve; o que importa é o conector de 40 pinos |
| Cartão microSD com Raspberry Pi OS | 16 GB basta |
| Fonte USB-C de 5 V e 3 A | A oficial, ou uma que segure o pico de boot |
| Jumpers fêmea-fêmea e barra de pinos | Para sair do conector de 40 vias até a placa |

Do lado do sistema, duas preparações, ambas descritas em [03. Software](03-software.md): habilitar o
I²C no `raspi-config` e acrescentar o overlay de PWM no `config.txt`, que é o que faz o servo do
drop target funcionar.

### A eletrônica do esquemático

| Designador | Componente | Qtd. | Função no pinball |
|---|---|---|---|
| RB01 | Raspberry Pi 4 | 1 | Unidade central de processamento |
| U1, U2, U3 | PCF8574 | 3 | Expansor de I/O digital via I²C |
| U4, U5, U6 | L293D | 3 | Driver de potência para as cargas |
| SI01 a SI03 | LJ12A3-4-Z/BX | 3 | Sensor indutivo de presença da bola |
| CF01 a CF10 | KW11-3Z-3 | 10 | Chave de fim de curso, alvos e botões |
| SL01 a SL10 | Solenoide | 10 | Atuador dos flippers, bumpers e injetor |
| D1 a D12 | LED vermelho 5 mm | 12 | Iluminação cênica |
| R1 a R12 | Resistor 180 Ω | 12 | Limitação de corrente dos LEDs |
| RN1, RN2 | Rede resistiva 8 × 10 kΩ | 2 | Pull-up nas entradas dos drivers |
| RN3 | Rede resistiva 8 × 10 kΩ | 1 | Pull-up nas entradas de sensor |
| BAT1, BAT2 | Fonte 5 V | 2 | Alimentação de lógica e de potência |
| BAT3 | Fonte 3,3 V | 1 | Referência dos pull-ups de entrada |

### O que o esquemático não prevê e vai ser preciso

| Item | Por quê |
|---|---|
| Fonte de 12 V ou 24 V para os sensores indutivos | O LJ12A3-4-Z/BX não funciona em 3,3 V nem em 5 V |
| Fonte de 24 V a 48 V para as solenoides, com alguns ampères | Nenhuma fonte de solenoide aparece no esquemático |
| Um MOSFET de canal N e um diodo de recuperação rápida por solenoide | O estágio de potência das solenoides não existe (ver [2.9](#29-solenoides-o-que-falta-projetar)) |
| Servo SG90 por drop target, e um PCA9685 se forem três | A Pi só tem dois canais de PWM por hardware |
| Multímetro | Metade das pendências deste projeto só se fecha medindo |

## 2.2 Esquemático

O esquemático foi desenhado no Proteus. O arquivo `.pdsprj` não está versionado neste repositório;
o que fica aqui é a exportação em imagem.

![Esquemático completo do pinball](assets/diagrama-completo.png)

Ele se lê da esquerda para a direita em quatro blocos: as entradas (chaves de fim de curso CF01 a
CF08), o controlador (RB01, a Raspberry Pi 4) com os sensores do topo, os expansores de I/O (U1, U2
e U3) e, à direita, o estágio de potência (U4, U5 e U6) com a carga de LEDs.

## 2.3 Topologia

```mermaid
flowchart TB
    subgraph POT["Alimentação"]
        B3["BAT3, 3V3<br/>referência dos pull-ups<br/>de entrada"]
        B1["BAT1, 5V<br/>lógica dos PCF8574"]
        B2["BAT2, 5V<br/>potência dos L293D"]
    end

    subgraph ENTRADAS["Entradas digitais, 13 sensores"]
        CF1["CF01 a CF08<br/>fim de curso<br/>alvos e botões"]
        SI["SI01 a SI03<br/>sensor indutivo<br/>presença da bola"]
        CF2["CF09 e CF10<br/>fim de curso"]
        RN3["RN3, rede 10k<br/>pull-up"]
    end

    RPI["<b>RB01, Raspberry Pi 4</b><br/>16 GPIOs configurados como entrada<br/>I2C1 em GPIO2 (SDA) e GPIO3 (SCL)"]

    subgraph I2C["Barramento I2C1"]
        U1["<b>U1, PCF8574</b><br/>P0 a P7<br/>8 solenoides"]
        U2["<b>U2, PCF8574</b><br/>P0 e P1: 2 solenoides<br/>P2 a P7: comando dos drivers"]
        U3["<b>U3, PCF8574</b><br/>P0 a P7<br/>comando dos drivers"]
    end

    subgraph SAIDAS["Saídas"]
        SL["SL01 a SL10<br/>10 solenoides"]
        RN12["RN1 e RN2<br/>redes 10k"]
        U456["U4, U5, U6<br/>3x L293D<br/>12 canais de potência"]
        LEDS["D1 a D12 com R1 a R12 (180R)<br/>12 LEDs vermelhos"]
    end

    B3 --> RN3
    RN3 --> SI
    RN3 --> CF2
    CF1 --> RPI
    SI --> RPI
    CF2 --> RPI
    RPI <--> U1
    RPI <--> U2
    RPI <--> U3
    B1 --> U1
    B1 --> U2
    B1 --> U3
    U1 --> SL
    U2 --> SL
    U2 --> RN12
    U3 --> RN12
    RN12 --> U456
    B2 --> U456
    U456 --> LEDS
```

O balanço de I/O é o que justifica os expansores:

| Função | Quantidade | Onde está ligado |
|---|---|---|
| Sensores de fim de curso | 10 (CF01 a CF10) | GPIO direto da Raspberry Pi |
| Sensores indutivos | 3 (SI01 a SI03) | GPIO direto da Raspberry Pi |
| Solenoides | 10 (SL01 a SL10) | U1 completo, mais P0 e P1 de U2 |
| Canais de LED | 12 (D1 a D12) | U4, U5 e U6, comandados por U2 e U3 |

São 13 entradas nos GPIOs e 22 pontos de saída atendidos por 24 pinos de expansor. A Pi sozinha não
daria conta das duas coisas. Os sensores ficam no GPIO direto, e não no expansor, por latência: o
flipper precisa responder em milissegundos, e uma transação I²C acrescenta atraso e jitter no
caminho crítico.

## 2.4 Alimentação

| Fonte | Tensão | O que alimenta |
|---|---|---|
| BAT1 | 5 V | VDD dos três PCF8574 |
| BAT2 | 5 V | Pinos VSS (lógica) e VS (potência) dos três L293D |
| BAT3 | 3,3 V | Comum da rede de pull-up RN3, nas entradas de sensor |

Todos os terras são comuns.

A escolha de 3,3 V para RN3 é correta e importante: os GPIOs da Raspberry Pi trabalham em 3,3 V e
não são tolerantes a 5 V. Puxar uma entrada para 5 V danificaria o SoC. Já os PCF8574 estão em 5 V,
o que cria uma questão de compatibilidade de níveis no barramento I²C, registrada em
[P4](05-pendencias-e-roadmap.md).

Não há fonte prevista para as solenoides. Ver [P2](05-pendencias-e-roadmap.md).

## 2.5 Entradas: os 13 sensores

Todos os sensores são ligados em contato para o terra. Em repouso o contato está aberto e o pull-up
mantém a entrada em nível alto; quando o sensor atua, ele fecha o caminho para o terra e a entrada
vai a nível baixo. **A lógica é invertida**: linha baixa significa sensor acionado. É o padrão em
circuito de contato seco, mais imune a ruído, mas precisa estar explícito no código.

O banco de entradas são 16 GPIOs, todos com pull-up interno habilitado:

```
4, 17, 27, 22, 5, 6, 13, 19, 26, 23, 24, 25, 12, 16, 20, 21
```

| GPIO (BCM) | Pino físico | Bloco no esquemático | Observação |
|---|---|---|---|
| GPIO4 | 7 | Superior (sensores) | |
| GPIO5 | 29 | Esquerdo (fim de curso) | |
| GPIO6 | 31 | Esquerdo (fim de curso) | |
| GPIO12 | 32 | Esquerdo (fim de curso) | |
| GPIO13 | 33 | Esquerdo (fim de curso) | |
| GPIO16 | 36 | Esquerdo (fim de curso) | |
| GPIO17 | 11 | Superior (sensores) | |
| GPIO19 | 35 | Esquerdo (fim de curso) | |
| GPIO20 | 38 | Esquerdo (fim de curso) | |
| GPIO21 | 40 | Esquerdo (fim de curso) | |
| GPIO22 | 15 | Superior (sensores) | |
| GPIO23 | 16 | Superior (sensores) | Em uso: chave do drop target |
| GPIO24 | 18 | Superior (sensores) | |
| GPIO25 | 22 | Superior (sensores) | |
| GPIO26 | 37 | Esquerdo (fim de curso) | |
| GPIO27 | 13 | Superior (sensores) | |

São 16 entradas para 13 sensores, o que deixa 3 GPIOs de reserva.

### Qual sensor está em qual GPIO

Não se sabe, e é a pendência que trava o resto do projeto. O esquemático liga os sensores aos GPIOs
por fios que se cruzam sem rótulos de rede, e a imagem exportada não permite rastrear com segurança
qual fio chega a qual pino.

O que se sabe:

- os 13 sensores estão distribuídos entre os 16 GPIOs da tabela acima;
- CF01 a CF08 estão no bloco esquerdo, cujos fios vão para GPIO5, GPIO6, GPIO12, GPIO13, GPIO16,
  GPIO19, GPIO20, GPIO21 e GPIO26;
- SI01 a SI03, CF09 e CF10 estão no bloco superior, cujos fios vão para GPIO4, GPIO17, GPIO22,
  GPIO23, GPIO24, GPIO25 e GPIO27.

O levantamento é de bancada, com multímetro ou acionando um sensor por vez e vendo qual linha muda.
Ver [P7](05-pendencias-e-roadmap.md).

### Os pull-ups não são iguais

CF09, CF10 e os três sensores indutivos usam a rede RN3, de 10 kΩ em 3,3 V. CF01 a CF08 não têm
pull-up externo nenhum: dependem do pull-up interno da Pi, que é da ordem de 50 kΩ. Funciona, mas é
bem mais fraco, e portanto mais suscetível a ruído captado num cabeamento longo que passa perto de
solenoides. Ver [P6](05-pendencias-e-roadmap.md).

### Os dois tipos de sensor

**LJ12A3-4-Z/BX, indutivo.** Sensor de proximidade cilíndrico de rosca M12 que detecta metal a 4 mm
sem contato. `LJ12` é o diâmetro, `4` a distância de detecção, `Z/BX` a saída NPN normalmente
aberta. Uma bobina gera campo alternado na face; metal entrando no campo amortece a oscilação e o
circuito comuta a saída. Serve bem aqui porque a bola é de metal, não há peça para desgastar e ele
é imune a poeira e luz ambiente.

> **Cuidado de tensão.** Ele é especificado para 6 V a 36 V, tipicamente 12 V ou 24 V. A saída em
> coletor aberto de um sensor alimentado em 24 V, ligada direto num GPIO, aplicaria 24 V no pino e
> destruiria o SoC. O esquemático evita isso com RN3 puxando para 3,3 V, que é a topologia correta:
> o transistor do sensor só puxa para baixo, e quem define o nível alto é o pull-up. Para isso
> funcionar de verdade, a saída precisa ser genuinamente coletor aberto, sem caminho interno para os
> 24 V. **Meça com multímetro antes de ligar na Pi.** Ver [P4](05-pendencias-e-roadmap.md).

**KW11-3Z-3, fim de curso.** Microchave de ação rápida com alavanca longa, três terminais (comum,
NA e NF) e mola que produz comutação rápida com histerese. É o componente clássico de pinball, nos
alvos e nos botões de flipper: barata, aguenta milhões de ciclos, dá retorno tátil ao jogador e
produz uma borda limpa.

Os papéis previstos são os alvos que pontuam, os botões dos flippers, o botão de início de partida e
o monitoramento de posição de mecanismos. O esquemático não diz qual chave faz o quê.

**Repique.** Todo contato mecânico repica: nos primeiros milissegundos ele abre e fecha várias vezes
antes de assentar. Sem tratamento, um toque vira cinco ou dez acionamentos. O caminho já adotado no
drop target é pedir o filtro ao próprio kernel, pela uAPI de GPIO, que aplica o debounce na linha
antes de entregar o evento. As outras nove chaves ainda não têm tratamento, porque ainda não são
lidas. Ver [P9](05-pendencias-e-roadmap.md).

## 2.6 Barramento I²C e os três expansores

A comunicação usa o `I2C1`, nos pinos físicos 3 e 5:

| Sinal | GPIO (BCM) | Pino físico | Destino |
|---|---|---|---|
| SDA | GPIO2 | 3 | Pino 15 de U1, U2 e U3 |
| SCL | GPIO3 | 5 | Pino 14 de U1, U2 e U3 |

O PCF8574 é um expansor de 8 bits em 16 pinos que converte essas duas linhas em oito pinos digitais
quase bidirecionais. Foi escolhido porque a conta de I/O não fecha com os pinos da Pi: cada CI
acrescenta 8 saídas consumindo só os dois fios que já existiam, dá para pôr até oito no mesmo
barramento, ele é barato e o protocolo é trivial — um byte escrito define as oito saídas de uma vez.

> **Atenção.** No esquemático, os pinos de endereço A0, A1 e A2 dos três PCF8574 estão todos ligados
> no mesmo nó, e esse nó vai ao terra. Os três respondem em `0x20` ao mesmo tempo, o que é um
> conflito de barramento. Trate as atribuições de U1, U2 e U3 abaixo como a intenção do projeto, não
> como algo que funcione da forma como está desenhado. Correção em
> [P1](05-pendencias-e-roadmap.md).

A atribuição recomendada:

| CI | A2 | A1 | A0 | Endereço | Função |
|---|---|---|---|---|---|
| U1 | GND | GND | GND | `0x20` | Solenoides SL01 a SL08 |
| U2 | GND | GND | VDD | `0x21` | Solenoides SL09 e SL10, e comando de driver |
| U3 | GND | VDD | GND | `0x22` | Comando de driver |

### Mapa de saídas

| Pino do CI | Bit | U1 | U2 | U3 |
|---|---|---|---|---|
| 4 | P0 | SL01 | SL09 | Entrada de L293D |
| 5 | P1 | SL02 | SL10 | Entrada de L293D |
| 6 | P2 | SL03 | Entrada de L293D | Entrada de L293D |
| 7 | P3 | SL04 | Entrada de L293D | Entrada de L293D |
| 9 | P4 | SL05 | Entrada de L293D | Entrada de L293D |
| 10 | P5 | SL06 | Entrada de L293D | Entrada de L293D |
| 11 | P6 | SL07 | Entrada de L293D | Entrada de L293D |
| 12 | P7 | SL08 | Entrada de L293D | Entrada de L293D |

Toda linha de comando de driver passa por RN1 ou RN2. Somando P2 a P7 de U2 com P0 a P7 de U3 há 14
linhas para as 12 entradas dos três L293D, e aqui também os fios se cruzam sem rótulo: qual linha
chega a qual entrada precisa ser levantado na montagem.

### O que o PCF8574 não faz

Ele fornece só 100 µA em nível alto, de uma fonte de corrente interna fraca, mas **drena** até 25 mA
em nível baixo. A consequência prática é que a carga tem que ser ligada entre a alimentação e o
pino, para o CI acioná-la drenando corrente. É daí que vem a lógica invertida, e é por isso que
existem RN1 e RN2: elas firmam o nível alto das entradas dos L293D e aceleram o tempo de subida.

O software precisa manter uma cópia do byte de estado em memória, modificar só o bit desejado e
reescrever os oito, porque não existe escrita de pino isolado.

O barramento opera tipicamente a 100 kHz, e cada escrita de byte consome cerca de 0,3 ms. Acionar um
flipper por essa via custa uma fração de milissegundo só na transmissão, sem contar o escalonador do
Linux.

O CI tem um pino INT que sinaliza mudança nas entradas, dispensando varredura. No esquemático o pino
13 dos três CIs tem uma conexão que não chega até a Raspberry Pi: o recurso existe e não foi
aproveitado.

O esquemático também não mostra pull-up externo em SDA e SCL. A Pi tem pull-ups internos de 1,8 kΩ
nesses dois pinos, o que costuma bastar em trecho curto. Dentro de uma mesa de pinball o cabo é
longo e passa perto de solenoide, então merece verificação. Ver [P5](05-pendencias-e-roadmap.md).

## 2.7 Saídas de potência: os L293D e os LEDs

O L293D é um driver de quatro meias-pontes de 600 mA contínuos por canal, pico de 1,2 A. O `D` final
indica diodos de proteção internos contra a tensão reversa de carga indutiva. Foi escolhido por ser
o CI de acionamento mais comum em laboratório de ensino, aceitar nível lógico direto na entrada e
dispensar componente adicional com carga indutiva.

No esquemático os três acionam **exclusivamente os LEDs**. Alimentação igual nos três:

| Pino | Nome | Ligação |
|---|---|---|
| 16 | VSS | 5 V, de BAT2 |
| 8 | VS | 5 V, de BAT2 |
| 4, 5, 12, 13 | GND | Terra |

| Pino | Nome | Origem ou destino |
|---|---|---|
| 1 | EN1 | Atuador de simulação, sem origem definida no hardware |
| 9 | EN2 | Atuador de simulação, sem origem definida no hardware |
| 2, 7, 10, 15 | IN1 a IN4 | Saída de PCF8574, via RN1 ou RN2 |
| 3, 6, 11, 14 | OUT1 a OUT4 | Resistor de 180 Ω e LED |

| CI | OUT1 | OUT2 | OUT3 | OUT4 |
|---|---|---|---|---|
| U4 | R1 e D1 | R2 e D2 | R3 e D3 | R4 e D4 |
| U5 | R5 e D5 | R6 e D6 | R7 e D7 | R8 e D8 |
| U6 | R9 e D9 | R10 e D10 | R11 e D11 | R12 e D12 |

Os pinos de habilitação estão ligados, no esquemático, a atuadores de estado lógico do Proteus, que
servem para alternar o sinal com o mouse durante a simulação. No hardware real eles precisam de uma
origem definida, seja uma saída de expansor, seja uma amarração fixa em nível alto. Ver
[P3](05-pendencias-e-roadmap.md).

### A conta do resistor não fecha

Um LED vermelho de 5 mm tem queda de cerca de 2 V e opera bem em 20 mA. Se a saída entregasse os 5 V
da alimentação:

```
R = (5 V − 2 V) / 20 mA = 150 Ω
```

Os 180 Ω escolhidos são o valor comercial logo acima, o que é conservador e correto em princípio. Só
que o L293D é bipolar e perde cerca de 1,4 V no transistor superior, então ao resistor chegam uns
3,6 V:

```
I = (3,6 V − 2 V) / 180 Ω ≈ 8,9 mA
```

Os LEDs vão acender com menos da metade da corrente pretendida. Ficam visíveis, mas fracos. Se o
brilho não bastar na montagem, baixar o resistor para uns 82 Ω volta aos 20 mA. Ver
[P10](05-pendencias-e-roadmap.md).

Essa queda, somada aos cerca de 1,2 V do transistor inferior, dá uns 2,6 V perdidos dentro do CI, e
também vira calor: com quatro canais ativos as abas de terra precisam de área de cobre generosa.

Vale observar que usar um L293D para acender LED é desperdício: um CI de 16 pinos com quatro
meias-pontes e diodos para quatro LEDs. Um ULN2803, com oito canais Darlington no mesmo tamanho,
faria o serviço com metade dos CIs. É sugestão de otimização, não erro.

## 2.8 Redes resistivas

Encapsulamentos SIP que agrupam oito resistores de mesmo valor com um terminal comum, referência
`RES8SIPB`. Onde oito linhas precisam do mesmo resistor, a rede resolve com um componente e uma
solda em vez de oito.

| Rede | Valor | Comum ligado a | Função |
|---|---|---|---|
| RN1 | 10 kΩ | Barramento de saída dos PCF | Pull-up nas linhas de comando dos drivers |
| RN2 | 10 kΩ | Barramento de saída dos PCF | Pull-up nas linhas de comando dos drivers |
| RN3 | 10 kΩ | BAT3, 3,3 V | Pull-up nas entradas de sensor |

## 2.9 Solenoides: o que falta projetar

A solenoide é o atuador padrão do pinball: entrega um golpe forte e rápido em movimento linear, que
é o que se precisa para arremessar a bola. São dez previstas — duas nos flippers, algumas nos
bumpers e uma no injetor.

No esquemático elas aparecem como símbolos genéricos sem modelo atribuído, ligadas **diretamente**
aos pinos dos PCF8574. Ou seja, o estágio de acionamento não foi projetado, e o circuito como está
não pode ser montado: um pino de PCF8574 drena no máximo 25 mA, e uma solenoide de flipper puxa
vários ampères.

Faltam três coisas:

1. **O estágio de potência.** Um MOSFET de canal N de baixa resistência de condução, ou um módulo de
   driver de alta corrente, comandado pelo pino do expansor e dimensionado com folga para a corrente
   de pico.
2. **A proteção contra tensão reversa.** Ao desligar a bobina, o colapso do campo gera um pico que
   pode chegar a centenas de volts e destrói o transistor de comando. Um diodo de recuperação rápida
   em antiparalelo resolve, e é obrigatório.
3. **A limitação de tempo de acionamento.** A bobina é feita para pulso curto, de 30 ms a 50 ms.
   Energizada continuamente ela superaquece e queima em segundos. O software precisa garantir o
   desligamento, e é boa prática ter também uma proteção em hardware que corte independentemente do
   software. Este é o ponto mais crítico: falha de software aqui significa dano físico.

O L293D **não** serve para isso, apesar de a intenção documentada ser essa: 600 mA por canal fica
muito abaixo do necessário, e o limite de 36 V restringe as opções de fonte. Tudo detalhado em
[P2](05-pendencias-e-roadmap.md).

## 2.10 Referência rápida do conector da Raspberry Pi

Para consulta durante a montagem.

| Pino | Sinal | Função no projeto | | Pino | Sinal | Função no projeto |
|---|---|---|---|---|---|---|
| 1 | 3V3 | | | 2 | 5V | **Servo do drop target (bancada)** |
| 3 | GPIO2 | **SDA, I²C** | | 4 | 5V | |
| 5 | GPIO3 | **SCL, I²C** | | 6 | GND | **Terra do servo** |
| 7 | GPIO4 | **Entrada de sensor** | | 8 | GPIO14 | Livre (UART TX) |
| 9 | GND | Terra | | 10 | GPIO15 | Livre (UART RX) |
| 11 | GPIO17 | **Entrada de sensor** | | 12 | GPIO18 | **Sinal do servo, PWM0** |
| 13 | GPIO27 | **Entrada de sensor** | | 14 | GND | Terra |
| 15 | GPIO22 | **Entrada de sensor** | | 16 | GPIO23 | **Chave do drop target** |
| 17 | 3V3 | | | 18 | GPIO24 | **Entrada de sensor** |
| 19 | GPIO10 | Livre (SPI MOSI) | | 20 | GND | Terra |
| 21 | GPIO9 | Livre (SPI MISO) | | 22 | GPIO25 | **Entrada de sensor** |
| 23 | GPIO11 | Livre (SPI CLK) | | 24 | GPIO8 | Livre (SPI CE0) |
| 25 | GND | Terra | | 26 | GPIO7 | Livre (SPI CE1) |
| 27 | GPIO0 | Reservado (EEPROM) | | 28 | GPIO1 | Reservado (EEPROM) |
| 29 | GPIO5 | **Entrada de sensor** | | 30 | GND | Terra |
| 31 | GPIO6 | **Entrada de sensor** | | 32 | GPIO12 | **Entrada de sensor** |
| 33 | GPIO13 | **Entrada de sensor** | | 34 | GND | Terra |
| 35 | GPIO19 | **Entrada de sensor** | | 36 | GPIO16 | **Entrada de sensor** |
| 37 | GPIO26 | **Entrada de sensor** | | 38 | GPIO20 | **Entrada de sensor** |
| 39 | GND | Terra | | 40 | GPIO21 | **Entrada de sensor** |

GPIO18 aparece desenhado no símbolo da Raspberry Pi no esquemático, mas não está ligado a sensor
algum e não faz parte do banco de entradas — foi por isso que o drop target pôde tomá-lo para o
sinal do servo, já que é também um dos quatro pinos de PWM por hardware da Pi 4.

A UART (pinos 8 e 10) e o SPI ficam livres: a UART é o caminho natural para a comunicação com o
ESP32 prevista no roadmap, e o SPI serviria para um display de placar.

## 2.11 Recortes do esquemático

### Bloco do controlador e sensores

![Detalhe da Raspberry Pi](assets/detalhe-raspberry.png)

A Raspberry Pi 4 (RB01) com os números de pino físico ao lado de cada GPIO, e à direita os três
sensores indutivos SI01 a SI03 e as chaves CF09 e CF10.

### Bloco dos expansores de I/O

![Detalhe dos PCF8574](assets/detalhe-pcf8574.png)

À esquerda as oito chaves CF01 a CF08, cada uma com um terminal no barramento de terra e o outro
indo para um GPIO. À direita os três PCF8574, com SCL no pino 14, SDA no pino 15, INT no pino 13 e
os pinos de endereço A0, A1 e A2 embaixo.

### Bloco de potência

![Detalhe dos L293D](assets/detalhe-l293d.png)

Cada L293D recebe 5 V de BAT2 nos pinos 16 e 8, tem GND aterrado, recebe comando em IN1 a IN4 e
entrega em OUT1 a OUT4, cada uma para um resistor de 180 Ω e um LED. Os blocos com valor `0` ligados
a EN1 e EN2 são os atuadores de simulação citados em [2.7](#27-saídas-de-potência-os-l293d-e-os-leds).

---

Anterior: [01. Visão geral](01-visao-geral.md) · Próximo: [03. Software](03-software.md)
