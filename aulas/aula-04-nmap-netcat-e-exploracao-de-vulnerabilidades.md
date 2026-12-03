
# Aula 4 – Do Scan à Invasão: Dominando Nmap, Netcat e Exploits

- **Curso:** Solyd - Introdução ao Hacking e Pentest 3.0
- **Módulo:** Introdução ao Hacking
- **Data:** 03/12/2026

## 1. Objetivos da aula

- Analisar redes e identificar portas abertas.
- Dominar o Nmap e suas principais opções.
- Identificar serviços e suas versões.
- Encontrar vulnerabilidades conhecidas em serviços.
- Conhecer o Netcat e suas funcionalidades.
- Entender como funciona a exploração de vulnerabilidades.

> **Atenção:** A partir desta aula, são apresentados testes que interagem diretamente com sistemas e serviços. Essas atividades devem ser realizadas somente em laboratórios próprios ou em ambientes para os quais você tenha autorização explícita.

## 2. Nmap

O **Nmap (Network Mapper)** é uma das ferramentas de scan de rede mais conhecidas e utilizadas na segurança ofensiva.

Ele permite identificar portas abertas, mapear redes, descobrir serviços e obter informações que podem ajudar na identificação de vulnerabilidades.

### Principais funcionalidades

- Port Scanning: identificação de portas abertas, fechadas ou filtradas.
- Mapeamento de redes: descoberta de hosts e serviços presentes em uma rede.
- Detecção de serviços e versões: identificação dos programas que estão executando nas portas.
- Testes de segurança: utilização de scripts para verificar informações e possíveis problemas de configuração.

## 3. O que são portas?

Uma porta é um ponto de comunicação utilizado pelos serviços de uma máquina.

Podemos imaginar um endereço IP como um prédio comercial. Dentro dele existem diferentes estabelecimentos, cada um com uma porta de entrada específica.

Na rede, funciona de maneira semelhante: um servidor possui um endereço IP e diferentes serviços podem utilizar portas para receber conexões.

Existem 65.535 portas TCP e 65.535 portas UDP disponíveis para comunicação.

### Portas mais conhecidas

| Porta | Serviço |
|---|---|
| 21 | FTP |
| 22 | SSH |
| 25 | SMTP |
| 53 | DNS |
| 80 | HTTP |
| 443 | HTTPS |
| 3306 | MySQL |
| 8080 | HTTP alternativo / Proxy |

Essas portas são convenções. Um serviço pode ser configurado para funcionar em uma porta diferente da normalmente utilizada.

## 4. Protocolos de rede

Os protocolos definem regras para a comunicação entre dispositivos.

### TCP

O TCP (Transmission Control Protocol) é um protocolo orientado à conexão. Antes da transmissão dos dados, os dispositivos estabelecem uma conexão.

Uma das suas principais características é o **Three-Way Handshake**, ou aperto de mão de três vias.

#### Three-Way Handshake

1. **SYN:** o cliente solicita o início da conexão.
2. **SYN-ACK:** o servidor responde confirmando que recebeu a solicitação.
3. **ACK:** o cliente confirma a resposta e a conexão é estabelecida.

### UDP

O UDP (User Datagram Protocol) é diferente do TCP porque não exige o estabelecimento de uma conexão antes do envio dos dados.

É um protocolo mais simples, que não oferece as mesmas garantias de entrega e ordenação do TCP.

### ARP

O ARP (Address Resolution Protocol) é utilizado em redes locais para descobrir o endereço físico (MAC) associado a um endereço IP.

## 5. Como funciona o Port Scanning?

O Nmap envia pacotes para as portas do alvo e analisa as respostas recebidas para identificar o estado de cada uma.

No scan TCP SYN, por exemplo, o Nmap envia um pacote com a flag SYN e observa a resposta.

### Três estados importantes

| Estado | Resposta | Significado |
|---|---|---|
| Open (aberta) | SYN-ACK | Existe um serviço aceitando conexões naquela porta. |
| Closed (fechada) | RST | A máquina respondeu, mas não existe um serviço aceitando conexões naquela porta. |
| Filtered (filtrada) | Sem resposta ou mensagem de bloqueio | Não foi possível determinar se a porta está aberta ou fechada, possivelmente por causa de um firewall. |

**Observação:** A ausência de resposta não significa necessariamente que o servidor está desligado. Pode existir um firewall ou outro mecanismo filtrando os pacotes.

## 6. Principais comandos do Nmap

### Scan simples

```bash
nmap IP_DO_ALVO
```

Realiza uma verificação das 1.000 portas TCP mais comuns por padrão.

### Identificação de serviços e versões

```bash
nmap -sV IP_DO_ALVO
```

Tenta identificar quais serviços estão funcionando nas portas encontradas e suas respectivas versões.

### Execução de scripts padrão

```bash
nmap -sC IP_DO_ALVO
```

Executa os scripts padrão do Nmap para obter informações adicionais sobre os serviços.

### Combinar detecção de versão e scripts

```bash
nmap -sV -sC IP_DO_ALVO
```

Combina a identificação de versões com a execução dos scripts padrão.

### Escolher as portas do scan

```bash
nmap -p 80 IP_DO_ALVO
```

Verifica somente a porta 80.

```bash
nmap -p 21,22,80,443 IP_DO_ALVO
```

Verifica as portas especificadas.

```bash
nmap -p 1-1000 IP_DO_ALVO
```

Verifica as portas de 1 até 1000.

```bash
nmap -p- IP_DO_ALVO
```

Verifica todas as portas TCP de 1 até 65.535.

### Alterar a velocidade do scan

```bash
nmap -T4 IP_DO_ALVO
```

A opção `-T` controla o modelo de temporização do scan.

- `-T0`: extremamente lento.
- `-T1`: muito lento.
- `-T2`: mais lento.
- `-T3`: padrão.
- `-T4`: mais rápido.
- `-T5`: extremamente rápido.

Scans mais rápidos podem aumentar a chance de perder respostas em redes instáveis ou sobrecarregar serviços.

### Desativar a descoberta de host

```bash
nmap -Pn IP_DO_ALVO
```

Faz o Nmap ignorar a etapa inicial de descoberta de host e tentar realizar o scan diretamente.

Isso pode ser útil quando o alvo bloqueia solicitações de ping ou outros métodos de descoberta.

## 7. Netcat (NC)

O **Netcat** é conhecido como o canivete suíço das redes.

É uma ferramenta pequena e versátil que permite abrir conexões entre dois dispositivos e enviar dados por meio delas.

### Principais funcionalidades

- Abrir conexões TCP.
- Criar um servidor TCP para receber conexões.
- Enviar e receber dados entre máquinas.
- Testar a comunicação entre portas.
- Realizar verificações de conectividade.

### Criando um servidor TCP

Em um terminal, podemos executar:

```bash
nc -lvnp 4444
```

O comando cria um serviço aguardando conexões na porta 4444.

### Conectando ao servidor

Em outro terminal:

```bash
nc IP_DA_MAQUINA 4444
```

Depois de estabelecida a conexão, é possível enviar mensagens de um terminal para o outro.

Isso demonstra como uma conexão TCP permite a troca de dados entre dois pontos.

### Acessando um serviço HTTP com Netcat

O Netcat também permite estabelecer uma conexão diretamente com um servidor web.

Exemplo de conexão com um servidor HTTP:

```bash
nc scanme.nmap.org 80
```

Após estabelecer a conexão, é necessário enviar uma requisição HTTP para receber uma resposta do servidor.

Isso demonstra que o Netcat consegue interagir diretamente com serviços de rede, sem precisar de um navegador.

## 8. Identificação de vulnerabilidades

Depois de identificar as portas abertas, o próximo passo é descobrir quais serviços estão funcionando e suas versões.

Essas informações ajudam a pesquisar vulnerabilidades conhecidas.

### Exemplo apresentado na aula

Durante o laboratório, foram encontrados serviços como:

- FTP na porta 21.
- HTTP na porta 80.
- SSH em uma porta alternativa.

A análise revelou dois pontos importantes:

**FTP anônimo:** o servidor permitia acesso utilizando o usuário `anonymous`, sem exigir uma credencial convencional. Isso possibilitava listar e acessar arquivos disponibilizados pelo serviço.

**Apache 2.4.49:** a versão identificada estava associada a uma vulnerabilidade conhecida, relacionada a Path Traversal e possível execução remota de comandos (RCE), dependendo das condições de exploração.

### Conceitos importantes

- **Exploit:** código ou técnica utilizada para explorar uma vulnerabilidade.
- **CVE:** identificador público utilizado para catalogar vulnerabilidades conhecidas.
- **Path Traversal:** falha que pode permitir acessar arquivos e diretórios fora do local permitido pela aplicação.
- **RCE (Remote Code Execution):** execução de comandos ou código em um sistema remoto.
- **FTP Anonymous:** configuração que permite acesso ao FTP sem uma conta individual convencional.

### Onde pesquisar vulnerabilidades?

- Google: pesquisa de versões de serviços e vulnerabilidades.
- GitHub: projetos e códigos de demonstração de exploits.
- Exploit Database: banco de dados de exploits conhecidos.

Um ponto importante é que encontrar uma versão vulnerável não garante que o sistema possa ser explorado. É necessário verificar as condições da falha e a configuração do serviço.

## 9. Acesso remoto por SSH

O SSH (Secure Shell) permite estabelecer uma conexão remota segura com outro computador.

O acesso normalmente utiliza um usuário e uma senha ou uma chave de autenticação.

### Conexão em uma porta específica

```bash
ssh usuario@IP_DO_ALVO
```

Quando o SSH funciona em uma porta diferente da padrão, podemos utilizar:

```bash
ssh -p 222 usuario@IP_DO_ALVO
```

A opção `-p` permite especificar a porta utilizada pelo serviço SSH.

## 10. Principais aprendizados

- O Nmap é uma ferramenta essencial para reconhecimento e análise de redes.
- As portas permitem que diferentes serviços funcionem em uma mesma máquina.
- O TCP utiliza o Three-Way Handshake para estabelecer conexões.
- O Nmap identifica portas abertas, fechadas e filtradas.
- A opção `-sV` permite identificar serviços e suas versões.
- A opção `-sC` executa scripts padrão do Nmap.
- O Netcat permite estabelecer conexões e trocar dados entre dispositivos.
- A identificação de versões ajuda na pesquisa de vulnerabilidades conhecidas.
- Exploits podem ser utilizados para demonstrar e testar o impacto de vulnerabilidades.
- O SSH permite acessar máquinas remotamente.

**Resumo:** Nesta aula, avançamos do reconhecimento para a análise ativa de serviços. Aprendemos a identificar portas, descobrir versões, pesquisar vulnerabilidades e conhecemos ferramentas como Nmap e Netcat, utilizadas durante atividades de Pentest.
