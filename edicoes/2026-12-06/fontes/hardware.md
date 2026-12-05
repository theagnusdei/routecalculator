# AMD FSR vs NVIDIA DLSS: entenda como a geração de quadros multiplica o FPS nos jogos

- Editoria: Hardware (`hardware`)
- Fonte: Canaltech — https://canaltech.com.br/hardware/amd-fsr-vs-nvidia-dlss-como-geracao-de-quadros-multiplica-fps-nos-jogos/
- Autor: Raphael Giannotti
- Publicado: 2026-12-05T15:00:00+00:00
- Score: 5.781
- Imagem: imagens/hardware-amd-fsr-vs-nvidia-dlss-entenda-como-a-ge.jpg | crédito: Canaltech | licença: © do veículo/autor original — uso SOMENTE com autorização ou como referência; considere substituir por imagem livre (NASA, ESA, Wikimedia, banco próprio)

## Outras coberturas
- nenhuma

## Texto extraído

AMD FSR vs NVIDIA DLSS: entenda como a geração de quadros multiplica o FPS nos jogos
Por Raphael Giannotti • Editado por Jones Oliveira |
Nos últimos anos, a corrida por mais desempenho nos jogos de PC deixou de depender exclusivamente do poder bruto de rasterização das placas de vídeo para se apoiar cada vez mais em algoritmos avançados de software e inteligência artificial. Hoje, duas siglas dominam as configurações gráficas de qualquer lançamento moderno: AMD FSR e NVIDIA DLSS.
Embora ambas tenham nascido com o foco em reconstrução de imagem (o famoso upscaling), renderizando o jogo em uma resolução interna menor para reconstruí-la para a resolução nativa do monitor, o verdadeiro multiplicador de taxas de quadros veio com a geração de quadros. Vamos entender como cada empresa aborda essa técnica, quais gerações de hardware são suportadas e qual é o impacto real na latência.
Como funciona a geração de quadros?
Em um pipeline tradicional de renderização, a CPU prepara os dados da cena e a GPU desenha cada quadro completo do zero antes de enviá-lo para o monitor. A geração de quadros altera essa lógica: em vez de fazer com que a placa de vídeo calcule toda a geometria, sombras e iluminação de cada frame novo, algoritmos analisam dois quadros reais consecutivos, mapeiam os vetores de movimento dos objetos e da câmera e sintetizam quadros intermediários inteiramente novos.
Isso permite contornar inclusive gargalos pesados de processador. Mesmo quando a CPU está no limite preparando a simulação de um mundo aberto, a GPU consegue inserir quadros gerados entre os frames reais, dobrando ou até quadruplicando a contagem final de FPS em qualquer jogo suportado.
NVIDIA DLSS: núcleos dedicados e Multi Frame Generation
A abordagem da NVIDIA sempre apostou na aceleração dedicada por hardware através dos Tensor Cores presentes nas placas GeForce RTX. Enquanto o DLSS 3 inaugurou a geração de quadros por IA na série RTX 40 (criando um quadro gerado para cada quadro renderizado tradicionalmente), a evolução para o DLSS 4 e, principalmente, DLSS 4.5 para as RTX 50 introduziu o Multi Frame Generation (gerador de múltiplos quadros), capaz de integrar até cinco quadros intermediários a partir de um único frame real.
Essa exclusividade a nível de hardware traz vantagens claras em estabilidade temporal e qualidade de imagem, reduzindo ghosting em objetos rápidos, partículas e elementos de interface. Por outro lado, o DLSS funciona apenas em placas GeForce RTX, e o recurso de MFG exige a arquitetura Blackwell (até o momento) para funcionar.
AMD FSR: flexível e para todos
A AMD seguiu o caminho oposto no início, apostando em soluções de código aberto baseadas em otimizações a nível de software que não exigiam núcleos dedicados de IA. Com o FSR 3 e 3.1, a empresa democratizou a geração de quadros, permitindo que placas Radeon antigas e até mesmo GPUs concorrentes (como as GTX e RTX da série 20 e 30) ganhassem fôlego extra em dezenas de títulos.
Com a chegada das placas Radeon RX 9000 e da arquitetura RDNA 4, a empresa deu uma guinada importante com o FSR 4, passando a utilizar aprendizado de máquina acelerado por hardware para melhorar a qualidade de imagem e a estabilidade dos quadros gerados. Mesmo mantendo opções compatíveis com gerações anteriores, a implementação moderna da AMD aproximou bastante a fidelidade visual da solução da rival NVIDIA, mantendo uma integração mais amigável para os desenvolvedores.
Latência e o piso mínimo de FPS
Apesar de multiplicar os números no contador de taxa de FPS, a geração de quadros não faz milagres quando o desempenho real da placa de vídeo é baixo demais. Para implementar um quadro intermediário, o sistema precisa primeiro segurar o próximo quadro real para comparar o movimento entre ambos e esse processo adiciona um atraso natural entre o comando no mouse ou controle e a resposta na tela (o input lag).
Para compensar esse atraso, tanto o DLSS quanto o FSR exigem o uso conjunto de tecnologias de redução de latência: o NVIDIA Reflex do lado verde e o AMD Anti-Lag 2 do lado vermelho. Ainda assim, a geração de quadros só entrega uma experiência realmente fluida e responsiva quando o jogo já roda nativamente (ou apenas com upscaling) na casa dos 50 a 60 FPS base. Ativar o recurso sobre uma taxa base de 25 ou 30 FPS resulta em uma imagem visualmente rápida, mas com controles pesados e artefatos visíveis na tela.
Qual escolher na hora de configurar seus jogos?
Na prática, a escolha entre AMD FSR e NVIDIA DLSS é definida pela placa de vídeo instalada no seu gabinete, mas a forma de extrair o melhor de ambas segue o mesmo princípio técnico. Se você possui uma placa GeForce RTX recente, o DLSS entrega hoje a reconstrução mais limpa e a maior multiplicação de quadros, especialmente em jogos pesados com Ray Tracing ou Path Tracing ativados.
Já para quem utiliza placas Radeon ou modelos mais antigos que não contam com suporte às tecnologias proprietárias da NVIDIA, o AMD FSR, combinado ao recurso via driver (AFMF) quando o jogo não traz suporte nativo, continua sendo uma ferramenta indispensável. Em ambos os casos, lembre-se de priorizar a taxa base antes de ativar o multiplicador e deixe o recurso desligado em partidas competitivas online, onde cada milissegundo de tempo de resposta conta mais do que a fluidez visual.
