# Placas de vídeo da Gigabyte estão travando por causa das luzes RGB

- Editoria: Hardware (`hardware`)
- Fonte: Canaltech — https://canaltech.com.br/hardware/placas-de-video-da-gigabyte-estao-travando-por-causa-das-luzes-rgb/
- Autor: Raphael Giannotti
- Publicado: 2026-12-01T18:08:00+00:00
- Score: 5.055
- Imagem: imagens/hardware-placas-de-video-da-gigabyte-estao-travan.jpg | crédito: Canaltech | licença: © do veículo/autor original — uso SOMENTE com autorização ou como referência; considere substituir por imagem livre (NASA, ESA, Wikimedia, banco próprio)

## Outras coberturas
- nenhuma

## Texto extraído

Placas de vídeo da Gigabyte estão travando por causa das luzes RGB
Por Raphael Giannotti |
Quando pensamos em stuttering em jogos de PC, logo culpamos o hardware: falta memória RAM ou de vídeo, ou a CPU não dá conta. Acontece que, às vezes, aplicativos podem ser os culpados. Criadores de conteúdo chineses descobriram que o software de controle de LED RGB da Gigabyte causa quedas de desempenho quando envia um comando para a iluminação da placa de vídeo.
A investigação começou quando um espectador do canal chinês 51972, na plataforma Bilibili, relatou engasgos recorrentes em uma máquina equipada com o processador AMD Ryzen 7 9800X3D e uma placa de vídeo GeForce da Gigabyte. A suspeita inicial recaiu sobre uma falha ligada à arquitetura 3D V-Cache da AMD, fenômeno apelidado pela comunidade local de "AMDip". No entanto, ao clonar o armazenamento do usuário e testar um hardware idêntico, os pesquisadores notaram que os picos de latência no tempo de quadro ocorriam em sincronia exata com as mudanças de animação dos LEDs e da tela integrada da GPU.
A raiz do gargalo estava em um conflito entre o aplicativo Gigabyte Control Center (GCC) e o driver NVIDIA GeForce Game Ready 595.71. Essa atualização da NVIDIA alterou a sequência do pipeline de renderização e acabou prejudicando a comunicação entre o GCC e o microcontrolador responsável por gerenciar os efeitos visuais da placa, provocando microtravamentos a cada atualização de cor enviada.
Solução com IA e demissão da equipe de software
Para confirmar e resolver o problema, a equipe do canal utilizou engenharia reversa assistida por inteligência artificial para modificar o código do Gigabyte Control Center e acelerar a execução dos comandos de iluminação, o que eliminou imediatamente os engasgos nos testes. Ao entrar em contato com a Gigabyte para reportar o defeito e oferecer a correção, o criador foi informado por um representante na China de que a fabricante já havia demitido toda a equipe responsável pelo desenvolvimento do GCC devido ao alto volume de reclamações acumuladas sobre o aplicativo.
De acordo com o Uniko's Hardware, a Gigabyte afirmou já ter corrigido a falha internamente nas compilações mais recentes do software, como a versão 26.11.19.01 listada em sua página de suporte, e confirmou que desenvolve uma nova ferramenta dedicada para substituir o atual controle RGB das GPUs na próxima geração. Enquanto a atualização não chega a todos os usuários, a recomendação para quem enfrenta engasgos em placas da marca é desativar a iluminação ou utilizar alternativas de código aberto, como o OpenRGB.
