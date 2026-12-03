# PJI-II Pinball IFSC

Documentação técnica do pinball desenvolvido na disciplina de Projeto Integrador II do curso de
Engenharia de Telecomunicações do IFSC, Campus São José.

O foco aqui é registrar o que existe, como está ligado, por que foi feito dessa forma e o que ainda
falta, de modo que quem assumir o projeto não precise reconstruir esse entendimento a partir do
esquemático.

## Estado atual

O pinball ainda não está funcional. A mecânica é a frente mais adiantada: o gabinete e o playfield
estão prontos, e os flippers e os divisores de inlane e outlane já estão montados na mesa. Em
software, só o drop target tem acionamento funcionando, com o servo já montado sob o playfield e
ligado à Raspberry Pi. A eletrônica do esquemático existe só no papel, com erros estruturais
levantados, e nada dela foi montado.

| Frente | Situação |
|---|---|
| Mecânica (flippers, divisores de inlane e outlane) | Modelados em OpenSCAD, impressos e montados na mesa |
| Mecânica (drop target, pegador do lançador) | Modelados e impressos, validados fora da mesa |
| Mecânica (cilindro e alojamento do lançador, pé telescópico) | Modelados e exportados, prontos para imprimir |
| Mecânica (bumpers, injetor, repositor) | Ainda não modelados |
| Hardware (esquemático) | A refazer: erros estruturais levantados e nada montado |
| Software (drop target) | Funcionando: ciclo completo em C, com o servo montado sob o playfield |
| Software (lógica do jogo) | Não iniciado |
| Montagem e integração final | Não iniciado |

### A mesa em 13/08/2026

![Playfield decorado, sem nenhum componente instalado](docs/assets/estado-atual-playfield.jpg)

O gabinete está pronto e o playfield está decorado, com a arte montada em camadas de MDF recortadas.
Estão instaladas as guias de bola brancas, um poste amarelo e alguns reforços, e os furos de montagem
já existem: três maiores no arco superior, dois com anel na região dos flippers e vários de parafuso
ao longo das bordas. A caixa mede 45 x 90 cm.

### A mesa em 03/12/2026

![Playfield com os flippers e os divisores de inlane e outlane montados](docs/assets/playfield-com-mecanismos.jpg)

Os dois flippers estão montados no fim da mesa, com os divisores de inlane e outlane posicionados ao
lado de cada um, e a mesa já está inclinada sobre a rampa de madeira, com a bola em jogo. É a
primeira vez que o caminho da bola até o dreno existe de verdade.

![Os flippers sendo acionados com a bola em jogo](docs/assets/pinball-em-funcionamento.gif)

Os flippers rebatendo a bola. O acionamento é mecânico, pelo botão e pela haste de cada lado, que
fazem parte do próprio mecanismo impresso: não há solenoide nos flippers.

![A Raspberry Pi ligada ao servo do drop target sob o playfield](docs/assets/drop-target-sob-a-mesa.gif)

Por baixo da mesa, a única eletrônica que existe: o servo SG90 na gaiola do drop target, montada sob
o playfield, com os fios descendo até a Raspberry Pi. Fora isso a mesa continua sem instalação
nenhuma — nenhum sensor do esquemático, nenhuma solenoide, nenhum LED, nenhum PCF8574 e nenhum
L293D.

Vale destacar também um erro no esquemático: os três expansores PCF8574 estão com os pinos de
endereço interligados e aterrados, o que os coloca todos em `0x20`. É daí que vêm as falhas
intermitentes de comunicação já relatadas. O diagnóstico está em
[Pendências, item P1](docs/05-pendencias-e-roadmap.md).

## Documentação

| Documento | Conteúdo |
|---|---|
| [01. Visão geral](docs/01-visao-geral.md) | Objetivo, escopo, decisões de arquitetura e glossário |
| [02. Hardware](docs/02-hardware.md) | O que é necessário ter, topologia, pinagem, componentes e alimentação |
| [03. Software](docs/03-software.md) | O que roda, como rodar e como evoluir |
| [04. Mecânica](docs/04-mecanica.md) | Peças 3D e função de cada mecanismo |
| [05. Pendências e roadmap](docs/05-pendencias-e-roadmap.md) | Erros conhecidos e próximos passos |

Além da documentação geral, cada mecanismo tem o seu próprio README, com medidas, ligação e
calibração: [modelos 3D](mecanica/modelos-3d/README.md) e
[software do drop target](software/drop-target/README.md).

## O que é necessário ter

Para montar a eletrônica: uma **Raspberry Pi 4** com cartão e fonte de 5 V e 3 A, três **PCF8574**
como expansores de I/O no barramento I²C, três **L293D** como estágio de potência, três sensores
indutivos **LJ12A3-4-Z/BX**, dez chaves de fim de curso **KW11-3Z-3**, dez solenoides, doze LEDs com
seus resistores e três redes resistivas de 10 kΩ. Fora do esquemático ainda entram as fontes dos
sensores indutivos e das solenoides, os MOSFETs e diodos do acionamento das bobinas, e um servo SG90
por drop target.

A Raspberry Pi lê os 13 sensores direto pelos GPIOs, o que mantém a latência baixa — importante para
os flippers —, e comanda as cargas pelos três PCF8574 no I²C, porque não tem GPIOs suficientes para
tudo. Os PCF8574 não fornecem corrente para acionar carga, e é aí que entram os L293D.

A lista completa, a pinagem pino a pino do conector de 40 vias, o mapa de saídas dos expansores e o
que cada componente faz estão em [02. Hardware](docs/02-hardware.md).

## Rodando o que existe

O drop target é o único mecanismo com software. Na Raspberry Pi, com o overlay de PWM já
configurado:

```bash
cd software/drop-target
make
sudo ./drop_target
```

O passo a passo completo, com a ligação do servo e da chave, o overlay e a calibração dos ângulos,
está em [`software/drop-target/README.md`](software/drop-target/README.md).

## Organização do repositório

```
PJI-II-Pinball/
├── docs/                   documentação técnica
│   ├── 01-visao-geral.md
│   ├── ...
│   └── assets/             imagens e recortes do esquemático
├── mecanica/
│   └── modelos-3d/         modelos paramétricos em OpenSCAD, um diretório por mecanismo
├── software/
│   └── drop-target/        acionamento do drop target em C
└── README.md
```
