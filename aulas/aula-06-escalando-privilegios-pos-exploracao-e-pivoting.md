
# Aula 6 — Escalando Privilégios e Comprometendo a Rede

- **Curso:** Solyd - Introdução ao Hacking e Pentest 3.0
- **Módulo:** Introdução ao Hacking
- **Data:** 04/12/2026

## 1. Introdução à pós-exploração

Depois de explorar uma vulnerabilidade e conseguir acesso a um servidor, começa a etapa de pós-exploração.

Nessa fase, o objetivo é entender o ambiente comprometido, identificar possíveis caminhos para aumentar os privilégios e verificar se existem outros sistemas acessíveis pela máquina invadida.

Os principais assuntos desta aula são:

- Shell reversa e estabilização do acesso.
- Escalação de privilégios até o usuário root.
- Identificação de vulnerabilidades e más configurações internas.
- Pivoting para alcançar outros servidores da rede.
- Compreensão da cadeia completa de um pentest.

## 2. Shell remota: Bind Shell e Reverse Shell

Depois de conseguir uma execução remota de comandos (RCE), é interessante obter uma shell para interagir diretamente com o sistema operacional.

Uma webshell permite executar comandos por meio de uma aplicação web, mas possui limitações. Uma shell remota oferece uma interação mais prática com o terminal.

Existem dois modelos principais:

### Bind Shell

Nesse modelo, o servidor comprometido abre uma porta e fica aguardando uma conexão externa.

O profissional conecta-se diretamente ao servidor para interagir com o terminal.

**Limitação:** firewalls e outras regras de segurança podem bloquear conexões de entrada.

### Reverse Shell (Shell Reversa)

Na shell reversa, o sentido da conexão é invertido: o servidor comprometido inicia uma conexão com a máquina que está recebendo o acesso.

Esse modelo pode funcionar em situações nas quais conexões de entrada são bloqueadas, mas conexões de saída são permitidas.

**Diferença principal:**
- Bind Shell: o profissional se conecta ao servidor.
- Reverse Shell: o servidor se conecta à máquina do profissional.

### Túnel de conexão

No laboratório, a aula apresenta o Bore CLI como uma ferramenta para criar um túnel entre uma porta local e um endereço acessível pela internet.

Também são mencionadas ferramentas como Ngrok e LocalTunnel.

A ideia é permitir que uma conexão externa alcance um serviço que está rodando localmente, sem precisar configurar diretamente uma porta no roteador.

> Em um pentest real, esse tipo de conexão deve ser realizado somente em ambientes autorizados e controlados.

## 3. Escalação de privilégios (Privilege Escalation)

A escalação de privilégios acontece quando um usuário com permissões limitadas consegue alcançar um nível maior de acesso dentro do sistema.

No Linux, o principal objetivo apresentado na aula é chegar ao usuário **root**, que possui privilégios administrativos.

Por exemplo, uma aplicação web pode executar seus processos utilizando o usuário `www-data`. Esse usuário normalmente possui permissões limitadas.

Se for encontrada uma falha de configuração ou vulnerabilidade que permita aumentar os privilégios, pode ser possível chegar ao root.

Com esse nível de acesso, o usuário consegue acessar arquivos e recursos que antes estavam protegidos.

### 3.1. SUID (Set User ID)

O SUID é uma permissão especial do Linux.

Quando um executável possui esse bit ativado, ele pode ser executado com as permissões do proprietário do arquivo, em vez das permissões do usuário que iniciou o programa.

Um exemplo legítimo é o comando `passwd`, que precisa realizar alterações relacionadas às senhas dos usuários.

O problema acontece quando o administrador configura o SUID em um programa que não deveria possuir esse nível de privilégio.

Dependendo do programa e de sua configuração, isso pode criar uma oportunidade de escalação de privilégios.

### 3.2. Má configuração do Sudo

O `sudo` permite que um usuário execute determinados comandos com privilégios de outro usuário, geralmente o root.

O administrador define quais comandos cada usuário pode executar.

Uma configuração inadequada pode liberar um programa aparentemente inofensivo que, dependendo de suas funcionalidades, permita executar outras ações com privilégios elevados.

### 3.3. Capabilities

As capabilities permitem dividir os privilégios administrativos do Linux em permissões menores e específicas.

Em vez de conceder todos os poderes do root a um programa, é possível conceder somente determinadas capacidades.

O problema aparece quando essas permissões são atribuídas de maneira inadequada a um executável.

Uma configuração insegura pode abrir caminhos para aumentar os privilégios dentro do sistema.

### 3.4. Vulnerabilidades no Kernel e em serviços

Outra possibilidade é explorar vulnerabilidades presentes:

- No Kernel do sistema operacional.
- Em serviços que executam com privilégios elevados.
- Em programas desatualizados.
- Em arquivos e configurações com permissões incorretas.

Uma vulnerabilidade em um serviço que roda como root, por exemplo, pode permitir que uma falha seja explorada para obter privilégios administrativos.

Por isso, manter o sistema operacional e os serviços atualizados é fundamental.

## 4. Ferramentas para identificar oportunidades de escalação

A aula apresenta ferramentas que ajudam a encontrar possíveis falhas de configuração e vulnerabilidades em sistemas Linux.

### LinPEAS

O LinPEAS é uma ferramenta de enumeração que analisa o ambiente Linux em busca de possíveis caminhos para escalação de privilégios.

Entre as informações que podem ser identificadas estão:

- Usuários e grupos.
- Permissões de arquivos.
- Binários com SUID.
- Configurações do Sudo.
- Capabilities.
- Tarefas agendadas (cron jobs).
- Versões de serviços e possíveis vulnerabilidades.

A ferramenta destaca resultados que merecem atenção, facilitando a análise do profissional.

### GTFOBins

O GTFOBins é um repositório que reúne informações sobre como determinados binários comuns do Linux podem ser utilizados de maneira inesperada em situações de permissões especiais.

Ele ajuda a compreender os riscos associados a executáveis com SUID, permissões do Sudo e outras configurações.

## 5. Hashes e reutilização de credenciais

Durante a pós-exploração, a aula apresenta outro cenário: a descoberta de informações de autenticação armazenadas no servidor.

No Linux, o arquivo `/etc/shadow` armazena hashes das senhas dos usuários, e não as senhas em texto puro.

### O que é uma hash?

Uma hash é o resultado de uma função matemática que transforma uma informação em uma representação de tamanho determinado.

Ela é diferente de uma criptografia convencional: não foi projetada para ser revertida diretamente ao conteúdo original.

No processo de autenticação, o sistema pode comparar o resultado do processamento da senha informada com o valor armazenado.

### Ataque de força bruta offline

Quando uma hash é obtida, pode ser possível testar diferentes combinações de senhas localmente e verificar se alguma delas corresponde ao valor armazenado.

A aula apresenta duas ferramentas relacionadas a esse processo:

- **John the Ripper:** ferramenta utilizada para testar senhas a partir de hashes.
- **RockYou:** wordlist conhecida que reúne senhas utilizadas em testes de segurança.

A possibilidade de descobrir uma senha depende de fatores como o algoritmo utilizado, a complexidade da senha e os recursos disponíveis.

### Reutilização de credenciais

Um problema importante apresentado no laboratório é o reuso de credenciais.

Isso acontece quando um usuário utiliza a mesma senha em diferentes sistemas.

Se uma credencial for comprometida em um servidor, ela poderá representar um risco para outros serviços que utilizem a mesma autenticação.

A aula também apresenta o conceito de SSO (Single Sign-On), que permite utilizar uma autenticação compartilhada entre diferentes aplicações.

## 6. Pivoting: movimentação pela rede interna

O pivoting é uma técnica utilizada para alcançar sistemas internos por meio de uma máquina que já foi comprometida e que possui acesso a outras partes da rede.

A máquina comprometida passa a funcionar como uma ponte entre o profissional e os serviços internos.

Para entender isso, a aula apresenta uma divisão simplificada da infraestrutura de uma empresa.

### 6.1. As três camadas de rede

**1. Internet**

É a parte externa da infraestrutura, acessível por usuários e sistemas de fora da empresa.

Uma aplicação web pública, por exemplo, pode estar nessa camada de exposição.

**2. DMZ (Zona Desmilitarizada)**

É uma área intermediária que abriga serviços que precisam ser acessíveis pela internet, como:

- Servidores web.
- Servidores de e-mail.
- Servidores DNS.

A DMZ ajuda a separar os serviços públicos da rede interna.

**3. Rede interna**

É onde normalmente estão os sistemas e recursos mais sensíveis da organização:

- Bancos de dados.
- Controladores de domínio.
- Servidores de arquivos.
- Sistemas financeiros.
- Computadores de funcionários.
- Sistemas internos de gerenciamento.

### 6.2. Como funciona o pivoting?

Imagine o seguinte cenário:

1. Um profissional identifica uma vulnerabilidade em um servidor web público.
2. Consegue acesso ao servidor, que está na DMZ.
3. Descobre que esse servidor consegue se comunicar com outros equipamentos da rede interna.
4. Identifica serviços e máquinas que não são acessíveis diretamente pela internet.
5. Utiliza um túnel autorizado para alcançar esses serviços por meio do servidor intermediário.

Assim, o profissional consegue analisar sistemas internos mesmo sem possuir uma conexão direta com eles.

### 6.3. Tunelamento e proxy

Para realizar o pivoting, a aula apresenta o conceito de tunelamento.

O túnel funciona como um intermediário para encaminhar conexões entre redes diferentes.

A aula apresenta o Ligolo-ng como ferramenta para essa finalidade.

Ele utiliza dois componentes principais:

- **Proxy:** executado na máquina do profissional.
- **Agent:** executado na máquina que servirá como ponto de acesso à rede interna.

Depois de estabelecer a conexão entre os componentes, é possível encaminhar o tráfego para alcançar serviços internos.

A aula também demonstra a importância de compreender interfaces de rede, endereços IP, sub-redes e rotas.

## 7. Laboratório The Loop: resumo do cenário

Durante a aula, o instrutor utiliza um laboratório chamado The Loop para demonstrar a cadeia de pós-exploração.

O cenário segue esta sequência:

1. **Identificação da aplicação:** análise do formulário de envio de pautas e da tecnologia utilizada.
2. **Exploração do upload:** demonstração de uma validação inadequada de arquivos.
3. **Execução remota:** obtenção de execução de comandos no servidor.
4. **Shell reversa:** estabelecimento de uma conexão para interagir com o terminal do servidor.
5. **Escalação de privilégios:** análise das permissões e identificação de uma configuração inadequada do Sudo.
6. **Acesso root:** obtenção de privilégios administrativos.
7. **Análise de credenciais:** identificação de uma hash e demonstração de como senhas fracas podem ser descobertas.
8. **Reconhecimento interno:** identificação de outros equipamentos na rede.
9. **Pivoting:** criação de um túnel utilizando Ligolo-ng.
10. **Acesso ao servidor interno:** utilização do caminho criado para alcançar uma aplicação que não estava exposta diretamente à internet.
11. **Nova vulnerabilidade:** identificação de uma falha de Command Injection no serviço interno.

O laboratório demonstra como uma vulnerabilidade inicial pode abrir caminho para o comprometimento de outros sistemas.

## 8. Kill Chain: da descoberta ao comprometimento

Ao final, a aula retoma as etapas que formam a cadeia de um pentest.

| Etapa | Objetivo |
|---|---|
| Coleta de informações | Reunir informações sobre o alvo. |
| Reconhecimento | Identificar tecnologias e possíveis pontos de entrada. |
| Scanning | Mapear portas, serviços e equipamentos. |
| Identificação de vulnerabilidades | Encontrar falhas e configurações inseguras. |
| Exploração | Validar e explorar vulnerabilidades autorizadas. |
| Obtenção de acesso | Conseguir acesso ao sistema. |
| Pós-exploração | Analisar o ambiente após o acesso inicial. |
| Escalação de privilégios | Verificar se é possível obter permissões maiores. |
| Pivoting | Avaliar o acesso a outros sistemas da rede interna. |

## 9. Principais ferramentas e conceitos da aula

| Ferramenta / Conceito | Finalidade |
|---|---|
| Bind Shell | Modelo em que o servidor aguarda uma conexão. |
| Reverse Shell | Modelo em que o servidor inicia a conexão. |
| Bore CLI | Criação de túneis entre portas locais e externas. |
| SUID | Permissão especial de executáveis no Linux. |
| Sudo | Execução de comandos com permissões elevadas. |
| Capabilities | Divisão de privilégios em capacidades específicas. |
| LinPEAS | Enumeração de possíveis caminhos para escalação. |
| GTFOBins | Referência sobre o uso de binários em contextos de permissões especiais. |
| John the Ripper | Teste de senhas a partir de hashes. |
| RockYou | Wordlist utilizada em testes de senhas. |
| Ligolo-ng | Ferramenta para tunelamento e pivoting. |
| SSO | Autenticação compartilhada entre aplicações. |

## 10. O que ficou de aprendizado

- A obtenção de acesso inicial não significa que o pentest terminou.
- A shell reversa permite uma interação mais completa com o sistema comprometido.
- A escalação de privilégios busca identificar caminhos para sair de um usuário limitado e alcançar permissões maiores.
- SUID, Sudo e Capabilities podem representar riscos quando configurados incorretamente.
- Ferramentas como LinPEAS ajudam a identificar possíveis problemas de configuração.
- O armazenamento inadequado de senhas e o reuso de credenciais podem comprometer outros sistemas.
- O pivoting permite alcançar serviços internos por meio de uma máquina intermediária.
- Uma falha em um servidor público pode representar um risco para toda a infraestrutura quando não existem controles adequados de segurança.

**Observação:** todas as técnicas de pós-exploração, escalação de privilégios e pivoting devem ser praticadas somente em laboratórios próprios ou ambientes com autorização explícita.
