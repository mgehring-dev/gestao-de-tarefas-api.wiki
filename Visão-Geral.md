# Objetivo do sistema
Prover uma API RESTful para um sistema de gestão de tarefas colaborativas.

# Glossário
# Caracteristica arquitetural

A API é dividida em 3 módulos:
* [Usuários](https://github.com/mgehring-dev/gestao-de-tarefas/wiki/Vis%C3%A3o-Geral/_edit#usu%C3%A1rios)
* [Tarefas](https://github.com/mgehring-dev/gestao-de-tarefas/wiki/Vis%C3%A3o-Geral/_edit#tarefas)
* [Autenticação](https://github.com/mgehring-dev/gestao-de-tarefas/wiki/Vis%C3%A3o-Geral/_edit#autentica%C3%A7%C3%A3o)

### Usuários
* POST /users Criar um novo usuário.
* GET /users/{id} Obter informações de um usuário específico.
* PUT /users/{id} Atualizar informações do usuário.
* DELETE /users/{id} Remover um usuário (soft delete recomendado). 

### Tarefas
* POST /tasks Criar uma nova tarefa. →
* GET /tasks/{id} Obter detalhes de uma tarefa. →
* GET /tasks?assignedTo={userId} Listar todas as tarefas atribuídas a um usuário. →
* PUT /tasks/{id} Atualizar informações da tarefa (título, descrição, status). →
* DELETE /tasks/{id} Remover uma tarefa. 

### Autenticação
* POST /auth/login Login de usuários, retornando um token (por exemplo: JWT) para →
autenticação nas demais requisições. 

# Requisitos Não Funcionais
## Linguagem de programação
C# e .NET
## Padrão arquitetural
Estou entre MVC ou Clean Architecture
## Banco de dados
SQL Server
