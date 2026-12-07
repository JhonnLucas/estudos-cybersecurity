
# Aula 7 — Elevando o Nível no Web Hacking: Bug Bounty, IDOR e SSRF

- **Curso:** Solyd - Introdução ao Hacking e Pentest 3.0
- **Módulo:** Introdução ao Hacking
- **Data:** 07/12/2026

## 1. Bug Bounty

Bug Bounty é um programa em que empresas permitem que pesquisadores de segurança procurem vulnerabilidades em seus sistemas. Quando uma falha válida é encontrada e reportada seguindo as regras do programa, o pesquisador pode receber uma recompensa financeira.

Nesse modelo, a empresa disponibiliza um programa com:
- Sistemas e aplicações que podem ser testados.
- Regras e limites dos testes.
- Tipos de vulnerabilidades aceitas.
- Critérios de avaliação e recompensas.

Diferentemente de um pentest tradicional, em que uma empresa contrata uma equipe para realizar uma avaliação durante determinado período, o Bug Bounty pode envolver diversos pesquisadores independentes.

### Plataformas de Bug Bounty

Algumas plataformas que fazem a conexão entre empresas e pesquisadores são:

- HackerOne
- Intigriti
- Bugcrowd

**Importante:** cada programa possui um escopo definido. É necessário respeitar as regras, os sistemas autorizados e as atividades permitidas. Encontrar uma vulnerabilidade fora desse contexto não significa ter autorização para explorá-la.

### O que é necessário para trabalhar com Bug Bounty?

- Conhecimento de redes, sistemas operacionais e programação.
- Entendimento de aplicações web e APIs.
- Capacidade de analisar o funcionamento de uma aplicação.
- Persistência e prática em laboratórios autorizados.
- Habilidade para documentar e reportar vulnerabilidades.

Não basta encontrar qualquer comportamento estranho: é necessário demonstrar uma falha real e seu impacto.

## 2. Reconhecimento da aplicação

Antes de procurar vulnerabilidades, é importante entender como a aplicação funciona.

No laboratório da aula, foi utilizada uma rede social fictícia, com funcionalidades semelhantes às de plataformas conhecidas.

O reconhecimento inicial envolveu:

- Identificação das tecnologias utilizadas.
- Verificação de diretórios e arquivos.
- Análise das funcionalidades disponíveis.
- Criação de uma conta para conhecer a aplicação.
- Observação das requisições enviadas pelo navegador.

### Ferramentas utilizadas

**WhatWeb:** identifica tecnologias utilizadas por aplicações web, como servidores, frameworks e outras informações.

**SQLMap:** ferramenta que automatiza testes relacionados a SQL Injection. Na aula, foi apresentada como uma possibilidade de análise das requisições de login.

**Gobuster:** ferramenta utilizada para descobrir diretórios e arquivos existentes em aplicações web.

**SecLists:** coleção de wordlists utilizadas em diferentes atividades de segurança, incluindo descoberta de diretórios e arquivos.

A aula também mostra que uma wordlist menor e direcionada pode ajudar a realizar uma busca inicial sem precisar utilizar listas enormes.

## 3. Entendendo as requisições HTTP

Uma aplicação web funciona por meio da comunicação entre o navegador e o servidor.

Quando o usuário realiza uma ação, como publicar um comentário, o navegador envia uma requisição HTTP ao servidor. O servidor processa a solicitação e devolve uma resposta.

Essa comunicação pode ser observada pelas ferramentas de desenvolvedor do navegador, principalmente na aba **Network**.

### Path Parameters

São parâmetros enviados diretamente no caminho da URL.

Exemplo ilustrativo:

`/api/posts/107/comments`

Nesse caso:
- `api/posts` representa o caminho da funcionalidade.
- `107` identifica um post.
- `comments` indica a operação relacionada aos comentários.

O servidor utiliza essas informações para identificar qual recurso deve ser acessado.

### Métodos HTTP apresentados

- **GET:** utilizado para solicitar informações.
- **POST:** utilizado normalmente para enviar dados ou criar recursos.
- **PATCH:** utilizado para modificar parcialmente um recurso.
- **DELETE:** utilizado para excluir um recurso.

A análise dessas requisições ajuda a entender como a aplicação funciona e quais informações são enviadas ao servidor.

## 4. IDOR — Insecure Direct Object Reference

IDOR significa *Insecure Direct Object Reference*, ou referência insegura a objeto direto.

É uma vulnerabilidade relacionada ao controle de acesso. Ela acontece quando uma aplicação permite que um usuário acesse ou modifique um recurso que pertence a outra pessoa, sem verificar corretamente as permissões.

Os identificadores utilizados podem representar:
- Posts.
- Comentários.
- Usuários.
- Mensagens.
- Conversas.
- Documentos.

### Autenticação x Autorização

É importante não confundir os dois conceitos:

**Autenticação:** verifica quem é o usuário. Normalmente acontece durante o login, quando o sistema valida suas credenciais.

**Autorização:** verifica quais ações aquele usuário tem permissão para realizar.

Um usuário pode estar autenticado corretamente, mas isso não significa que tenha autorização para acessar todos os recursos da aplicação.

### Exemplo prático

Imagine um sistema em que cada comentário possui um identificador.

Um usuário consegue editar o próprio comentário. Porém, se a aplicação aceitar que ele altere o identificador da requisição e modifique o comentário de outra pessoa, existe uma falha de autorização.

O problema não está necessariamente no identificador ser numérico ou fácil de descobrir. O problema é o servidor não verificar se o usuário possui permissão para acessar aquele objeto.

### Possíveis impactos de um IDOR

Dependendo da falha, um atacante pode conseguir:

- Visualizar informações privadas.
- Alterar dados de outros usuários.
- Excluir conteúdos de terceiros.
- Acessar documentos ou mensagens.
- Modificar informações que deveriam estar protegidas.

### IDOR no laboratório

Na aplicação fictícia utilizada na aula, foram analisadas requisições relacionadas a comentários e posts.

O pesquisador identificou que:
- A edição de comentários não verificava corretamente o proprietário do comentário.
- Foi possível alterar um comentário pertencente a outro usuário.
- A exclusão de comentários também apresentava problemas de autorização.
- A consulta de determinados posts permitia acessar informações que deveriam estar protegidas.
- A funcionalidade de conversas, por outro lado, realizava a verificação de autorização corretamente.

Isso demonstra que uma aplicação pode ter controles de acesso funcionando em algumas funcionalidades e apresentar falhas em outras.

**Principal aprendizado:** não basta verificar se o usuário está logado. O servidor precisa verificar, em cada operação, se aquele usuário pode realizar a ação sobre o recurso solicitado.

## 5. Burp Suite

O Burp Suite é uma ferramenta utilizada para analisar e testar a segurança de aplicações web.

Ele funciona como um proxy intermediário entre o navegador e o servidor.

Normalmente, a comunicação acontece diretamente entre os dois. Com o Burp Suite configurado, as requisições passam primeiro pelo proxy, permitindo observar e analisar os dados enviados e recebidos.

### Principais funcionalidades apresentadas

**Proxy:** permite interceptar e visualizar as requisições HTTP e HTTPS.

**HTTP History:** mantém um histórico das requisições realizadas durante a navegação.

**Repeater:** permite reenviar uma requisição para analisar diferentes respostas e comportamentos da aplicação.

### Por que utilizar o Burp Suite?

Durante um teste, é possível:
- Identificar os parâmetros enviados ao servidor.
- Observar os métodos HTTP utilizados.
- Analisar as respostas da aplicação.
- Verificar como o servidor trata diferentes solicitações.
- Investigar possíveis falhas de autorização.

Na aula, o Burp Suite foi utilizado para analisar as requisições relacionadas aos comentários e verificar se a aplicação respeitava as permissões dos usuários.

Outras ferramentas semelhantes mencionadas foram Caido e OWASP ZAP.

## 6. SSRF — Server-Side Request Forgery

SSRF significa *Server-Side Request Forgery*, ou falsificação de requisição do lado do servidor.

Essa vulnerabilidade acontece quando uma aplicação permite que o usuário influencie uma requisição realizada pelo próprio servidor, sem validar adequadamente o destino ou as condições dessa solicitação.

### Como funciona?

Imagine uma aplicação que possui uma funcionalidade de Webhook.

Quando acontece determinado evento, o sistema envia uma requisição para uma URL configurada pelo usuário.

Essa funcionalidade pode ser legítima, mas se não existir uma validação adequada, alguém pode tentar fazer o servidor acessar destinos que não deveriam estar disponíveis.

O risco está no fato de que a requisição parte do próprio servidor, que pode ter acesso a recursos internos da infraestrutura.

### Webhook

Webhook é uma integração que permite que uma aplicação envie automaticamente informações para outro sistema quando determinado evento acontece.

Exemplo:

Uma aplicação recebe uma notificação e envia uma requisição para um serviço externo, que pode registrar o evento ou iniciar uma automação.

### Possíveis impactos de uma SSRF

Dependendo da infraestrutura e das proteções existentes, uma falha pode permitir:

- Identificar serviços internos.
- Acessar APIs que não estão expostas publicamente.
- Consultar recursos internos do servidor.
- Expor informações sensíveis.
- Acessar credenciais e configurações de infraestrutura em nuvem.
- Comprometer outros componentes conectados ao servidor.

### SSRF no laboratório

Na aplicação fictícia da aula, existia uma funcionalidade de Webhook que permitia configurar uma URL e testar a conexão.

Inicialmente, o sistema realizava uma requisição para um endereço externo e retornava o conteúdo da resposta.

Durante a análise, foi identificado que a aplicação não restringia adequadamente os destinos acessíveis pelo servidor.

Isso permitiu demonstrar o risco de acesso a recursos locais e informações internas, incluindo variáveis de ambiente.

O arquivo de configuração exposto continha informações sensíveis, como:
- Credenciais de banco de dados.
- Chaves de integração.
- Informações de infraestrutura.
- Um segredo utilizado na assinatura de tokens de sessão.

Esse cenário demonstrou como uma funcionalidade aparentemente simples pode acabar expondo informações importantes de toda uma infraestrutura.

## 7. JWT — JSON Web Token

JWT significa *JSON Web Token*. É um formato utilizado para transmitir informações entre partes, sendo bastante comum em mecanismos de autenticação.

Na aplicação apresentada, o servidor entregava um token ao navegador após o usuário realizar o login.

Esse token continha informações relacionadas à conta, como:
- Nome do usuário.
- Nome de usuário.
- Identificador da conta.

### Estrutura do JWT

Um JWT tradicional possui três partes:

1. **Header:** contém informações sobre o tipo de token e o algoritmo utilizado.
2. **Payload:** contém os dados e informações transmitidas.
3. **Signature:** assinatura utilizada para verificar a integridade e autenticidade do token.

O conteúdo do JWT pode ser decodificado e visualizado, mas isso não significa que seja possível alterar suas informações e continuar utilizando o token.

A assinatura permite que o servidor verifique se o conteúdo foi modificado.

### Segredo de assinatura

No laboratório, o segredo utilizado para assinar os tokens foi exposto por meio da falha de SSRF.

Isso tornou o cenário ainda mais grave, pois o segredo permitia produzir tokens que poderiam ser aceitos pelo servidor.

A aula demonstrou que a combinação de duas vulnerabilidades pode gerar um impacto muito maior do que cada uma isoladamente:

- SSRF: exposição de informações internas.
- Segredo JWT exposto: possibilidade de comprometer a confiança nos tokens de autenticação.

O laboratório demonstrou como essa combinação poderia levar ao acesso indevido a contas de outros usuários.

**Principal aprendizado:** um JWT assinado não deve ser considerado seguro apenas porque seu conteúdo está codificado. A proteção depende da segurança do segredo, da validação da assinatura e da configuração correta do mecanismo de autenticação.

## 8. Como prevenir IDOR e SSRF

### Prevenção de IDOR

- Verificar a autorização no servidor em todas as operações.
- Conferir se o usuário tem permissão para acessar o recurso solicitado.
- Aplicar controles de acesso também nas operações de leitura, edição e exclusão.
- Não confiar apenas nos identificadores enviados pelo navegador.
- Realizar testes de autorização com diferentes perfis de usuário.

### Prevenção de SSRF

- Validar e restringir as URLs aceitas pela aplicação.
- Permitir apenas destinos necessários para o funcionamento do sistema.
- Bloquear o acesso a endereços locais e redes internas quando não forem necessários.
- Controlar redirecionamentos.
- Restringir o acesso a serviços internos por meio de regras de rede.
- Evitar retornar diretamente conteúdos internos para o usuário.
- Utilizar ambientes isolados para realizar requisições externas quando apropriado.

### Proteção de JWT e informações sensíveis

- Proteger os segredos utilizados na assinatura dos tokens.
- Não armazenar chaves e credenciais em locais acessíveis publicamente.
- Utilizar mecanismos seguros de gerenciamento de segredos.
- Validar a assinatura e os parâmetros dos tokens no servidor.
- Rotacionar segredos quando houver suspeita de exposição.

## 9. Aprendizados da aula

Nesta aula, foram apresentados dois tipos de vulnerabilidades que exigem uma análise mais cuidadosa do funcionamento da aplicação.

**IDOR:** demonstra como uma falha de autorização pode permitir que um usuário acesse ou modifique recursos de outras pessoas.

**SSRF:** demonstra como uma aplicação pode ser manipulada para realizar requisições a destinos que não deveriam estar acessíveis.

Também foram apresentados:
- O funcionamento dos programas de Bug Bounty.
- As plataformas HackerOne, Intigriti e Bugcrowd.
- O reconhecimento de aplicações web.
- A análise de requisições HTTP.
- O uso do Burp Suite, Gobuster, SecLists, WhatWeb e SQLMap.
- A diferença entre autenticação e autorização.
- O funcionamento de Webhooks e JWT.
- A importância de identificar vulnerabilidades combinadas.

## 10. Conclusão do módulo

Ao longo das aulas, foram apresentados conceitos fundamentais de segurança ofensiva, desde o reconhecimento inicial até a exploração de vulnerabilidades e a pós-exploração.

A sequência de conhecimentos trabalhados inclui:

1. Fundamentos do hacking ético e pentest.
2. Instalação do Kali Linux e utilização do terminal.
3. Reconhecimento e mapeamento de alvos.
4. Varredura de portas e identificação de serviços com Nmap.
5. Vulnerabilidades web: SQL Injection, XSS, LFI e Upload.
6. Escalada de privilégios, pós-exploração e pivoting.
7. Bug Bounty, IDOR e SSRF.

A aula também reforça que esse conteúdo representa apenas uma base. Para evoluir profissionalmente, é necessário aprofundar os conhecimentos em programação, redes, sistemas operacionais e funcionamento interno das aplicações.

**O principal diferencial de um profissional de segurança é entender como os sistemas funcionam, identificar problemas que passam despercebidos e saber demonstrar o impacto de uma vulnerabilidade de maneira responsável.**
