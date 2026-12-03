[Voltar ao índice](../README.md)

# 04. Mecânica

Todos os modelos editáveis do projeto estão em
[`mecanica/modelos-3d`](../mecanica/modelos-3d/README.md), em OpenSCAD, com as medidas no início de
cada arquivo. Este documento explica o papel de cada mecanismo na máquina e o que a fabricação
cobra; o README daquela pasta é que traz as medidas, os modos de visualização e como exportar.

## 4.1 Situação dos mecanismos

| Mecanismo | Pasta | Situação |
|---|---|---|
| Flipper | [`flipper`](../mecanica/modelos-3d/flipper/) | Versão 5, sete peças por lado, exportado e impresso |
| Divisores de inlane e outlane | [`divisores-inlane-outlane`](../mecanica/modelos-3d/divisores-inlane-outlane/) | Extrudados do vetor, impressos e instalados |
| Drop target | [`drop-target`](../mecanica/modelos-3d/drop-target/README.md) | Impresso e montado sob o playfield, com o servo ligado à Raspberry Pi |
| Lançador | [`pinball-plunger`](../mecanica/modelos-3d/pinball-plunger/README.md) | Pegador impresso; cilindro e alojamento modelados e exportados |
| Pé telescópico do gabinete | [`pe-telescopico-articulado`](../mecanica/modelos-3d/pe-telescopico-articulado/) | Modelado e exportado, dianteiro e traseiro |
| Bumpers, injetor e repositor | — | Ainda não modelados |

O gabinete mede 45 × 90 cm e o playfield já está decorado, com a arte montada em camadas de MDF
recortadas.

## 4.2 Função de cada peça

**Estrutura da mesa.** A base inclinada onde tudo acontece. A inclinação, tipicamente entre 6 e 7
graus nas máquinas comerciais, é o que faz a bola descer em direção aos flippers e define o ritmo do
jogo. Uma inclinação pequena deixa o jogo lento, e uma grande torna a bola difícil de controlar. É
o pé telescópico que ajusta esse ângulo, e por isso ele é dimensionado diferente na frente e atrás.

**Flippers.** Os batedores acionados pelo jogador. Cada um é uma pá girando em torno de um eixo,
movida por uma solenoide. O jogador aperta o botão, a solenoide puxa a haste, a alavanca gira o eixo
sextavado e a pá rebate a bola. É o único elemento sob controle direto do jogador, e por isso o mais
sensível a atraso de resposta. O mecanismo não é simétrico: o gabinete tem larguras diferentes dos
dois lados, e o curso da haste muda junto.

**Divisores de inlane e outlane.** As guias que separam o corredor de retorno do corredor de perda,
na parte baixa da mesa. São elas que decidem se uma bola que escapou do flipper volta para o jogo ou
cai no dreno, e por isso definem boa parte da dificuldade.

**Drop target.** O alvo que cai quando a bola bate nele e precisa ser levantado de volta. A queda é
detectada por uma chave de fim de curso e o alvo é reerguido por um servo. É o único mecanismo que
já tem software próprio rodando; ver [03. Software](../eletronica-2025-2/03-software.md).

**Bumpers.** Obstáculos circulares que repelem a bola ativamente. Quando a bola encosta, um contato
mecânico fecha, o software detecta e aciona a solenoide do bumper, que empurra a bola de volta ao
campo. São a principal fonte de pontos e de movimento imprevisível.

**Injetor de bolas.** Coloca a bola em jogo no começo de cada rodada. Uma solenoide empurra a bola
pela rampa lateral até o campo. O pegador do lançador é a parte manual desse caminho.

**Repositor de bolas.** Recolhe a bola que cai entre os flippers e a devolve ao ponto de injeção,
para a rodada seguinte. Sem essa peça, seria necessário abrir a mesa para recuperar a bola a cada
bola perdida.

## 4.3 O que a impressão 3D cobra

Essas são as armadilhas que já custaram peça refeita neste projeto, e que vão reaparecer em cada
mecanismo novo.

**Furo em FDM sai menor que o nominal.** Foi exatamente isso que inutilizou a primeira impressão do
pegador do lançador: o encaixe desenhado com 6,00 mm não aceitou uma haste de 6,10 mm. Imprima uma
peça de teste, meça, compare com o nominal e só então mande a peça inteira.

**Peças que individualmente conferem podem não encaixar.** A tolerância de impressão é da ordem de
alguns décimos de milímetro, e furos e pinos precisam de folga proposital no desenho, não no
acabamento.

**Modelo baixado pronto é feito para outra mesa.** As medidas raramente batem, e adaptar costuma dar
mais trabalho do que parametrizar do zero. É a razão de os mecanismos daqui estarem em OpenSCAD, com
as medidas expostas no alto do arquivo.

**Peça que sofre impacto quebra em PLA.** Um flipper recebe impacto repetido, e PLA com preenchimento
baixo e camadas na direção errada quebra rápido. Para essas peças vale PETG, mais tenaz, ao custo de
ser um pouco mais difícil de imprimir. Orientação de impressão e preenchimento importam mais aqui do
que em peça estática.

## 4.4 Recomendações para a continuidade

Versionar sempre o arquivo editável junto com o exportado. Um `.stl` sozinho não se ajusta: se a
medida estiver errada, a peça precisa ser remodelada do zero.

Registrar os parâmetros de impressão que funcionaram: material, altura de camada, preenchimento e
orientação. Sem isso, cada reimpressão é uma nova rodada de tentativa e erro.

Fotografar a montagem em cada etapa. É o registro mais barato e mais útil que existe para quem for
remontar depois, e resolve dúvidas que nenhum desenho responde.

Medir e anotar a inclinação final da mesa. Ela afeta diretamente a jogabilidade e, se a mesa precisar
ser desmontada, é a primeira coisa que se perde.

---

Anterior: [03. Software](../eletronica-2025-2/03-software.md) ·
Próximo: [05. Pendências e roadmap](../eletronica-2025-2/05-pendencias-e-roadmap.md)
