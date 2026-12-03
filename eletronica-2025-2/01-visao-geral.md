[Voltar ao índice](README.md)

# 01. Visão geral

## 1.1 Objetivo

O projeto nasceu no contexto da Feira de Jogos do IFSC, Campus São José, um evento em que as turmas
de Projeto Integrador desenvolvem jogos físicos interativos. A proposta desta frente foi construir
uma máquina de pinball completa, do zero, usando apenas conhecimentos já adquiridos ao longo do
curso de Engenharia de Telecomunicações.

O pinball serve bem como projeto integrador porque exige, ao mesmo tempo, eletrônica digital
(sensores, atuadores, expansão de I/O, drivers de potência), sistemas embarcados (leitura de
sensores em tempo real, protocolos de comunicação), programação (máquina de estados do jogo,
pontuação, concorrência) e mecânica (estrutura, modelagem 3D, impressão aditiva, ajuste de
mecanismos móveis).

## 1.2 O que existe hoje

O projeto eletrônico é um esquemático completo, com Raspberry Pi 4, três expansores PCF8574, três
drivers L293D, sensores e atuadores. Nada dele foi montado ainda, e ele tem erros estruturais já
levantados. Detalhes em [02. Hardware](02-hardware.md) e em
[05. Pendências e roadmap](05-pendencias-e-roadmap.md).

A mecânica é modelada em OpenSCAD e versionada em
[`mecanica/modelos-3d`](../mecanica/modelos-3d/README.md): o mecanismo completo do flipper nos dois
lados, o drop target com simulação do ciclo, o pegador do lançador, os divisores de inlane e outlane
e o pé telescópico do gabinete. Detalhes em [04. Mecânica](../docs/04-mecanica.md).

O software que roda hoje é o acionamento do drop target, escrito em C e falando direto com o kernel
da Raspberry Pi. Detalhes em [03. Software](03-software.md).

O que ainda não existe: a lógica do jogo, a integração final e a montagem completa da máquina.

## 1.3 Como um pinball funciona

Entender o fluxo do jogo é o que dá sentido a cada componente eletrônico do esquemático. O ciclo é
o seguinte.

```mermaid
flowchart TD
    Start([Ligar a máquina])
    Attract["Modo atração<br/>LEDs piscando, aguardando jogador"]
    WaitStart{"Jogador<br/>apertou START?"}
    Init["Inicializar partida<br/>pontuação = 0, bola = 1"]
    Launch["Injetor lança a bola<br/>na rampa de entrada"]
    Play["Bola em jogo<br/>flippers ativos"]
    Event{"Sensor<br/>acionado?"}
    Score["Somar pontos,<br/>acender LEDs,<br/>acionar bumper"]
    Drain{"Bola caiu<br/>no dreno?"}
    Count["bola = bola + 1"]
    More{"bola menor ou<br/>igual a 3?"}
    Over["Fim de jogo<br/>exibir pontuação"]

    Start --> Attract --> WaitStart
    WaitStart -- Não --> Attract
    WaitStart -- Sim --> Init --> Launch --> Play
    Play --> Event
    Event -- Sim --> Score --> Play
    Event -- Não --> Drain
    Play --> Drain
    Drain -- Não --> Play
    Drain -- Sim --> Count --> More
    More -- Sim --> Launch
    More -- Não --> Over --> Attract
```

Mapeando cada etapa para o hardware:

| Etapa do jogo | Componente responsável |
|---|---|
| Detectar que a bola passou por um ponto | Sensor indutivo `LJ12A3-4-Z/BX` |
| Detectar que a bola bateu num alvo | Fim de curso `KW11-3Z-3` |
| Ler o botão START e posições de mecanismos | Fim de curso `KW11-3Z-3` |
| Empurrar a bola (flipper, bumper, injetor) | Solenoide acionada via `PCF8574` |
| Iluminação cênica e feedback visual | LED vermelho acionado via `L293D` |
| Contar pontos e decidir o que acontece | Software na Raspberry Pi 4 |

## 1.4 Decisões de arquitetura e o porquê

**Raspberry Pi 4 como cérebro.** Roda Python direto, tem I²C nativo, facilita a depuração e abre
caminho para uma interface gráfica de placar mais adiante.

**Expansores PCF8574 no barramento I²C.** A Pi oferece cerca de 26 GPIOs úteis, e o pinball precisa
de mais de 40 pontos de I/O entre sensores, solenoides e luzes. Cada PCF8574 acrescenta 8 I/Os
usando apenas dois fios do barramento.

**Sensores ligados direto no GPIO, não via PCF8574.** A razão é latência. O flipper precisa
responder em milissegundos ao comando do jogador, e uma transação I²C acrescentaria atraso e jitter
no caminho crítico. Por isso os 13 sensores foram para GPIOs dedicados.

**Drivers L293D para as cargas.** O PCF8574 fornece corrente da ordem de poucos miliampères por
pino, insuficiente para acionar LEDs com brilho adequado e muito abaixo do necessário para
solenoides. O L293D resolve isso funcionando como estágio de potência.

**Migração planejada para RTOS em ESP32.** Código de espaço de usuário sobre Linux não garante o
determinismo temporal que os flippers exigem. A direção definida é a Pi cuidar da lógica de alto
nível e um microcontrolador com RTOS cuidar do tempo real. Ver
[05. Pendências e roadmap](05-pendencias-e-roadmap.md).

## 1.5 Glossário

| Termo | Significado |
|---|---|
| Flipper | O batedor acionado pelo jogador para rebater a bola |
| Bumper | Obstáculo circular que repele a bola ativamente e pontua |
| Dreno (drain) | Abertura no fundo da mesa por onde a bola é perdida |
| Injetor (ball launcher) | Mecanismo que coloca a bola em jogo |
| Modo atração (attract mode) | Estado de espera, com luzes e sons, para atrair jogadores |
| Solenoide | Atuador eletromagnético que puxa um núcleo metálico com força ao ser energizado |
| I²C | Barramento serial de dois fios, dados e clock, para comunicação entre CIs |
| GPIO | General Purpose Input/Output, pino digital genérico |
| Expansor de I/O | CI que acrescenta pinos digitais ao sistema através de um barramento serial |
| Pull-up | Resistor que mantém um sinal em nível alto quando nada o está forçando |
| RTOS | Real-Time Operating System, sistema operacional com prazos de resposta garantidos |
| Dreno de corrente (sink) | Saída que conduz corrente para o terra em vez de fornecê-la |

---

Próximo: [02. Hardware](02-hardware.md)
