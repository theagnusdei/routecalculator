# Por que GTA 6 não roda a 60 FPS nos consoles atuais? Entenda os limites técnicos

- Editoria: Hardware (`hardware`)
- Fonte: Canaltech — https://canaltech.com.br/games/por-que-gta-6-nao-roda-a-60-fps-nos-consoles-atuais/
- Autor: Raphael Giannotti
- Publicado: 2026-11-29T12:30:03+00:00
- Score: 5.566
- Imagem: imagens/hardware-por-que-gta-6-nao-roda-a-60-fps-nos-cons.jpg | crédito: Canaltech | licença: © do veículo/autor original — uso SOMENTE com autorização ou como referência; considere substituir por imagem livre (NASA, ESA, Wikimedia, banco próprio)

## Outras coberturas
- nenhuma

## Texto extraído

Por que GTA 6 não roda a 60 FPS nos consoles atuais? Entenda os limites técnicos
Por Raphael Giannotti • Editado por Jones Oliveira |
A confirmação de que GTA 6 roda travado a 30 FPS nos consoles da geração atual, incluindo até mesmo o PlayStation 5 Pro, gerou frustração entre jogadores acostumados aos modos de desempenho a 60 FPS. No entanto, longe de ser preguiça de otimização ou capricho estético, essa trava é consequência direta da limitação de hardware lançada em 2020 frente à ambição técnica da Rockstar Games.
Diferente de jogos lineares que dependem principalmente da placa de vídeo para desenhar cenários estáticos, um mundo aberto super denso como o de GTA 6 esbarra em gargalos severos de CPU, largura de banda e iluminação em tempo real. A seguir, detalhamos os principais fatores técnicos que impedem o jogo de dobrar sua taxa de quadros nos consoles atuais.
1. Gargalo da CPU AMD Zen 2
O principal motivo para a trava de 30 FPS não está na GPU, mas sim no processador. Tanto o PlayStation 5 quanto o Xbox Series X|S utilizam CPUs baseadas na arquitetura AMD Zen 2, lançada originalmente para PCs em 2019, operando com clocks limitados entre 3,5 GHz e 3,8 GHz para manter o consumo térmico sob controle.
Em um jogo de mundo aberto da escala de GTA 6, a CPU precisa calcular a cada quadro a rotina de inúmeros NPCs com inteligência artificial complexa, o fluxo dinâmico de tráfego, deformação de veículos, física de água, vento e o gerenciamento de draw calls (instruções enviadas para a GPU desenhar cada objeto). Quando a CPU leva cerca de 20 a 25 milissegundos para processar a lógica de um único quadro, torna-se matematicamente impossível atingir os 60 FPS, que exigem que cada frame seja concluído em no máximo 16,6 milissegundos.
2. Nada de 60 FPS nem no PS5 Pro
Muitos jogadores esperavam que o PlayStation 5 Pro entregasse um modo a 60 FPS graças ao salto gráfico expressivo de sua GPU e ao upscaling via PSSR. Contudo, a Sony manteve exatamente o mesmo processador Zen 2 de 8 núcleos do modelo base, oferecendo apenas um modo opcional que eleva o clock em cerca de 10% (chegando a 3,85 GHz).
Na prática, ganhar 10% de frequência de CPU está muito longe de dobrar a capacidade de processamento necessária para sustentar 60 quadros por segundo constantes. Como a carga pesada de GTA 6 está na simulação do mundo e não apenas na contagem de pixels na tela, o poder gráfico extra do PS5 Pro acaba sendo direcionado para entregar maior resolução nativa, melhores reflexos via Ray Tracing e mais estabilidade nos 30 FPS.
3. Ray Tracing é a base de GTA 6
Nos jogos da geração passada, o Ray Tracing era tratado como um efeito opcional: bastava desligá-lo no menu para recuperar metade do desempenho e alcançar 60 FPS. Em GTA 6, a evolução da engine RAGE utiliza iluminação global por Ray Tracing (RTGI) como parte fundamental da direção de arte e da construção do cenário.
Em vez de criar mapas de luz pré-calculados (chamados de "baked lighting") para cada horário do dia e condição climática, o jogo calcula o "rebote" da luz solar, letreiros de neon e faróis em tempo real. Como toda a geometria e atmosfera foram projetadas em torno dessa iluminação dinâmica, não existe uma versão simplificada pronta para ser ativada em um modo desempenho sem descaracterizar o visual do jogo ou exigir um trabalho extra monumental de iluminação manual.
4. Streaming de dados e densidade de geometria
A densidade visual de GTA 6 exige que o console carregue e descarregue texturas de altíssima resolução, modelos de personagens detalhados e vegetação complexa em alta velocidade enquanto o jogador atravessa o mapa em veículos velozes ou aeronaves, o que torna a situação ainda mais complexa.
Embora os SSDs NVMe do PS5 e do Xbox Series X sejam extremamente rápidos, descompactar esses assets em tempo real e enviá-los pela memória unificada (que possui 16 GB compartilhados entre sistema, CPU e GPU) consome ciclos preciosos de processamento e largura de banda. Dobrar a taxa de quadros exigiria alimentar o pipeline gráfico duas vezes mais rápido sob exatamente o mesmo teto de memória e banda, elevando o risco de travamentos durante deslocamentos rápidos pelo mapa.
5. Rockstar e seu foco no realismo
Por fim, existe uma escolha clara de design que acompanha a Rockstar desde o lançamento de GTA 4 e 5 no PlayStation 3 e Xbox 360 e de Red Dead Redemption 2 no PS4 e Xbox One. O estúdio sempre opta por empurrar a complexidade da simulação, a física e o realismo visual até o limite absoluto do hardware disponível na geração atual, travando o desempenho em 30 FPS estáveis com bom frame pacing.
Dessa forma, GTA 6 para PS5 e Xbox Series estabelece o teto técnico máximo que o hardware de 2020 consegue suportar em termos de escala e imersão, deixando os modos a 60 FPS ou taxas superiores reservados para a versão de PC, onde CPUs modernas com arquiteturas muito mais recentes e maior IPC (instruções por ciclo) conseguem vencer o gargalo de simulação. No caso dos consoles, quem sabe no PlayStation 6 ou Xbox Helix.
