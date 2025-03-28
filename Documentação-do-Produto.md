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
| RF_1 | Permitir o cadastro de agentes de IA com conteúdos personalizados (ex.: um agente para responder dúvidas sobre um sistema de RH, outro para um ERP, etc.) | 2 |
| RF_2 | Implementar um sistema de chat, onde os usuários possam interagir com os agentes para esclarecer dúvidas | 1 |
| RF_3 | Criar um sistema de permissões, onde o administrador possa definir quais agentes cada usuário pode acessar | 1 |
| RF_4 | Armazenar o histórico de interações entre usuários e agentes em um banco de dados na nuvem | 3 |
| RF_5 | Desenvolver um dashboard administrativo para gerenciar os agentes, permissões e visualizar estatísticas de uso | 3 |

### Requisitos Não Funcionais

| **ID** | **Requisitos Não Funcionais**                                         |
|--------|-----------------------------------------------------------------------|
| RNF_1 | Utilizar ReactNative ou Flutter para o desenvolvimento do aplicativo móvel. |
| RNF_2 | Implementar a persistência de dados em um banco de dados compatível (MySQL, MongoDB, Oracle, etc.). |
| RNF_3 | Assegurar um tempo de resposta adequado para as interações no chat. |
| RNF_4 | Criar uma documentação técnica com instruções de instalação, uso e estrutura da API. |
| RNF_5 | Proporcionar uma experiência fluida ao usuário, com interações naturais e rápidas. |
| RNF_6 | Possuir uma interface intuitiva e acessível. |

### 1.4 Product Backlog

| **ID** | **Requsitos** | **Item**                                                                                               | **Prioridade** |
|---------------|--------|--------------------------------------------------------------------------------------------------------|----------------|
| BCK_1 | RNF_1, RNF_5, RNF_6 | Estrutura do Aplicativo Móvel. | 1 |
| BCK_2 | RNF_2 | Implementação do Aplicativo e seus Serviços em Nuvem ( Cloud Service). | 1 |
| BCK_3 | RNF_4 | Definição e Aplicação dos Padrões de DevOps Definidos. | 1 | 
| BCK_4 | RF_2 | Sistema de Chat entre um Usuário e um Agente de IA ( WebSocket Gateway). | 1 |
| BCK_5 | RF_5 | Sistema de Gerenciamento de Usuários ( Agent Management Service). | 1 |
| BCK_6 | RF_5 | Sistema de Login e Autenticação ( Auth Service). | 1 |
| BCK_7 | RF_5 | Sistema de Gerenciamento de Agentes de IAs ( Agent Management Service). | 2 |
| BCK_8 | RF_1, RNF_3 | Sistema de Configuração e criação de Agentes de IA ( AI Processing Service). | 2 |
| BCK_9 | RF_3 | Sistema de Permissão de Usuários e Agentes de IA ( Agent Management Service ). | 2 |
| BCK_10 | RF_4 | Sistema de Histórico dos Chats (Redis) | 3 |
| BCK_11 | RF_5 | Sistema de Dashboards dos Chats (Dashboards Administrativos) | 3 |


## 2. Arquitetura do Sistema

<img src="https://github.com/BananaScripts/API_5-Semester/blob/main/Docs/Kickoff/Arquitetura-do-Sistema.png" width="1000"/>

 ### 2.1 Diagrama de Sequencia

<img src="https://github.com/BananaScripts/API_5-Semester/blob/main/Docs/Kickoff/Diagrama-de-Sequencia.png" width="1000"/>

 ### 2.2 Componentes Principais

 **Backend**

Websockets Gateway ( Sistema de Chat ) - Sistema que permkte a comunicação entre um usuário e um Agente, salvando os dados das conversas anteiores e permitindo a comunicação entre os demais serviços

Agent Management Service ( Sistema de Gerenciamento ) - Sistema que gerencia usuários, Agentes e permissões. Com ele, gerenciamos o sistema como um todo e geramos os dashboards aos administradores.

AI Procesing Service ( Serviço de Processamento de IA ) - Sistema que as IAs são usados, onde as IAs/ Agentes serão operados.

 **Frontend**

Interface do Chat e Conexão com o Backend

Interface do Administrador, gerando os Dashboards e permitindo o gerenciamento do sistema

Interface de Login e Autenticação de permissões


### 2.3 Tecnologias Utilizadas

- Backend: C#, Python, IAs, LLM
- Frontend: Html5, Css3, React-Native, Typescript
- Banco de Dados: MySQL (Relacional, MongoDB (Raw) e Redis (Cache e Cluster)
- Deploy: AWS
- Organização: Git, Github, Jira, Zube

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

### 4.1 Usuários Comuns

- Acesso aos Agentes de IA com seu nivel de permissão
- Capacidade de fazer Login ou se desconectar

### 4.2 Usuários Curadores

- Gerenciar agentes de IA e seus privilégios (CRUD)
- Criação e controle dos agentes de IA com conteúdos personalizados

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


Para utilizar o sistema como Curador, siga estes passos:
</br>

1. Faça login com sua conta de curador
2. Acesse o menu de "Curadoria"
3. Acesse as interfaces que deseja por meio dos dashboards dos agentes


 Para utilizar o sistema como Usuário Cadastrado, siga estes passos:
</br>

1. Faça login com sua conta
2. Acesse os novos chats permitidos na sua conta



