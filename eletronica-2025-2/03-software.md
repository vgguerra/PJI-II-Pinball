[Voltar ao índice](README.md)

# 03. Software

## 3.1 O que roda hoje

Um único mecanismo tem software próprio: o drop target. Ele vive em
[`software/drop-target`](../software/drop-target/README.md) e faz o ciclo completo — a bola derruba
o alvo, a chave de fim de curso acusa a queda, o servo levanta o alvo de volta.

```
software/drop-target/
├── drop_target.c       o que roda no jogo: escuta a chave e faz o ciclo
├── Makefile
├── lib/pwm.c .h        acionamento do servo pelo PWM de hardware do SoC
└── bancada/
    └── servo_sobe.c    teste manual do servo, sem a chave, para calibrar
```

Nenhum dos dois programas depende de biblioteca externa. Eles falam direto com o kernel, pelo sysfs
do PWM e pela uAPI de GPIO do `/dev/gpiochip`; basta a libc. O README daquela pasta é que traz a
ligação dos fios, os ângulos calibrados e o procedimento de calibração.

As linhas usadas são GPIO18 para o sinal do servo, que é um dos quatro pinos de PWM por hardware da
Pi 4, e BCM23 para a chave, que já pertence ao banco de 16 entradas previsto na
[seção 2.5](02-hardware.md#25-entradas-os-13-sensores).

## 3.2 Por que falar direto com o kernel

Houve uma versão em Python, com `gpiozero`. Foi removida quando o acionamento passou para o PWM de
hardware, e o que decidiu não foi a linguagem: o pulso do servo era montado em espaço de usuário e
tremia quando a Pi estava ocupada. Um servo alimentado por pulso trêmulo vibra, esquenta e perde
posição.

Com o bloco PWM do SoC, quem conta o tempo é o hardware. O programa só escreve o período e o ciclo
ativo em `/sys/class/pwm` e o pulso sai estável, independente da carga do Linux.

A mesma ideia vale para a entrada: em vez de varrer a linha da chave num laço, o programa pede ao
kernel um *debounce* de 20 ms na própria linha e espera a borda. Se o driver não aceitar o pedido,
ele repete a configuração sem isso e cai para um filtro equivalente em software — e diz qual dos
dois ficou em uso.

Esse é o padrão a seguir para as outras nove chaves do projeto. Ver
[P9](05-pendencias-e-roadmap.md#p9-repique-de-contato-sem-tratamento).

## 3.3 O que ainda não existe

Tudo que não é o drop target:

- a máquina de estados da partida, pontuação e recordes;
- o acionamento das solenoides, que ainda nem tem circuito definido
  ([P2](05-pendencias-e-roadmap.md#p2-acionamento-das-solenoides-não-projetado));
- o acesso aos PCF8574 pelo barramento I²C, que depende de resolver o conflito de endereços
  ([P1](05-pendencias-e-roadmap.md#p1-conflito-de-endereço-i2c-nos-três-pcf8574));
- a leitura dos 13 sensores, que depende de saber qual sensor está em qual GPIO
  ([P7](05-pendencias-e-roadmap.md#p7-mapeamento-de-sensores-não-documentado));
- os LEDs cênicos.

## 3.4 Preparando a Raspberry Pi

**Para o PWM do servo**, em `/boot/firmware/config.txt`:

```
[all]
dtoverlay=pwm,pin=18,func=2
```

Sem esse overlay o bloco PWM não aparece em `/sys/class/pwm` e o drop target não roda. Reinicie e
confirme com `ls /sys/class/pwm/`. O porquê de cada campo está no
[README do drop target](../software/drop-target/README.md#preparar-a-pi), inclusive o conflito com a
saída de áudio analógico.

**Para o I²C dos expansores**, que ainda não é usado por nenhum programa, mas é o próximo passo:

```bash
sudo raspi-config
# Interface Options, I2C, Yes
sudo reboot
```

Confirmando que o barramento existe e que os CIs respondem:

```bash
sudo apt install -y i2c-tools
i2cdetect -y 1
```

A saída mostra os endereços encontrados. Com os três expansores corretamente endereçados devem
aparecer `20`, `21` e `22`. Com o esquemático como está, aparecerá apenas `20`, e é assim que se
confirma na prática o problema descrito em
[P1](05-pendencias-e-roadmap.md#p1-conflito-de-endereço-i2c-nos-três-pcf8574).

## 3.5 Arquitetura de software recomendada

O flipper precisa responder ao botão em poucos milissegundos, de forma consistente. O Linux não
garante isso: sob carga, o escalonador pode atrasar uma tarefa por dezenas de milissegundos, e o
jogador percebe o flipper falhando de forma aleatória. Além disso, o tempo de acionamento de uma
solenoide tem que ser respeitado com precisão, sob risco de queimar a bobina.

A divisão sugerida é a seguinte.

```mermaid
flowchart TB
    subgraph ESP["ESP32 com FreeRTOS, tempo real"]
        T1["Tarefa: flippers<br/>lê botão, pulsa solenoide<br/>prioridade máxima"]
        T2["Tarefa: bumpers<br/>lê sensor, pulsa solenoide"]
        T3["Tarefa: proteção<br/>garante tempo máximo<br/>de acionamento"]
    end

    subgraph RPI["Raspberry Pi, alto nível"]
        G1["Máquina de estados<br/>do jogo"]
        G2["Pontuação e recordes"]
        G3["LEDs cênicos e áudio"]
        G4["Placar em tela"]
    end

    T1 -->|"evento: alvo atingido"| G1
    T2 -->|"evento: bumper"| G1
    G1 --> G2
    G1 -->|"comando: acender padrão"| G3
    G2 --> G4
    G1 -->|"comando: lançar bola"| ESP
    RPI <-->|"UART ou I2C"| ESP
```

O ESP32 fica com tudo que tem prazo curto: ler o botão do flipper e pulsar a solenoide, detectar o
bumper e responder, e garantir por conta própria que nenhuma solenoide fique energizada além do
tempo seguro. A Raspberry Pi fica com o que não tem urgência de milissegundos: a máquina de estados
da partida, pontuação, efeitos de luz, som e placar.

A comunicação entre os dois pode ser UART, usando GPIO14 e GPIO15 que estão livres, com um protocolo
simples de mensagens de evento e de comando.

Vale a ressalva de sequenciamento registrada em
[5.3](05-pendencias-e-roadmap.md#53-sobre-a-migração-para-esp32-com-rtos): não começar por aí.

### Se a decisão for manter tudo na Raspberry Pi

É viável para uma primeira versão jogável, com duas ressalvas de implementação.

Para os sensores, esperar a borda com o debounce pedido ao kernel, como o drop target já faz, em vez
de varrer as linhas num laço. Uma única chamada bloqueante cobre as 16 entradas, e o repique some
antes de virar evento.

Para as solenoides, garantir o desligamento mesmo quando algo falha no meio do caminho: o pulso tem
que ter fim garantido, não fim esperado.

```c
#define TEMPO_PULSO_MS 40

int pulsa_solenoide(int pcf, int pino)
{
    if (aciona_saida(pcf, pino) != 0) return -1;
    dorme_ms(TEMPO_PULSO_MS);
    return desaciona_saida(pcf, pino);   /* sempre, inclusive em erro acima */
}
```

Ainda assim, essa espera pode ser esticada pelo escalonador, e é por isso que a proteção em hardware
descrita em [P2](05-pendencias-e-roadmap.md#p2-acionamento-das-solenoides-não-projetado) continua
sendo necessária. Software que decide quanto tempo uma bobina fica energizada é a última linha de
defesa, não a primeira.

## 3.6 Estrutura de código sugerida

A organização que separa acesso ao hardware da lógica do jogo, seguindo o que já existe:

```
software/
├── drop-target/               o mecanismo que já roda
└── jogo/                      a implementar
    ├── main
    ├── hw/
    │   ├── gpio               entradas, com debounce no kernel
    │   ├── i2c                barramento
    │   ├── pcf8574            expansor
    │   └── solenoide          pulso com tempo máximo garantido
    ├── jogo/
    │   ├── estados            máquina de estados da partida
    │   ├── pontuacao          regras de pontuação e recordes
    │   └── efeitos            padrões de LED e som
    └── config/
        └── mapa_io            tabela única de mapeamento de pinos
```

A linguagem não precisa ser a mesma nas duas camadas. O que tem prazo curto fica perto do kernel,
como o drop target; a máquina de estados e o placar não têm essa exigência e podem ser escritos no
que for mais produtivo.

A ideia central do `mapa_io` é ter um único lugar onde o mapeamento físico está declarado, em vez de
números de pino espalhados pela lógica:

```c
/* config/mapa_io.h */

#define PCF_SOLENOIDES_1  0x20
#define PCF_SOLENOIDES_2  0x21
#define PCF_LEDS          0x22

/* entradas, em numeração BCM */
#define SENSOR_FLIPPER_ESQ   5
#define SENSOR_FLIPPER_DIR   6
#define SENSOR_BOTAO_START  12
#define SENSOR_DRENO        17
#define SENSOR_DROP_TARGET  23
/* completar conforme o levantamento da seção 2.5 */
```

Com isso, mudar uma ligação física exige editar uma linha, e a lógica do jogo passa a falar em nomes
como `SENSOR_FLIPPER_ESQ` em vez de `GPIO5`.

---

Anterior: [02. Hardware](02-hardware.md) · Próximo: [05. Pendências e roadmap](05-pendencias-e-roadmap.md)
