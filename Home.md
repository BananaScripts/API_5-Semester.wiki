# Documentação da Plataforma para Criação e Gerenciamento de Agentes de Inteligência Artificial para Atendimento Interno

## 1. Visão Geral do Produto

A plataforma de gerenciamento de agentes de IA para atendimento, é uma solução para a empresa parceira Pro4Tech ([https://pro4tech.com.br/](https://pro4tech.com.br/)), visando prestar suporte para usuários internos e clientes sobre processos internos da empresa, evitando a sobrecarga dos especialistas que possuem tais conhecimentos.

### 1.1 Objetivo:

O objetivo do projeto, é o desenvolvimento de uma aplicação Mobile que possua a conversa via chat inteligente com Agentes de IA configurados pelos administradores do sistema. Esses agentes devem poder responder duvidas baseadas nas informações que lhe foram apresentadas, visando compartilhar o aprendizado e os conteúdos que antes ficavam centralizados em poucos profissionais.
Além disso, o sistema requer de outras funcionalidades auxiliares, como os históricos dos chats, dashboards aos administradores, usuários e agentes com permissões de acesso diferentes e as implementações desses sistemas em nuvem.

### 1.2 Público-alvo

- Usuários Internos
- Clientes

### 1.3 Requisitos

### Requisitos Funcionais

| **ID** | **Requisitos Funcionais**                                                           | **Prioridade** |
|--------|-------------------------------------------------------------------------------------|----------------|
| RF_1 | Permitir o cadastro de agentes de IA com conteúdos personalizados (ex.: um agente para responder dúvidas sobre um sistema de RH, outro para um ERP, etc.) | Média |
| RF_2 | Implementar um sistema de chat, onde os usuários possam interagir com os agentes para esclarecer dúvidas | Alta |
| RF_3 | Criar um sistema de permissões, onde o administrador possa definir quais agentes cada usuário pode acessar | Alta |
| RF_4 | Armazenar o histórico de interações entre usuários e agentes em um banco de dados na nuvem | Baixa |
| RF_5 | Desenvolver um dashboard administrativo para gerenciar os agentes, permissões e visualizar estatísticas de uso | Média |

### Requisitos Não Funcionais

| **ID** | **Requisitos Não Funcionais**                                          |
|--------|-----------------------------------------------------------------------|
| RNF_1 | Utilizar ReactNative ou Flutter para o desenvolvimento do aplicativo móvel. |
| RNF_2 | Implementar a persistência de dados em um banco de dados compatível (MySQL, MongoDB, Oracle, etc.). |
| RNF_3 | Assegurar um tempo de resposta adequado para as interações no chat. |
| RNF_4 | Criar uma documentação técnica com instruções de instalação, uso e estrutura da API. |
| RNF_5 | Proporcionar uma experiência fluida ao usuário, com interações naturais e rápidas. |
| RNF_6 | Possuir uma interface intuitiva e acessível. |

### 1.4 Product Backlog

| **ID** | **Requisitos** | **Item**                                                                                               | **Prioridade** |
|---------------|--------|--------------------------------------------------------------------------------------------------------|----------------|
| BCK_1 | RNF_1, RNF_5, RNF_6 | Estrutura do Aplicativo Móvel | Alta |
| BCK_2 | RNF_2 | Implementação do Aplicativo e seus Serviços em Nuvem | Alta |
| BCK_3 | RNF_4 | Definição e Aplicação dos Padrões de DevOps Definidos | Alta | 
| BCK_4 | RF_2 | Sistema de Chat Inteligente entre um Usuário e um Agente de IA | Alta |
| BCK_5 | RF_5 | Sistema de Gerenciamento de Usuários  | Alta |
| BCK_6 | RF_5 | Sistema de Login e Autenticação | Alta |
| BCK_7 | RF_5 | Sistema de Gerenciamento de Agentes de IA | Média |
| BCK_8 | RF_1, RNF_3 | Sistema de Configuração e Criação de Agentes de IA | Média |
| BCK_9 | RF_3 | Sistema de Permissão de Usuários e Agentes de IA | Média |
| BCK_10 | RF_4 | Sistema de Histórico dos Chats | Baixa |
| BCK_11 | RF_5 | SIstema de Dashboards dos Chats | Baixa |


## 2. Arquitetura do Sistema



 ### 2.1 Componentes Principais

 **Backend**



 **Frontend**



### 2.2 Tecnologias Utilizadas

- Backend: Java, IAs, LLM
- Frontend: Html5, Css3, React-Native, Typescript, Flutter, Java
- Banco de Dados: MySQL (Relacional) e MongoDB (Raw)
- Deploy: AWS
- Organização: Git, Github, Jira

## 3. Funcionalidades

### 3.1 Chat com Agentes de IA

- Conversa em linguagem natural com Agentes de IA, configurados individualmente por categoria.
- Configurar Agentes de IA, adicionando conteúdos e áreas de uma determinada categoria, assim treinando-a.

### 3.2 Gerenciamento

- Controle de usuários (Incluindo Privilégios)
- Controle de agentes de IA (Incluindo Privilégios)

### 3.3 Analise de Conversas

- Armazenamento de dados dos históricos dos Chats entre os usuários e agentes
- Criação de dashboards administrativos baseados nos historicos dos Chats

## 4. Uso do Sistema

O sistema oferece diferentes funcionalidades dependendo do tipo de usuário:

### 4.1 Usuários Públicos

- Acesso aos Agentes de IA básicos
- Capacidade de se cadastrar no sistema (Mantendo privilégios públicos)

### 4.2 Usuários Funcionários 

- Acesso aos Agentes de IA que possuem os mesmos privilégios

### 4.3 Administradores

- Gerenciar usuários e seus privilégios (CRUD)
- Gerenciar agentes de IA e seus privilégios (CRUD)
- Criação e controle dos agentes de IA com conteúdos personalizados
- Acesso a dashboards dos usuários, agentes e conversas.

 Utilização do Sistema
 Para utilizar o sistema como ADM, siga estes passos:
</br>

1. Faça login com sua conta de Adminstrador
2. Acesse o menu de "Administração"
3. Acesse as interfaces que deseja por meio dos dashboards dos usuários e dos agentes

 Para utilizar o sistema como Usuário Funcionário, siga estes passos:
</br>

1. Faça login com sua conta de funcionário
2. Acesse os novos chats permitidos na sua conta

</br>

**OPCIONAL**
1. Crie e/ou faça login em sua conta


## 5. Glossário

- Backend: Parte do sistema que processa dados, gerencia a lógica de negócios e se comunica com o banco de dados. No nosso sistema, é responsável por receber, processar e armazenar os dados das estações meteorológicas.
- Frontend: Interface do usuário com a qual os usuários interagem diretamente. Em nosso sistema, inclui os dashboards, formulários e páginas educacionais que os usuários veem e utilizam no navegador.
- Banco de Dados: Sistema de armazenamento estruturado de dados. No nosso caso, usamos MySQL e MongoDB para armazenar informações sobre estações, medições, usuários e configurações do sistema.
