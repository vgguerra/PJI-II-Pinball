# Projeto eletrônico da equipe de 2025/2

Esta pasta reúne a documentação do projeto eletrônico desenvolvido pela equipe do semestre 2025/2,
que serviu de ponto de partida para este repositório.

**Nada do que está aqui foi montado nem testado em hardware.** A equipe atual não seguiu esse caminho
para os flippers: os solenoides previstos têm cerca de 5 N de força e não rebatem a bola com energia
suficiente, então os flippers passaram a ser mecânicos e sem eletrônica. O material fica preservado
como referência, junto com os erros que a revisão encontrou no esquemático, para quem quiser retomar a
frente eletrônica.

A única parte que teve continuidade é o acionamento do drop target, que usa só um servo, uma chave de
fim de curso e a Raspberry Pi. Ela está em [`software/drop-target`](../software/drop-target/README.md)
e não depende de nada desta pasta.

## Documentos

| Documento | Conteúdo |
|---|---|
| [01. Visão geral](01-visao-geral.md) | Objetivo, o que existe, como um pinball funciona, decisões de arquitetura e glossário |
| [02. Hardware](02-hardware.md) | O que é necessário ter, topologia, alimentação, sensores, I²C, L293D, pinagem e recortes do esquemático |
| [03. Software](03-software.md) | O que roda hoje, como preparar a Pi e a arquitetura de software recomendada |
| [05. Pendências e roadmap](05-pendencias-e-roadmap.md) | Erros conhecidos do esquemático e próximos passos |

A numeração segue a da equipe que consolidou a documentação. O 04 é o documento de
[mecânica](../docs/04-mecanica.md), que ficou em `docs/`.

## Arquitetura prevista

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

A Raspberry Pi leria os sensores diretamente pelos GPIOs, o que mantém a latência baixa, e
comandaria as cargas por três expansores PCF8574 no barramento I²C. Como os PCF8574 não fornecem
corrente para acionar cargas, entrariam os L293D.

## Os dois problemas que mais pesam

- **Endereço I²C repetido.** Os três PCF8574 estão com os pinos de endereço ligados ao mesmo nó e ao
  terra, então todos respondem em `0x20`. Provavelmente é a causa das falhas intermitentes de
  comunicação relatadas pela equipe anterior. Detalhes em
  [Pendências, item P1](05-pendencias-e-roadmap.md#p1-conflito-de-endereço-i2c-nos-três-pcf8574).
- **Solenoides sem estágio de potência.** Estão ligadas direto nos pinos dos expansores, que
  suportam no máximo 25 mA. Detalhes em
  [Pendências, item P2](05-pendencias-e-roadmap.md#p2-acionamento-das-solenoides-não-projetado).
