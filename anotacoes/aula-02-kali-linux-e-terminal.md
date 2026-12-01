
# Aula 2: Como Instalar o Kali Linux - Dominando o Terminal

- **Curso:** Solyd - Introdução ao Hacking e Pentest 3.0
- **Módulo:** Introdução ao Hacking
- **Data:** 30/12/2026

---

## 🎯 Resumo Objetivo

A aula apresentou o Kali Linux e sua instalação em uma máquina virtual, além de introduzir os principais comandos do terminal Linux. O objetivo é aprender a controlar o sistema sem depender de uma interface gráfica, navegando entre diretórios, manipulando arquivos, pesquisando informações e trabalhando com permissões.

## 📖 Conceitos Principais

- **Kali Linux:** Distribuição Linux voltada para segurança da informação e testes de invasão (Pentest). Possui centenas de ferramentas utilizadas em atividades de análise e testes de segurança, muitas delas já instaladas e configuradas.

- **Por que utilizar o Kali Linux?** Não é obrigatório utilizá-lo para realizar atividades de hacking. É possível trabalhar com segurança ofensiva em outros sistemas, como Windows, Linux e macOS. O mais importante é o conhecimento do profissional. O Kali se destaca por reunir diversas ferramentas voltadas para Pentest.

- **Virtualização:** Tecnologia que permite executar um sistema operacional dentro de outro computador, utilizando um software que simula os componentes de hardware de uma máquina física.

- **Máquina Virtual (VM):** Computador virtual criado por um software de virtualização, permitindo instalar e executar outro sistema operacional sem precisar alterar o sistema principal.

- **Ferramentas de Virtualização:**
  - **VirtualBox:** Gratuito e relativamente simples de utilizar.
  - **VMware:** Ferramenta robusta de virtualização, com versões gratuitas e pagas, dependendo do produto.
  - **UTM:** Alternativa de virtualização para macOS, especialmente em computadores com processadores Apple Silicon (M1, M2 e M3).
  - **VMware Fusion:** Outra opção para virtualização no macOS.

- **Instalação do Kali Linux em uma Máquina Virtual:**
  1. Acessar o site oficial do VirtualBox e baixar o instalador.
  2. Baixar a imagem pré-configurada do Kali Linux compatível com o virtualizador escolhido.
  3. Descompactar o arquivo baixado, caso esteja em formato ZIP.
  4. Abrir o arquivo da máquina virtual no VirtualBox.
  5. Ajustar as configurações da máquina virtual, como memória RAM e outros recursos.
  6. Iniciar a máquina virtual.

- **Estrutura de Diretórios do Linux:**
  - `/` : Diretório raiz do sistema, onde toda a estrutura de arquivos está organizada.
  - `/home/kali`: Diretório pessoal do usuário comum chamado kali.
  - `/root`: Diretório pessoal do superusuário (administrador).
  - `/etc`: Armazena arquivos de configuração do sistema e de serviços.
  - `/var`: Armazena arquivos variáveis, como logs, caches e outros dados de serviços.
  - `/tmp`: Diretório utilizado para armazenar arquivos temporários, que podem ser removidos automaticamente pelo sistema.

- **Usuário Comum e Superusuário (Root):**
  - **Usuário comum:** Possui permissões limitadas, podendo acessar e modificar apenas os arquivos e recursos autorizados.
  - **Root:** É o superusuário do Linux, com privilégios administrativos para realizar praticamente qualquer operação no sistema.

- **Permissões de Arquivos no Linux:** As permissões determinam quem pode ler, modificar ou executar um arquivo. Elas são divididas em três grupos:
  1. **Dono (Owner):** Usuário proprietário do arquivo.
  2. **Grupo (Group):** Usuários pertencentes ao grupo associado ao arquivo.
  3. **Outros (Others):** Demais usuários do sistema.

  Cada grupo pode possuir três tipos de permissões:
  - `r` (Read): Leitura - valor 4.
  - `w` (Write): Escrita - valor 2.
  - `x` (Execute): Execução - valor 1.
  - `-`: Indica ausência daquela permissão.

  **Valores das permissões:**

  | Valor | Permissão | Significado |
  |---|---|---|
  | 7 | `rwx` | Leitura, escrita e execução |
  | 6 | `rw-` | Leitura e escrita |
  | 5 | `r-x` | Leitura e execução |
  | 4 | `r--` | Somente leitura |
  | 0 | `---` | Nenhuma permissão |

  A soma dos valores determina a permissão de cada grupo. Por exemplo, `755` significa que o dono possui todas as permissões, enquanto o grupo e os outros usuários podem apenas ler e executar.

## 💻 Comandos / Ferramentas Utilizadas

### Navegação entre diretórios

| Comando | Função |
|---|---|
| `pwd` | Mostra o caminho do diretório atual. |
| `ls` | Lista os arquivos e diretórios do local atual. |
| `ls -la` | Lista todos os arquivos, incluindo ocultos, com detalhes. |
| `cd Downloads/` | Acessa o diretório Downloads. |
| `cd ..` | Volta um nível na estrutura de diretórios. |
| `cd ~` | Acessa diretamente o diretório pessoal do usuário. |
| `cd /` | Acessa o diretório raiz do sistema. |

### Manipulação de arquivos e diretórios

| Comando | Função |
|---|---|
| `cat arquivo` | Exibe o conteúdo de um arquivo. |
| `touch arquivo.txt` | Cria um arquivo vazio, caso ele não exista. |
| `mkdir pasta` | Cria um novo diretório. |
| `cp arquivo.txt destino/` | Copia um arquivo para outro local. |
| `cp -r pasta pasta2` | Copia um diretório e seu conteúdo. |
| `mv arquivo.txt destino/` | Move um arquivo para outro local. |
| `mv antigo.txt novo.txt` | Renomeia um arquivo. |
| `nano arquivo.txt` | Abre um arquivo para edição no terminal. |

### Consulta e busca de informações

| Comando | Função |
|---|---|
| `find / -name "*.conf"` | Procura arquivos com a extensão `.conf` em todo o sistema. |
| `grep root arquivo.txt` | Procura a palavra `root` dentro de um arquivo. |
| `man grep` | Abre o manual de utilização do comando grep. |
| `find --help` | Exibe informações de ajuda sobre o comando find. |
| `cat /etc/passwd` | Exibe o arquivo que contém informações sobre as contas de usuários do sistema. |

### Gerenciamento de permissões

O comando `chmod` permite modificar as permissões de arquivos e diretórios.

| Comando | Permissão resultante | Significado |
|---|---|---|
| `chmod 700 arquivo` | `rwx------` | Somente o dono possui todas as permissões. |
| `chmod 755 arquivo` | `rwxr-xr-x` | O dono pode fazer tudo; os demais podem ler e executar. |
| `chmod 777 arquivo` | `rwxrwxrwx` | Todos possuem todas as permissões. |
| `chmod +x arquivo` | Adiciona execução | Habilita a permissão de execução para o arquivo. |

**Observação:** Evite utilizar `chmod 777` sem necessidade, pois isso concede permissões amplas a todos os usuários.

### Canais de comunicação e Pipe

Todo processo no Linux trabalha com três canais padrão de comunicação:

| Número | Canal | Função |
|---|---|---|
| 0 | `stdin` | Entrada padrão de dados. |
| 1 | `stdout` | Saída padrão de dados. |
| 2 | `stderr` | Saída padrão de erros. |

- **Pipe (`|`):** Permite conectar a saída padrão de um comando à entrada padrão de outro, possibilitando combinar comandos e criar operações mais complexas.

**Exemplo:**

```bash
cat /etc/passwd | grep root
```

Nesse exemplo:
1. `cat /etc/passwd` exibe o conteúdo do arquivo de usuários.
2. O pipe (`|`) envia essa saída para o próximo comando.
3. `grep root` filtra e exibe somente as linhas que contêm a palavra `root`.

## 🛡️ Visão de Segurança (Ataque vs. Defesa)

- **Como funciona o risco/ataque:** Permissões configuradas incorretamente podem permitir que usuários não autorizados acessem, modifiquem ou executem arquivos. Além disso, arquivos de configuração, logs e informações de usuários podem revelar dados importantes sobre o sistema e ajudar na identificação de possíveis vulnerabilidades.

- **Como proteger/mitigar:** Configurar corretamente as permissões de arquivos e diretórios, evitar o uso desnecessário do superusuário (root), proteger arquivos de configuração e monitorar logs do sistema. Também é importante limitar os privilégios de cada usuário de acordo com sua necessidade.

## 📌 Principais Aprendizados

1. O Kali Linux é uma distribuição voltada para segurança da informação, mas não é obrigatório para trabalhar com hacking.
2. A virtualização permite executar outros sistemas operacionais dentro de uma máquina virtual.
3. O terminal Linux permite controlar o sistema por meio de comandos, sem depender do mouse.
4. Conhecer a estrutura de diretórios facilita a navegação e a localização de arquivos importantes.
5. As permissões `r`, `w` e `x` determinam o nível de acesso dos usuários aos arquivos.
6. Comandos como `find`, `grep`, `chmod` e `nano` são importantes para administrar e analisar sistemas Linux.
7. O uso de pipes permite conectar comandos e realizar operações mais complexas.
