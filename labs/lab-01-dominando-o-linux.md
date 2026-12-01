
# Lab 01: Dominando o Linux

- **Curso:** Solyd - Introdução ao Hacking e Pentest 3.0
- **Módulo:** Introdução ao Hacking
- **Tipo:** Laboratório prático
- **Data:** 01/12/2026

---

## 🎯 Objetivo

Praticar os principais comandos do terminal Linux, desenvolvendo habilidades de navegação entre diretórios, localização de arquivos, identificação de permissões e manipulação de conteúdos codificados.

O desafio consiste em acessar uma máquina Linux remotamente por SSH e encontrar três flags no formato `Solyd{...}`, utilizando apenas o terminal.

## 🖥️ Ambiente Utilizado

- **Sistema operacional:** Kali Linux (máquina utilizada para acessar o ambiente).
- **Sistema remoto:** Linux Ubuntu.
- **Acesso:** SSH (Secure Shell).
- **Diretório inicial:** `/home/ubuntu`.
- **Objetivo:** Encontrar três flags espalhadas pelo sistema.

**Observação:** As credenciais e o endereço de acesso ao servidor foram omitidos por serem informações confidenciais.

---

## 🔍 Desafio 1: Encontrando a primeira flag

**Objetivo:** Localizar um arquivo escondido na pasta pessoal do usuário, que possui um nome incomum.

### Procedimento

1. Após acessar o servidor por SSH, comecei verificando minha localização no sistema.
2. Utilizei `ls` para visualizar os arquivos e diretórios disponíveis.
3. Em seguida, utilizei `ls -la` para listar também os arquivos ocultos.
4. Explorei os arquivos encontrados utilizando o comando `cat` para visualizar seus conteúdos.

Durante a busca, encontrei algumas particularidades:

- **Case Sensitive:** O Linux diferencia letras maiúsculas de minúsculas. Portanto, `flag` e `FLAG` são nomes diferentes.
- **Espaços nos nomes:** Para acessar arquivos com espaços no nome, é necessário utilizar aspas ou a barra invertida (`\`) antes dos espaços.
- **Nome começando com hífen:** Encontrei um arquivo chamado `-flag`. Ao tentar utilizar `cat -flag`, o terminal interpretou o hífen como uma opção do comando, causando um erro.

Para resolver, utilizei:

```bash
cat -- -flag
```

O `--` indica que as opções do comando terminaram e que o próximo argumento deve ser interpretado como nome de arquivo.

**Resultado:** Primeira flag encontrada.

---

## 🔍 Desafio 2: Localizando um arquivo por características

**Objetivo:** Encontrar um arquivo específico dentro de `/var/challenge`, utilizando três características fornecidas pelo desafio.

### Informações do arquivo

- **Diretório:** `/var/challenge`
- **Proprietário (Owner):** `flagkeeper`
- **Tamanho:** 1337 bytes.
- **Permissões:** `640`.

### Procedimento

1. Acessei o diretório `/var/challenge` utilizando `cd`.
2. Utilizei `ls` e `ls -la` para visualizar os arquivos e diretórios disponíveis.
3. Explorei algumas pastas, mas percebi que existiam muitos arquivos e seria necessário utilizar filtros para encontrar o arquivo correto.
4. Consultei a documentação do comando `find` utilizando:

```bash
find --help
```

5. Comecei filtrando os arquivos pelo proprietário:

```bash
find /var/challenge -user flagkeeper
```

6. Depois, adicionei o filtro de permissões:

```bash
find /var/challenge -user flagkeeper -perm 640
```

7. Por último, adicionei o filtro de tamanho:

```bash
find /var/challenge -user flagkeeper -perm 640 -size 1337c
```

### Entendendo os parâmetros

| Parâmetro | Função |
|---|---|
| `/var/challenge` | Diretório onde a busca será realizada. |
| `-user flagkeeper` | Filtra arquivos pertencentes ao usuário informado. |
| `-perm 640` | Procura arquivos com exatamente essas permissões. |
| `-size 1337c` | Procura arquivos com tamanho de 1337 bytes. |

**Observação:** A letra `c` no parâmetro `-size` indica que o tamanho será considerado em bytes.

Depois de aplicar todos os filtros, o comando retornou o arquivo que correspondia às características solicitadas. Utilizei `cat` no caminho encontrado para visualizar seu conteúdo.

**Resultado:** Segunda flag encontrada.

---

## 🔍 Desafio 3: Decodificando a terceira flag

**Objetivo:** Encontrar a terceira flag em um arquivo cujo conteúdo está codificado em Base64.

### Localização do arquivo

```bash
/opt/data/payload.txt
```

### Procedimento

1. Primeiro, utilizei `cat` para visualizar o conteúdo do arquivo:

```bash
cat /opt/data/payload.txt
```

2. Percebi que o conteúdo estava em um formato aparentemente embaralhado. O próprio desafio informou que se tratava de uma codificação Base64.

3. Para entender melhor o funcionamento da ferramenta, consultei sua documentação:

```bash
base64 --help
```

4. Identifiquei que o parâmetro `-d` (decode) permite decodificar conteúdos em Base64.

5. Para decodificar diretamente o conteúdo do arquivo, utilizei:

```bash
cat /opt/data/payload.txt | base64 -d
```

### Entendendo os comandos

| Comando / Parâmetro | Função |
|---|---|
| `cat` | Exibe o conteúdo do arquivo. |
| `base64` | Ferramenta para codificar e decodificar conteúdos em Base64. |
| `-d` | Ativa o modo de decodificação. |
| `|` | Encaminha a saída de um comando para a entrada de outro. |

**Resultado:** O conteúdo foi decodificado e a terceira flag foi encontrada.

---

## 💻 Comandos e Ferramentas Utilizadas

| Comando | Aplicação no laboratório |
|---|---|
| `ssh` | Acesso remoto ao servidor Linux. |
| `pwd` | Identificar o diretório atual. |
| `ls` | Listar arquivos e diretórios. |
| `ls -la` | Exibir arquivos, inclusive ocultos, com detalhes. |
| `cd` | Navegar entre diretórios. |
| `cd ..` | Voltar ao diretório anterior na hierarquia. |
| `cat` | Ler o conteúdo de arquivos. |
| `find` | Localizar arquivos utilizando filtros. |
| `chmod` | Consultar e modificar permissões de arquivos. |
| `base64` | Codificar ou decodificar conteúdos. |
| `grep` | Filtrar textos por palavras ou padrões. |
| `--help` | Consultar as opções de utilização de um comando. |

---

## 🧠 Principais Aprendizados

1. **Acesso remoto:** Aprendi a acessar uma máquina Linux por SSH e trabalhar diretamente em seu terminal.
2. **Navegação:** Utilizei `pwd`, `ls` e `cd` para me localizar e navegar pela estrutura de diretórios.
3. **Arquivos ocultos:** Aprendi a utilizar `ls -la` para encontrar arquivos que não aparecem em uma listagem comum.
4. **Case Sensitive:** Entendi que o Linux diferencia letras maiúsculas e minúsculas nos nomes dos arquivos.
5. **Nomes especiais:** Aprendi a lidar com espaços e nomes de arquivos que começam com hífen.
6. **Busca avançada:** Utilizei `find` para localizar arquivos com base em proprietário, permissões e tamanho.
7. **Permissões:** Reforcei o entendimento sobre as permissões de arquivos no Linux.
8. **Base64:** Aprendi a identificar e decodificar conteúdos utilizando o comando `base64 -d`.
9. **Pipe:** Pratiquei a conexão entre comandos, encaminhando a saída de um para a entrada de outro.

## 🏁 Conclusão

O laboratório permitiu colocar em prática os conhecimentos iniciais de Linux, mostrando como navegar por um sistema, localizar arquivos específicos e interpretar seus conteúdos.

Também foi possível perceber a importância de conhecer bem o terminal antes de avançar para atividades de segurança ofensiva e Pentest.

