# Modelos 3D

Modelos em [OpenSCAD](https://openscad.org/) para os mecanismos do pinball. Todas as medidas estão
em milímetros e ficam no início de cada arquivo, ou num `parameters.scad` próprio, para serem
ajustadas antes de imprimir.

| Mecanismo | Pasta | Situação |
|---|---|---|
| Flipper | [`flipper`](flipper/) | versão 5, com os dois lados exportados |
| Divisores de inlane e outlane | [`divisores-inlane-outlane`](divisores-inlane-outlane/) | extrudados do vetor, impressos e instalados |
| Drop target | [`drop-target`](drop-target/README.md) | peças convertidas dos STL de referência, com simulação do ciclo |
| Lançador | [`pinball-plunger`](pinball-plunger/README.md) | pegador impresso; cilindro e alojamento modelados |
| Pé telescópico | [`pe-telescopico-articulado`](pe-telescopico-articulado/) | dianteiro e traseiro exportados, ainda não impressos |

## Flipper

[`flipper/flipper-v5.scad`](flipper/flipper-v5.scad) é a versão atual e reúne o mecanismo completo de
90 mm: pá com canal para borracha, eixo sextavado de 8 mm, base com mancal e batentes, alavanca
inferior, guia frontal, haste de acionamento e botão.

É o único arquivo do flipper: a versão anterior, só do lado esquerdo, foi removida.

O mesmo arquivo atende os dois lados da mesa. Em `lado_flipper`, `"esquerdo"` ou `"direito"` já
ajusta junto as três medidas que mudam com a assimetria do gabinete:

| | esquerdo | direito |
|---|---:|---:|
| Distância lateral | 95,0 mm | 127,0 mm |
| Curso da haste | 110,0 mm | 142,0 mm |
| Posição da guia em X | −55,0 mm | −87,0 mm |

O arquivo abre na montagem, que roda em **View > Animate**. Para inspecionar ou exportar uma peça,
altere `modo_visualizacao` para `"flipper"`, `"eixo"`, `"base"`, `"alavanca"`, `"haste"`,
`"guia_frontal"` ou `"botao"` — as sete peças do mecanismo, cada uma isolada. O modo
`"mesa_impressao"` deita cinco delas na posição de impressão, para fatiar de uma vez; a pá e o eixo
ficam de fora porque pedem orientação própria.

Os STL já exportados estão separados por lado em
[`flipper/export/lado_esquerdo`](flipper/export/lado_esquerdo/) e
[`flipper/export/lado_direito`](flipper/export/lado_direito/), com as sete peças em cada:
`alavanca`, `base_esquerdo` ou `base_direito`, `botao`, `eixo`, `flipper`, `guia_frontal` e `haste`.

Vale saber o que realmente muda de um lado para o outro, porque nem tudo precisa ser impresso duas
vezes:

| Peça | Esquerdo contra direito |
|---|---|
| `botao`, `eixo` | idênticas: a mesma peça serve nos dois lados |
| `flipper` | espelhada, mas a pá é simétrica: a mesma peça serve, girada 180° |
| `base`, `alavanca` | espelhadas e sem simetria própria: são duas impressões, ou um STL espelhado no fatiador |
| `haste` | comprimentos diferentes, 116,5 mm contra 148,5 mm, por causa do curso |
| `guia_frontal` | geometrias diferentes |

## Divisores de inlane e outlane

[`divisores-inlane-outlane`](divisores-inlane-outlane/) tem as duas guias que separam o corredor de
retorno do de perda. Cada uma é o desenho vetorial exportado do Illustrator (`.svg`) extrudado em
18 mm, que é a altura de guia necessária para conter a bola. O `.scad` é curto de propósito: toda a
forma está no `.svg` ao lado, e é lá que ela se altera.

## Pé telescópico

[`pe-telescopico-articulado`](pe-telescopico-articulado/) é o pé que sustenta e inclina o gabinete,
projetado para imprimir sem suporte nenhum. O mesmo arquivo atende as duas posições: em `tipo_pe`,
`"dianteiro"` ou `"traseiro"` já ajusta o comprimento das duas pernas, que é o que define a
inclinação da mesa.

| | dianteiro | traseiro |
|---|---:|---:|
| Perna externa | 70,0 mm | 160,0 mm |
| Perna interna | 90,0 mm | 180,0 mm |

Os STL dos dois estão em [`pe-telescopico-articulado/export`](pe-telescopico-articulado/export/).

## Drop target

O diretório [`drop-target`](drop-target/README.md) tem as três peças imprimíveis convertidas para
OpenSCAD a partir dos STL de referência, com a caixa envolvente idêntica à do original:

| Peça | Envelope |
|---|---:|
| Gaiola | 40 × 85 × 47,5 mm |
| Alvo | 38,4 × 80 × 12,5 mm |
| Braço do servo | 12 × 64,8 × 4 mm |

Os STL prontos para fatiar ficam em [`drop-target/print`](drop-target/print/README.md) e os originais
que serviram de referência em `drop-target/references`, junto com a foto do conjunto montado.

[`drop-target/simulation`](drop-target/simulation/README.md) monta um módulo completo, com servo
SG90, micro-switch e cordão, para conferir o ciclo antes de repetir o conjunto três vezes: a bola
derruba o alvo, o micro-switch abre, o servo recolhe o braço e o cordão levanta o alvo de volta.
O movimento roda em **View > Animate**.

## Lançador

O diretório [`pinball-plunger`](pinball-plunger/README.md) tem as três peças do lançador: o pegador,
o cilindro que fica para dentro da mesa e o alojamento parafusado na parede do gabinete.

O pegador é a peça já impressa. O corpo externo vem do STL de referência sem alteração; o interior
foi refeito para a haste real de 6,1 mm e para um parafuso M4 × 10 que trava a haste. O cilindro e o
alojamento estão modelados e exportados, dimensionados para a mola e a parede do gabinete.

O furo do parafuso é cônico, de 4,20 mm na entrada a 3,80 mm no fundo: o parafuso começa a descer
solto e vai apertando conforme avança. Essa peça já foi impressa uma vez e as medidas atuais vieram
desse teste.

## Como usar

1. Abra o `.scad` do mecanismo no OpenSCAD.
2. `F5` para visualizar, `F6` para renderizar de verdade.
3. Onde houver animação, ative **View > Animate**; ela usa a variável `$t`.
4. Para exportar, selecione a peça no modo de visualização, renderize com `F6` e use
   **File > Export > Export as STL**.

Pela linha de comando, o que evita abrir a interface:

```bash
openscad --export-format binstl -o saida.stl arquivo.scad
```

## Antes de imprimir

Confira as folgas na sua impressora antes de mandar o conjunto todo. Furo em FDM sai menor que o
nominal, e foi exatamente isso que inutilizou a primeira impressão do plunger: o encaixe desenhado
com 6,00 mm não aceitou uma haste de 6,10 mm. Meça uma peça de teste, compare com o nominal e ajuste
o parâmetro de folga antes de gastar filamento na peça inteira.
