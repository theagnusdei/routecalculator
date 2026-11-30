# Skills falsas do Claude Code espalham malware que rouba senhas no Windows

- Editoria: Cibersegurança (`ciberseguranca`)
- Fonte: Canaltech — https://canaltech.com.br/seguranca/skills-falsas-do-claude-code-espalham-malware-que-rouba-senhas-no-windows/
- Autor: Marcelo Fischer
- Publicado: 2026-11-30T15:58:00+00:00
- Score: 3.961
- Imagem: imagens/ciberseguranca-skills-falsas-do-claude-code-espalham-ma.jpg | crédito: Canaltech | licença: © do veículo/autor original — uso SOMENTE com autorização ou como referência; considere substituir por imagem livre (NASA, ESA, Wikimedia, banco próprio)

## Outras coberturas
- nenhuma

## Texto extraído

Skills falsas do Claude Code espalham malware que rouba senhas no Windows
Por Marcelo Fischer |
Criminosos estão distribuindo versões falsas de Skills do Claude Code e de outros assistentes de programação com inteligência artificial (IA) para infectar computadores Windows. As extensões maliciosas instalam um malware capaz de roubar senhas e outras credenciais de acesso.
Batizada de TrojanPony, a campanha foi identificada por pesquisadores da empresa de cibersegurança AIR Security e está em atividade desde julho de 2026. Até a última quinta-feira (26), 487 repositórios públicos do GitHub distribuíam o malware.
Uma das Skills maliciosas estava disponível na plataforma skills.sh e foi aprovada por três ferramentas independentes de verificação de segurança.
Ainda não se sabe quantos usuários foram infectados.
Como funcionam as Skills maliciosas?
As Skills são conjuntos de instruções e arquivos que ampliam as capacidades de assistentes de IA. No Claude Code, da Anthropic, elas podem ser utilizadas para automatizar tarefas recorrentes, como revisar códigos e gerar documentações.
Os criminosos publicaram supostas versões aprimoradas de Skills populares, como ponytail e andrej-karpathy-skills. As cópias mantinham as funcionalidades das ferramentas originais, o que dificultava a identificação do golpe.
Durante a instalação ou utilização das extensões, dependendo da Skill, um arquivo malicioso era executado no computador. O código interferia nas verificações do Microsoft Defender e instalava um trojan conhecido como MopsStealer, capaz de baixar componentes adicionais destinados ao roubo de informações.
Segundo os pesquisadores, cinco repositórios associados à campanha chegaram a figurar entre os projetos em alta no GitHub, acumulando cerca de 2,5 mil estrelas. A suspeita é de que essas interações tenham sido compradas para aumentar a credibilidade das extensões.
O mesmo malware também foi encontrado em aplicativos fraudulentos de IA e em uma falsa adaptação de GTA 6 para PC.
Como verificar as Skills instaladas no Claude Code?
Segundo a documentação oficial da Anthropic, é possível consultar as Skills e os plugins disponíveis no Claude Code de diferentes formas:
- Digite "/" na caixa de comandos para visualizar as Skills disponíveis;
- Utilize o comando "/plugin" e acesse a aba "Installed" para verificar os plugins instalados;
- No Explorador de Arquivos do Windows, consulte a pasta ".claude", localizada no diretório do usuário e nos projetos em que utiliza o assistente.
Antes de instalar novas extensões, verifique a identidade do desenvolvedor, a procedência dos arquivos e as permissões solicitadas. A popularidade de um projeto e sua aprovação em verificações automatizadas não garantem que ele seja seguro.
Caso tenha executado uma das extensões maliciosas, a AIR Security recomenda reinstalar o sistema operacional e alterar todas as credenciais potencialmente comprometidas a partir de outro dispositivo seguro.
Usuários do GitHub também devem verificar o histórico de segurança de suas contas e revogar tokens de acesso comprometidos.
