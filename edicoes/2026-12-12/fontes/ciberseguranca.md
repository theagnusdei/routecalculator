# Hackers mantêm acesso a servidores Windows mesmo após atualização

- Editoria: Cibersegurança (`ciberseguranca`)
- Fonte: Olhar Digital — https://olhardigital.com.br/2026/12/11/seguranca/hackers-mantem-acesso-a-servidores-windows-mesmo-apos-atualizacao/
- Autor: Rodrigo Mozelli
- Publicado: 2026-12-12T01:31:33+00:00
- Score: 4.342
- Imagem: imagens/ciberseguranca-hackers-mantem-acesso-a-servidores-windo.jpg | crédito: Olhar Digital | licença: © do veículo/autor original — uso SOMENTE com autorização ou como referência; considere substituir por imagem livre (NASA, ESA, Wikimedia, banco próprio)

## Outras coberturas
- nenhuma

## Texto extraído

Uma vulnerabilidade crítica em sistemas Windows está sendo explorada em larga escala por dezenas de grupos de hackers. Batizada de NemesIIS e identificada como CVE-2026-142748, a falha permite invadir servidores, roubar credenciais e instalar programas maliciosos, incluindo mineradores de criptomoedas e ransomware.
A Microsoft disponibilizou uma correção na terça-feira (8), como parte de seu ciclo mensal de atualizações de segurança. No entanto, pesquisadores alertam que milhares de organizações já podem ter sido comprometidas — e que algumas talvez ainda não tenham percebido a invasão.
A vulnerabilidade afeta o Microsoft IIS ASP.NET, tecnologia baseada no .NET Framework utilizada por desenvolvedores para criar aplicações personalizadas. A falha recebeu pontuação 9,8 em uma escala de gravidade que vai até dez.
O problema foi descoberto pela empresa de segurança Searchlight Security, que utilizou modelos Daybreak, da OpenAI, para analisar a segurança do IIS.
Ataques começaram poucas horas após a correção
- Segundo a Ars Technica, invasores começaram a explorar a vulnerabilidade poucas horas depois da disponibilização da atualização da Microsoft;
- Uma primeira onda de ataques utilizou o Artex, uma estrutura de inteligência artificial (IA) voltada à automação de operações ofensivas. Cerca de oito horas depois, uma segunda onda ganhou força com a divulgação pública de códigos de exploração e ferramentas de identificação de sistemas vulneráveis;
- Desde então, pesquisadores identificaram dezenas de grupos envolvidos nos ataques, que atingiram milhares de organizações;
- Will Dormann, analista sênior de vulnerabilidades da empresa de segurança Tharros, classificou a situação como muito grave. Segundo ele, servidores ASP.NET que ainda não receberam a correção podem ser explorados, e ferramentas públicas já permitem executar os ataques de maneira confiável;
- O especialista também alertou que sistemas que não foram atualizados desde o dia 8 deveriam ser considerados potencialmente comprometidos.
Hackers roubam credenciais e instalam ransomware
Os pesquisadores identificaram diferentes objetivos nas invasões associadas à NemesIIS. Entre eles estão:
- Roubo de credenciais: invasores conseguem obter informações secretas utilizadas para acessar ambientes de computação em nuvem e avançar para outros sistemas. Em alguns casos, essa movimentação pode ocorrer em apenas 15 minutos;
- Instalação de malware: foram encontrados programas personalizados, ferramentas de controle remoto e mineradores de criptomoedas;
- Manutenção do acesso: alguns invasores tentam deixar mecanismos de acesso persistente nos servidores, permitindo que continuem atuando mesmo depois da instalação da correção;
- Ataques de ransomware: pesquisadores identificaram diferentes famílias desse tipo de malware, incluindo a Mallox.
Uma das estratégias mais preocupantes é justamente a manutenção do acesso aos sistemas invadidos. Mesmo quando uma organização instala a atualização da Microsoft, arquivos maliciosos deixados pelos invasores podem continuar ativos e permitir novas ações.
Leia mais:
- Ciberataques: já tem país recomendando que você tenha conta em mais de um banco
- Hacker encontra falhas em sistemas de seis países e expõe dados de autoridades e empresários
- Bill Gates prevê ataques cibernéticos semanais com avanço da IA
Mais de três mil servidores já foram afetados
Na manhã de quinta-feira (10), pesquisadores da empresa de segurança Huntress informaram que mais de três mil servidores, distribuídos por 2.724 organizações atendidas pela companhia, haviam sido afetados.
A empresa também identificou invasores substituindo tentativas iniciais de reconhecimento por ferramentas mais sofisticadas, incluindo mecanismos de acesso remoto que podem operar diretamente na memória dos sistemas.
Em uma das investigações, pesquisadores encontraram um programa malicioso que utilizava um contrato inteligente na rede Ethereum para obter o endereço de seu servidor de comando e controle. A técnica é conhecida como EtherHiding.
O caso ilustra como os invasores estão recorrendo a diferentes recursos para manter o controle sobre máquinas comprometidas e dificultar a identificação das atividades maliciosas.
Atualização do Windows não garante que a ameaça desapareceu
A recomendação dos pesquisadores é que administradores instalem imediatamente a correção disponibilizada pela Microsoft e também investiguem os sistemas em busca de sinais de invasão.
Isso porque a atualização corrige a vulnerabilidade, mas não necessariamente remove os mecanismos de acesso que hackers já tenham instalado. Uma organização pode, portanto, continuar comprometida mesmo depois de atualizar seus servidores.
A Ars Technica destaca que os administradores devem examinar registros e outros indicadores de atividade suspeita para identificar possíveis invasões.
