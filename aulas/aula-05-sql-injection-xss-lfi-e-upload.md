
# Aula 5 – Sua Primeira Invasão WEB: SQL Injection, XSS, LFI e Shell Upload

- **Curso:** Solyd - Introdução ao Hacking e Pentest 3.0
- **Módulo:** Introdução ao Hacking
- **Data:** 04/12/2026

## 1. Objetivos da aula

Conhecer e entender três grupos de vulnerabilidades comuns em aplicações web:

- **SQL Injection:** manipulação de consultas ao banco de dados.
- **XSS (Cross-Site Scripting):** execução de código JavaScript no navegador de outros usuários.
- **Upload e LFI:** exploração de falhas no envio e na inclusão de arquivos, podendo levar à execução de comandos no servidor.

A aula também apresenta como o navegador se comunica com o servidor e como as aplicações processam as informações enviadas pelos usuários.

## 2. Como funciona uma aplicação web?

Grande parte das aplicações web utiliza um banco de dados para armazenar informações.

Por exemplo, em uma loja virtual, o banco pode armazenar:

- Usuários e senhas.
- Produtos e preços.
- Pedidos e pagamentos.
- Informações de clientes.

Uma das linguagens utilizadas para conversar com bancos de dados é a **SQL (Structured Query Language)**.

### Principais comandos SQL

| Comando | Função |
|---|---|
| SELECT | Consultar informações. |
| INSERT | Inserir novos registros. |
| UPDATE | Atualizar informações. |
| DELETE | Excluir registros. |

Em um sistema de login, por exemplo, a aplicação recebe o usuário e a senha, consulta o banco de dados e verifica se as informações correspondem a uma conta cadastrada.

O problema aparece quando a aplicação utiliza diretamente os dados enviados pelo usuário na construção de uma consulta, sem tratá-los corretamente.

## 3. SQL Injection (SQLi)

**SQL Injection** é uma vulnerabilidade que permite manipular consultas SQL por meio de entradas fornecidas pelo usuário.

Ela acontece quando a aplicação incorpora informações recebidas em uma consulta SQL de maneira insegura.

### Como funciona?

Imagine uma aplicação que possui um formulário de login.

1. O usuário informa seu e-mail e sua senha.
2. A aplicação monta uma consulta SQL.
3. O banco de dados recebe e executa essa consulta.
4. O resultado é utilizado para verificar a autenticação.

Se os dados forem inseridos diretamente na consulta, sem proteção adequada, um usuário pode interferir na lógica da instrução SQL.

### Possíveis impactos

- Bypass de autenticação.
- Acesso a informações de outros usuários.
- Extração de dados do banco.
- Acesso a informações administrativas.
- Alteração ou exclusão de registros, dependendo das permissões.

### Identificando possíveis SQL Injections

Durante a aula, foram apresentados testes em campos de busca, login e parâmetros presentes na URL.

Uma entrada inesperada pode provocar um erro na consulta e revelar informações sobre o banco de dados utilizado.

Porém, um erro isolado não confirma necessariamente uma vulnerabilidade. É preciso analisar o comportamento da aplicação.

### UNION SELECT

Uma técnica apresentada na aula é o uso de `UNION SELECT`.

O UNION permite combinar resultados de duas consultas SQL.

Para funcionar, as consultas precisam retornar a mesma quantidade de colunas e tipos de dados compatíveis.

Na exploração apresentada, essa técnica foi utilizada para demonstrar como uma consulta vulnerável poderia expor informações de outras tabelas.

### ORDER BY

O `ORDER BY` é utilizado para ordenar os resultados de uma consulta.

Na aula, ele foi apresentado como uma forma de investigar a quantidade de colunas retornadas por uma consulta vulnerável.

### Estrutura do banco de dados no MySQL

A aula apresentou o banco `information_schema`, que contém informações sobre a estrutura dos bancos de dados.

Entre essas informações estão:

- Nomes das tabelas.
- Nomes das colunas.
- Bancos de dados existentes.

### Hash de senhas

Durante o laboratório, foram encontradas senhas armazenadas em formato de hash.

O **hashing** é um processo que transforma uma informação em uma sequência de caracteres por meio de uma função matemática.

Diferentemente da criptografia convencional, o hash é projetado para não ser revertido diretamente.

Mesmo assim, senhas fracas podem ser descobertas por meio da comparação de hashes com valores previamente calculados ou por tentativas de senhas.

#### MD5

O MD5 é um algoritmo de hash antigo e considerado inseguro para armazenar senhas.

Atualmente, recomenda-se utilizar algoritmos específicos para armazenamento seguro de senhas, como Argon2id, bcrypt ou scrypt, com configurações adequadas.

### SQLMap

O **SQLMap** é uma ferramenta utilizada para automatizar a identificação e a avaliação de possíveis vulnerabilidades SQL Injection.

Durante a aula, foram apresentados recursos para:

- Identificar parâmetros potencialmente vulneráveis.
- Reconhecer diferentes tipos de SQL Injection.
- Identificar bancos de dados.
- Enumerar tabelas e colunas.
- Avaliar a exposição de informações.

O SQLMap já está disponível no Kali Linux.

## 4. Cross-Site Scripting (XSS)

**XSS (Cross-Site Scripting)** é uma vulnerabilidade que permite injetar código que será interpretado pelo navegador de outros usuários.

Enquanto o SQL Injection afeta consultas no banco de dados, o XSS acontece no lado do cliente, ou seja, no navegador.

### Como funciona?

Uma aplicação recebe uma informação enviada pelo usuário e depois exibe essa informação para outras pessoas.

Se a aplicação não tratar corretamente o conteúdo recebido, o navegador pode interpretar uma entrada como código HTML ou JavaScript, em vez de exibi-la apenas como texto.

### Possíveis impactos

- Execução de ações no contexto da sessão da vítima.
- Manipulação do conteúdo exibido na página.
- Exposição de informações acessíveis ao JavaScript.
- Comprometimento de sessões, quando as proteções são insuficientes.

A gravidade depende das permissões disponíveis, das proteções do navegador e da aplicação.

### Os três tipos de XSS

**1. XSS Refletido (Reflected)**

O conteúdo enviado pelo usuário é refletido imediatamente na resposta da aplicação, sem o tratamento adequado.

Normalmente, o usuário precisa acessar um link ou enviar uma requisição que contenha a entrada maliciosa.

**2. XSS Armazenado (Stored)**

O conteúdo enviado pelo usuário fica armazenado na aplicação, geralmente em um banco de dados.

Quando outras pessoas acessam a página que exibe esse conteúdo, o código pode ser executado no navegador delas.

É um cenário especialmente preocupante quando o conteúdo aparece para muitos usuários, inclusive administradores.

**3. XSS baseado em DOM (DOM-Based)**

A vulnerabilidade acontece no próprio JavaScript da aplicação.

O código do navegador utiliza uma entrada controlada pelo usuário de maneira insegura, permitindo que ela seja interpretada como conteúdo executável.

### Cookies e sessões

Os cookies podem armazenar identificadores utilizados para manter uma sessão autenticada.

Na aula, foi demonstrado como uma configuração insegura de cookies pode aumentar o impacto de uma vulnerabilidade XSS.

Duas proteções importantes são:

- **HttpOnly:** impede que o JavaScript da página leia diretamente aquele cookie.
- **Secure:** restringe o envio do cookie a conexões HTTPS.

### CSP (Content Security Policy)

O CSP é um cabeçalho de segurança HTTP que permite definir quais fontes de conteúdo podem ser carregadas ou executadas pela aplicação.

Ele ajuda a reduzir os riscos de XSS, restringindo a execução de scripts não autorizados.

### Outros cabeçalhos de segurança

A aula também mencionou:

- **X-Frame-Options:** ajuda a controlar a incorporação da página em frames.
- **HTTPS:** protege a comunicação entre navegador e servidor por meio de criptografia.

## 5. Upload de arquivos e RCE

Outra vulnerabilidade apresentada envolve o envio de arquivos para uma aplicação web.

É comum encontrar funcionalidades de upload em:

- Fotos de perfil.
- Anexos.
- Currículos.
- Comprovantes.
- Imagens de produtos.

O problema acontece quando a aplicação não valida corretamente os arquivos recebidos ou permite que arquivos enviados sejam interpretados como código pelo servidor.

### RCE (Remote Code Execution)

**RCE (Remote Code Execution)** significa execução remota de código.

É uma vulnerabilidade que pode permitir que alguém execute comandos ou código em um servidor remoto.

O impacto pode ser muito grave, dependendo das permissões do processo comprometido.

### Cuidados com upload de arquivos

Uma aplicação segura deve adotar várias medidas:

- Validar os tipos de arquivos permitidos.
- Não confiar somente na extensão do arquivo.
- Verificar o conteúdo real do arquivo, incluindo seus tipos e assinaturas (Magic Bytes).
- Gerar nomes aleatórios para os arquivos armazenados.
- Evitar que arquivos enviados sejam executados pelo servidor.
- Armazenar arquivos em locais isolados da aplicação.
- Considerar o uso de serviços externos de armazenamento.

## 6. LFI (Local File Inclusion)

**LFI (Local File Inclusion)** é uma vulnerabilidade que acontece quando uma aplicação permite incluir arquivos locais do próprio servidor de maneira insegura.

Na aula, foi apresentado um exemplo de aplicação que utilizava um parâmetro da URL para determinar qual arquivo deveria ser carregado.

Se esse parâmetro não for validado corretamente, pode ser possível acessar arquivos fora do diretório esperado.

### Possíveis impactos

- Leitura de arquivos locais.
- Exposição de configurações do servidor.
- Acesso a informações sensíveis.
- Exposição de credenciais armazenadas em arquivos.
- Em determinadas condições, execução de código no servidor.

### Path Traversal

O Path Traversal é uma técnica que explora falhas na validação de caminhos de arquivos.

Ela pode permitir navegar para diretórios diferentes daqueles previstos pela aplicação.

O resultado pode ser o acesso a arquivos que deveriam permanecer restritos.

### Relação entre LFI e RCE

A aula demonstrou como uma falha de inclusão de arquivos pode ser combinada com uma falha no upload.

O cenário apresentado foi:

1. A aplicação possuía uma funcionalidade de envio de imagens.
2. A validação do arquivo enviado era insuficiente.
3. Um arquivo com conteúdo inesperado foi aceito.
4. A aplicação possuía uma funcionalidade vulnerável de inclusão de arquivos.
5. A combinação das duas falhas permitiu demonstrar execução de comandos no servidor.

Esse exemplo mostra como vulnerabilidades diferentes podem ser encadeadas para aumentar o impacto de um ataque.

## 7. Ferramentas e conceitos apresentados

| Ferramenta ou conceito | Finalidade |
|---|---|
| SQLMap | Automatizar testes de SQL Injection. |
| Burp Suite | Interceptar e analisar requisições HTTP. |
| Hash Identifier | Identificar possíveis algoritmos de hash. |
| MySQL | Sistema de gerenciamento de banco de dados utilizado no exemplo. |
| PHP | Linguagem utilizada no servidor do laboratório. |
| Webhook.site | Receber e visualizar requisições HTTP. |
| Developer Tools (F12) | Analisar requisições, armazenamento e comportamento da página. |
| CSP | Política de segurança para controlar conteúdos carregados e executados. |

## 8. Principais aprendizados

- Aplicações web geralmente utilizam bancos de dados para armazenar informações.
- SQL Injection permite interferir em consultas SQL construídas de forma insegura.
- O SQLMap automatiza testes de identificação e avaliação de SQL Injection.
- XSS permite executar código no navegador de outros usuários.
- Existem três tipos principais de XSS: refletido, armazenado e baseado em DOM.
- Cookies e sessões precisam de proteções adequadas.
- HttpOnly e CSP ajudam a reduzir determinados riscos de XSS.
- Upload de arquivos precisa de validação rigorosa.
- LFI permite acessar arquivos locais quando a aplicação trata caminhos de maneira insegura.
- RCE pode permitir execução de código no servidor.
- A combinação de vulnerabilidades pode aumentar muito o impacto de uma invasão.

**Resumo:** Nesta aula, aprendemos a identificar e compreender vulnerabilidades comuns em aplicações web. Exploramos os conceitos de SQL Injection, XSS, LFI e upload de arquivos, entendendo como falhas no tratamento das entradas dos usuários podem comprometer informações, sessões e até mesmo o servidor inteiro.
