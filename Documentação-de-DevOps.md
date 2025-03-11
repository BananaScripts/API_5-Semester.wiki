
***


# Documentação do API - 5 Semestre de DSM


#### Grupo: BananaScript
#### Documentação do projeto do API (Aprendizagem por Projetos Integradores) do 5 Semestre do curso de DSM

***

### Equipe: 

* Product Owner (P.O) | [Github](https://github.com/DouglasMedeiros1) - Douglas Ferrini Medeiros
* Scrum Master (S.M) | [Github](https://github.com/BrunoFerCam) - Bruno Fernandes
* Development Team | [Github](https://github.com/Nepoun) - Antonio Alex
* Development Team | [Github](https://github.com/miguelcondesantos) - Miguel Conde
* Development Team | [Github](https://github.com/kaueriki) - Kauê Riki

<br/>

# Organização do Projeto

<br/>

<h4>Diagrama de Sequencia</h4>

<img src="https://github.com/BananaScripts/API_5-Semester/blob/main/Docs/Kickoff/Diagrama-de-Sequencia.png" width="1000"/>

<br>
<h4>Arquitetura do Projeto</h4>

<img src="https://github.com/BananaScripts/API_5-Semester/blob/main/Docs/Kickoff/Arquitetura-do-Sistema.png" width="1000"/>

<br/>

## Tecnologias Utilizadas

### Frontend:

* React-Native
* Typescript
* Html 5
* Css 3
* AWS

### Backend

* Python
* C#
* AWS

### Banco de Dados

* Mysql 
* Redis
* MongoDB

### Organização

* Github
* Git
* Jira
* Zube


##  Principais Necessidades do Sistema

* Aplicativo Móvel
* Sistema de Permissões
* Chat Inteligente
* Dashboards administrativos
* Plataforma de criação e gerenciamento de agentes de IA

<br/>

# Organização do Desenvolvimento

<br/>

## Organização de Submódulos

### Repositório Principal

Onde as versões do sistema condizentes a cada entrega (Sprint) é armazenado.

### Submódulo do Frontend

Onde os códigos do Frontend são armazenados, com suas versões de Desenvolvimento (Branch Development) e de Produção (Branch Main).

### Submódulo do Backend

Onde os serviços do Frontend são armazenados, com suas versões de Desenvolvimento (Branch Development) e de Produção (Branch Main).

<br/>

## Organização de Branchs

As branchs são utilizadas visando o controle e a qualidade do código, garantindo que as versões finais do sistema estejam funcionando perfeitamente.

### Branch Main

Na branch main, tanto no frontend quanto no backend, as versões finais do sistema são armazenadas. Essas versões possuem o sistema com as ultimas atualizações relevantes após passarem por todo o processo de branchs e testes, garantindo a maior qualidade do sistema possivel junto das ultimas funcionalidades implementadas.

### Branch Development

Na branch development, tanto no frontend quanto no backend, estão a versão principal do sistema durante o desenvolviemnto. Nessa branch, estão as funcionalidades do sistema que ainda não foram inteiramente testadas, mas que possuem todas as funcionalidades que foram finalizadas. Além disso, é de onde as branchs de cada task são criadas e para onde devem voltar após a conclusão das tarefas.


### Branchs de Tasks

Nas branchs de task, é onde os desenvolvedores irão fazer as alterações nos códigos. Todas as Branchs de task devem nascer da branch development e assim que completas, devem voltar a development. Cada branch deve ser criada referenciando-a um issue do Jira.

<br/>

## Pull Requests

### Na Branch Main

Pode ocorrer somente quando vier da Branch Development. Deve ocorrer minimamente quando cada Sprint estiver perto de acabar.

### Na Branch Development

Pode ocorrer quando vier das Branchs de Tasks, jamais da Branch Main. Deve ocorrer varias vezes durante a Sprint.

<br/>

## Padrões de Commits, Branchs e Pull Requests

### Branchs

O próprio Jira já pode criar branchs baseadas nas tasks.

Em suma, o padrão é: 

* SCRUM-"Número-da-Task"-"Nome-da-Task"

### Pull Requests

Não há padrão, então seguimos naturalmente o padrão do github

### Commits

Não é necessário estar em todos os commits, mas há dois padrões definidos:

* 1. Os commits devem começar com: SCRUM-"Número-da-Task"-"Commit"

* 2. Os commits devem possuir (após o numero da task) as tags: Add, Fix, Upd. 

<br/>

# Organização dos Issues

## Jira

O Controle das Tasks será feito pelo Jira.

Por meio dele, a criação de branchs é feita pelo próprio Jira, mantendo o controle e a rastreabilidade das tasks.

Observação: Caso o Jira pare de funcionar após os 14 dias inicias, temos um backup no ZUBE



