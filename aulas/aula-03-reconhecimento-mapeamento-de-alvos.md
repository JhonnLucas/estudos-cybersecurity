
# Aula 3: Como Hackers Mapeiam o Alvo Antes de Atacar (Recon)

- **Curso:** Solyd - Introdução ao Hacking e Pentest 3.0
- **Módulo:** Introdução ao Hacking
- **Data:** 03/12/2026

---

## 🎯 Resumo Objetivo

A aula apresentou a etapa de reconhecimento (Recon), que consiste em coletar o máximo de informações possíveis sobre um alvo antes de iniciar os testes de segurança. Foram abordadas técnicas de reconhecimento passivo e ativo, consultas DNS, Google Hacking, identificação de tecnologias e descoberta de diretórios e subdomínios.

## 📖 Conceitos Principais

- **Reconhecimento (Recon):** Etapa do Pentest em que o profissional coleta informações sobre o alvo para entender sua estrutura, identificar possíveis pontos de entrada e definir onde concentrar os testes de segurança.

- **Reconhecimento Passivo:** Consiste em coletar informações sem interagir diretamente com os sistemas do alvo. Utiliza fontes públicas, como pesquisas no Google, registros de domínio, certificados SSL, repositórios do GitHub e redes sociais.

- **Reconhecimento Ativo:** Envolve interagir diretamente com o alvo por meio de requisições, consultas, varreduras e outras técnicas. Pode gerar alertas nos sistemas de defesa, provocar bloqueios e até causar impactos na aplicação. Deve ser realizado somente com autorização e dentro do escopo definido.

- **Google Hacking (Google Dorking):** Técnica que utiliza operadores e filtros avançados do Google para realizar pesquisas mais específicas e encontrar informações indexadas, como painéis administrativos, arquivos de configuração, backups e documentos expostos.

  **Principais operadores:**
  - `site:` Restringe a pesquisa a um domínio específico.
  - `inurl:` Procura palavras dentro das URLs indexadas.
  - `intitle:` Pesquisa palavras presentes nos títulos das páginas.
  - `filetype:` Filtra resultados por tipo de arquivo.
  - `intext:` Procura palavras dentro do conteúdo das páginas.

- **WHOIS:** Ferramenta utilizada para consultar informações públicas sobre o registro de domínios e endereços IP, como registrador, datas de registro e informações de contato disponíveis.

- **DNS (Domain Name System):** Sistema responsável por traduzir nomes de domínio em endereços IP, funcionando como uma espécie de agenda telefônica da internet.

- **DIG:** Ferramenta utilizada para realizar consultas DNS e obter informações sobre os registros de um domínio.

  **Principais tipos de registros:**
  - **A:** Associa um domínio a um endereço IPv4.
  - **MX:** Informa os servidores responsáveis pelo recebimento de e-mails do domínio.
  - **TXT:** Armazena informações em formato de texto, podendo incluir configurações de autenticação de e-mail, como SPF.

- **AXFR (Zone Transfer):** Mecanismo utilizado para transferir informações de uma zona DNS entre servidores. Quando configurado incorretamente, pode permitir que terceiros obtenham registros de DNS, incluindo informações sobre subdomínios e outros ativos.

- **Subdomínios:** São divisões de um domínio principal que podem hospedar diferentes aplicações e serviços. São importantes durante o reconhecimento porque podem revelar sistemas antigos, painéis administrativos e aplicações que não recebem a mesma atenção de segurança que o site principal.

- **crt.sh:** Serviço que permite consultar certificados SSL/TLS publicados em registros públicos, ajudando a identificar subdomínios associados a um domínio.

- **Fingerprint de Tecnologias:** Processo de identificação das tecnologias utilizadas por uma aplicação, como servidores web, frameworks, sistemas de gerenciamento de conteúdo e serviços de proteção. Conhecer essas tecnologias ajuda a pesquisar vulnerabilidades conhecidas.

- **WAF (Web Application Firewall):** Firewall voltado para aplicações web, utilizado para monitorar e bloquear requisições consideradas maliciosas, como tentativas de SQL Injection e XSS.

- **Fuzzing:** Técnica que consiste em testar diferentes entradas, caminhos, parâmetros ou nomes para identificar comportamentos inesperados e recursos que não estão visíveis normalmente.

- **Wordlist:** Lista de palavras utilizada por ferramentas de força bruta para testar possíveis nomes de diretórios, arquivos, subdomínios ou parâmetros.

- **Directory Listing:** Configuração de servidor web que permite visualizar a lista de arquivos e diretórios de uma pasta. Quando exposta indevidamente, pode revelar informações sensíveis.

## 💻 Comandos / Ferramentas Utilizadas

### 1. Google Hacking / Google Dorking

Operadores utilizados nas pesquisas avançadas:

| Operador | Função |
|---|---|
| `site:` | Restringe a pesquisa a um domínio. |
| `inurl:` | Procura termos presentes na URL. |
| `intitle:` | Procura termos no título da página. |
| `filetype:` | Filtra resultados por extensão de arquivo. |
| `intext:` | Procura termos dentro do conteúdo da página. |

### 2. WHOIS

Consulta informações públicas sobre domínios e endereços IP.

```bash
whois alvo.com
```

### 3. Consultas DNS com DIG

```bash
dig alvo.com
```

Consulta os registros DNS de um domínio.

```bash
dig alvo.com A
```

Consulta o registro A, que informa o endereço IPv4 associado ao domínio.

```bash
dig alvo.com MX
```

Consulta os servidores responsáveis pelo recebimento de e-mails.

```bash
dig alvo.com TXT
```

Consulta os registros TXT, que podem conter informações como configurações SPF.

**Consulta de transferência de zona (AXFR):**

```bash
dig @servidor-dns alvo.com AXFR
```

Consulta a transferência de zona DNS utilizando um servidor específico. Seu funcionamento depende de autorização e de uma configuração que permita essa transferência.

### 4. Identificação de Tecnologias com WHATWEB

```bash
whatweb https://alvo.com
```

Tenta identificar as tecnologias utilizadas por uma aplicação web, analisando características como cabeçalhos HTTP e conteúdo HTML.

### 5. Enumeração de Subdomínios

**crt.sh:** Serviço web utilizado para consultar certificados SSL/TLS e identificar possíveis subdomínios.

**Subfinder:** Ferramenta que automatiza a descoberta de subdomínios a partir de diferentes fontes.

```bash
subfinder -d alvo.com
```

O parâmetro `-d` informa o domínio que será utilizado na pesquisa.

### 6. Fuzzing com FFUF

Ferramenta utilizada para descobrir diretórios, arquivos e outros caminhos que não estão visíveis diretamente em uma aplicação.

**Estrutura básica de utilização:**

```bash
ffuf -w wordlist.txt -u https://alvo.com/FUZZ
```

| Parâmetro | Função |
|---|---|
| `-w` | Define a Wordlist utilizada nos testes. |
| `-u` | Define a URL do alvo. |
| `FUZZ` | Marcador substituído pelas palavras da Wordlist durante os testes. |

**Outras ferramentas mencionadas:**

- **DIRB:** Ferramenta voltada para descoberta de diretórios e arquivos.
- **Gobuster:** Ferramenta utilizada para enumeração de diretórios, arquivos e subdomínios.
- **DirBuster:** Ferramenta com interface gráfica para descoberta de diretórios.
- **Wappalyzer:** Extensão de navegador que identifica tecnologias utilizadas por aplicações web.
- **Nmap:** Ferramenta de varredura de redes, mencionada como exemplo de reconhecimento ativo.

## 🛡️ Visão de Segurança (Ataque vs. Defesa)

- **Como funciona o risco/ataque:** Informações expostas publicamente, subdomínios esquecidos, tecnologias desatualizadas, arquivos sensíveis e diretórios com listagem habilitada podem facilitar o trabalho de pessoas mal-intencionadas. Uma configuração incorreta de DNS também pode expor informações sobre a infraestrutura.

- **Como proteger/mitigar:** Revisar as informações e os arquivos publicados, remover conteúdos sensíveis, restringir o acesso a diretórios, corrigir configurações de DNS, manter tecnologias atualizadas e utilizar mecanismos de proteção como WAF. Também é importante monitorar requisições suspeitas e revisar periodicamente os ativos expostos.

## 📌 Principais Aprendizados

1. O reconhecimento é uma etapa essencial do Pentest, pois permite conhecer o alvo antes de iniciar os testes.
2. O reconhecimento passivo utiliza fontes públicas sem interação direta com o alvo.
3. O reconhecimento ativo envolve comunicação com os sistemas e pode gerar alertas ou impactos.
4. O Google Dorking permite encontrar informações que já estão indexadas pelos mecanismos de busca.
5. WHOIS e DIG ajudam a obter informações sobre domínios e registros DNS.
6. A enumeração de subdomínios pode revelar aplicações e serviços esquecidos.
7. Ferramentas como WHATWEB e Wappalyzer ajudam a identificar as tecnologias utilizadas por uma aplicação.
8. O FFUF permite descobrir diretórios e arquivos por meio de fuzzing.
9. Informações expostas indevidamente podem facilitar a identificação de vulnerabilidades.

---

**Observação de segurança:** Todas as técnicas de reconhecimento ativo, enumeração e fuzzing devem ser utilizadas somente em ambientes próprios, laboratórios ou alvos com autorização expressa e dentro do escopo permitido.
