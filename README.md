# PJI-II Pinball IFSC

Pinball desenvolvido na disciplina de Projeto Integrador II do curso de Engenharia de
Telecomunicações do IFSC, Campus São José.

Este repositório registra o que foi construído, como funciona e o que ainda falta, de modo que quem
assumir o projeto não precise reconstruir esse entendimento do zero.

## Resumo do semestre

O projeto partiu do trabalho da equipe de 2025/2, que se concentrou no projeto eletrônico do pinball.
Uma das propostas dessa equipe era acionar os flippers com solenoides. A equipe atual analisou a ideia
e concluiu que os solenoides mais comuns do mercado, com força de cerca de 5 N, não dão aos flippers
a energia necessária para lançar a bola metálica por toda a extensão da mesa.

Por isso, a equipe passou a usar **flippers mecânicos**, acionados diretamente pelo jogador e sem
eletrônica. As peças foram modeladas em OpenSCAD, com o código gerado com apoio do Gemini, e impressas
em 3D. A solução funcionou.

O restante da mecânica seguiu a mesma linha:

- **Lançador da bola:** impresso em 3D, totalmente mecânico, sem componentes eletrônicos.
- **Divisores de inlane e outlane:** impressos e posicionados ao lado de cada flipper.
- **Pés reguláveis:** quatro pés mantêm o gabinete elevado e inclinado. Ajustar o ângulo muda a
  dificuldade do jogo, porque altera a velocidade com que a bola desce.

O único mecanismo com eletrônica e software é o **drop target**. Ele é um alvo que fica em pé, cai
quando a bola o atinge e depois é levantado de volta para poder ser derrubado de novo. A equipe partiu
de um projeto pronto disponível na internet e o adaptou. A queda do alvo é detectada por uma chave de
fim de curso, e um servo motor o levanta. O controle roda em um Raspberry Pi 3 Model B, com programa em
C. A equipe chegou a pensar em acender um LED conforme o estado do drop target, mas isso não foi
implementado.

Ao final da disciplina, já era possível lançar a bola e jogar de forma básica, rebatendo com os
flippers para acertar o alvo. Esse era o objetivo inicial da equipe.

## Estado atual

| Item | Situação |
|---|---|
| Gabinete e playfield | Prontos, com a arte em camadas de MDF e a mesa de 45 x 90 cm |
| Flippers mecânicos, lados esquerdo e direito | Modelados em OpenSCAD, impressos e montados |
| Divisores de inlane e outlane | Modelados em OpenSCAD, impressos e montados |
| Lançador da bola | Impresso e funcionando, sem eletrônica |
| Pés reguláveis (4) | Modelados em OpenSCAD, impressos e montados |
| Drop target | Funcionando, com servo, chave de fim de curso e programa em C |
| LED de estado do drop target | Cogitado, não implementado |
| Bumpers, injetor e repositor de bolas | Não feitos neste semestre |
| Placar, pontuação e lógica do jogo | Não iniciados |

### O ponto de partida: a mesa em 13/08/2026

![Playfield decorado, sem nenhum componente instalado](docs/assets/estado-atual-playfield.jpg)

O gabinete estava pronto e o playfield decorado, com a arte montada em camadas de MDF recortadas. Já
estavam instaladas as guias de bola brancas, um poste amarelo e alguns reforços, e os furos de
montagem existiam: três maiores no arco superior, dois com anel na região dos flippers e vários de
parafuso ao longo das bordas.

### A mesa em 03/12/2026

![Playfield com os flippers e os divisores de inlane e outlane montados](docs/assets/playfield-com-mecanismos.jpg)

Os dois flippers estão montados no fim da mesa, com os divisores de inlane e outlane posicionados ao
lado de cada um, e a mesa já está inclinada sobre a rampa de madeira, com a bola em jogo. É a primeira
vez que o caminho da bola até o dreno existe de verdade.

![Os flippers sendo acionados com a bola em jogo](docs/assets/pinball-em-funcionamento.gif)

Os flippers rebatendo a bola. O acionamento é mecânico, pelo botão e pela haste de cada lado, que
fazem parte do próprio mecanismo impresso.

## Rodando o drop target

O drop target é o único mecanismo com software. Na Raspberry Pi, com o overlay de PWM já configurado:

```bash
cd software/drop-target
make
sudo ./drop_target
```

O passo a passo completo, com a ligação do servo e da chave, o overlay e a calibração dos ângulos,
está em [`software/drop-target/README.md`](software/drop-target/README.md).

## Mecânica

Todos os modelos são paramétricos, em [OpenSCAD](https://openscad.org/), com os STL prontos para
fatiar. O índice está em [`mecanica/modelos-3d`](mecanica/modelos-3d/README.md).

| Mecanismo | Pasta |
|---|---|
| Flipper, versão 5, lados esquerdo e direito | [`flipper`](mecanica/modelos-3d/flipper/) |
| Divisores de inlane e outlane | [`divisores-inlane-outlane`](mecanica/modelos-3d/divisores-inlane-outlane/) |
| Pé telescópico articulado | [`pe-telescopico-articulado`](mecanica/modelos-3d/pe-telescopico-articulado/) |
| Lançador (plunger) | [`pinball-plunger`](mecanica/modelos-3d/pinball-plunger/README.md) |
| Drop target, com simulação do ciclo | [`drop-target`](mecanica/modelos-3d/drop-target/README.md) |

O histórico das peças da equipe anterior, as dificuldades relatadas e as recomendações de impressão
estão em [`docs/04-mecanica.md`](docs/04-mecanica.md).

## Projeto eletrônico da equipe anterior

O esquemático de 2025/2, com Raspberry Pi, expansores PCF8574, drivers L293D e solenoides, não foi
montado e não é usado nos mecanismos atuais. A documentação dele, incluindo os erros encontrados no
esquemático, está preservada em [`eletronica-2025-2`](eletronica-2025-2/README.md).

## Organização do repositório

```
PJI-II-Pinball/
├── mecanica/
│   └── modelos-3d/         modelos em OpenSCAD, um diretório por mecanismo
├── software/
│   └── drop-target/        acionamento do drop target em C
├── docs/                   documento de mecânica e fotos da mesa
├── eletronica-2025-2/      projeto eletrônico da equipe anterior, preservado como referência
└── README.md
```
