# PJI-II Pinball IFSC

Documentação técnica do pinball desenvolvido na disciplina de Projeto Integrador II do curso de
Engenharia de Telecomunicações do IFSC, Campus São José.

O foco aqui é registrar o que existe, como está ligado, por que foi feito dessa forma e o que ainda
falta, de modo que quem assumir o projeto não precise reconstruir esse entendimento a partir do
esquemático.

## Estado atual

O pinball ainda não está funcional. A mecânica é a frente mais adiantada: o gabinete e o playfield
estão prontos, e os flippers, os divisores de inlane e outlane e o drop target já foram impressos e
montados na mesa. Em software, só o drop target tem acionamento funcionando. A eletrônica existe
como esquemático, com erros estruturais levantados, e nada dela foi montado.

| Frente | Situação |
|---|---|
| Mecânica (flippers, divisores, drop target, lançador) | Modelados em OpenSCAD, impressos e montados |
| Mecânica (bumpers, injetor, repositor) | Ainda não modelados |
| Hardware (esquemático) | A refazer: erros estruturais levantados e nada montado |
| Software (drop target) | Funcionando: ciclo completo em C, validado em bancada |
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

Continua sem nenhuma eletrônica instalada: nenhum sensor, solenoide, LED, fio, conector ou placa.

Vale destacar também um erro no esquemático: os três expansores PCF8574 estão com os pinos de
endereço interligados e aterrados, o que os coloca todos em `0x20`. Isso é provavelmente a causa das
falhas intermitentes de comunicação já relatadas. O diagnóstico está em
[Pendências, item P1](docs/08-pendencias-e-roadmap.md).

## Documentação

| Documento | Conteúdo |
|---|---|
| [01. Visão geral](docs/01-visao-geral.md) | Objetivo, escopo, decisões de arquitetura e glossário |
| [02. Arquitetura de hardware](docs/02-arquitetura-hardware.md) | Topologia do sistema, barramentos e alimentação |
| [03. Componentes](docs/03-componentes.md) | Cada componente do projeto, o que é e como é usado |
| [04. Circuitos integrados](docs/04-circuitos-integrados.md) | PCF8574 e L293D em detalhe |
| [05. Pinagem e mapa de I/O](docs/05-pinout.md) | Tabelas pino a pino de todos os CIs |
| [06. Software](docs/06-software.md) | O que roda hoje, como rodar e como evoluir |
| [07. Mecânica](docs/07-mecanica.md) | Peças 3D, função de cada mecanismo e processo |
| [08. Pendências e roadmap](docs/08-pendencias-e-roadmap.md) | Erros conhecidos e próximos passos |

Além da documentação geral, cada mecanismo tem o seu próprio README, com medidas, ligação e
calibração: [modelos 3D](mecanica/modelos-3d/README.md) e
[software do drop target](software/drop-target/README.md).

## Arquitetura em uma figura

```mermaid
flowchart LR
    subgraph SENS["Sensoriamento"]
        SI["3x sensor indutivo<br/>LJ12A3-4-Z/BX<br/>(detecta a bola)"]
        CF["10x fim de curso<br/>KW11-3Z-3<br/>(alvos e posições)"]
    end

    subgraph CTRL["Controle"]
        RPI["Raspberry Pi 4<br/>16 GPIOs de entrada<br/>e barramento I2C1"]
    end

    subgraph EXP["Expansão de I/O"]
        U1["U1, PCF8574"]
        U2["U2, PCF8574"]
        U3["U3, PCF8574"]
    end

    subgraph ACT["Atuação"]
        SL["10x solenoide<br/>(flippers e bumpers)"]
        DRV["3x L293D<br/>driver de potência"]
        LED["12x LED vermelho<br/>(iluminação cênica)"]
    end

    SI -->|nível lógico| RPI
    CF -->|nível lógico| RPI
    RPI <-->|"I2C (SDA/SCL)"| U1
    RPI <-->|"I2C (SDA/SCL)"| U2
    RPI <-->|"I2C (SDA/SCL)"| U3
    U1 --> SL
    U2 --> SL
    U2 --> DRV
    U3 --> DRV
    DRV --> LED
```

A Raspberry Pi lê os sensores diretamente pelos GPIOs, o que mantém a latência baixa (importante
para os flippers), e comanda as cargas através de três expansores PCF8574 no barramento I²C, porque
a Pi não tem GPIOs suficientes para tudo. Os PCF8574 não fornecem corrente para acionar cargas, e é
aí que entram os L293D.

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
