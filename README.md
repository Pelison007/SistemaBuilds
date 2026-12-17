<h1 align="center">⚔️ Sistema de Builds</h1>

<p align="center">
  API REST para gerenciamento de personagens, classes e equipamentos.
</p>

<p align="center">
  <img src="https://img.shields.io/badge/C%23-512BD4?style=for-the-badge" />
  <img src="https://img.shields.io/badge/.NET-10-512BD4?style=for-the-badge&logo=dotnet" />
  <img src="https://img.shields.io/badge/SQLite-003B57?style=for-the-badge&logo=sqlite" />
  <img src="https://img.shields.io/badge/Status-Pausado-orange?style=for-the-badge" />
</p>

## 📖 Sobre o projeto

Projeto de estudo individual desenvolvido durante o curso de Ciência da Computação, com o objetivo de praticar o desenvolvimento backend e aprofundar os conhecimentos para uma avaliação acadêmica.

A aplicação utiliza uma API REST para gerenciar entidades relacionadas a personagens de RPG.

## ⚙️ Funcionalidades

- Cadastro, listagem, alteração e exclusão de classes.
- Cadastro, listagem, alteração e exclusão de personagens.
- Cadastro de equipamentos.
- Relacionamento entre personagens e classes.
- Validação de dados.
- Persistência de dados com SQLite.
- Arquivos de requisições HTTP para testes.

## 🛠️ Tecnologias utilizadas

- C#
- .NET 10
- ASP.NET Core Minimal API
- Entity Framework Core
- SQLite
- Git e GitHub

## 📂 Estrutura do projeto

| Pasta ou arquivo | Descrição |
|---|---|
| Data | Contexto do banco de dados |
| Modelos | Entidades da aplicação |
| Migrations | Migrações do banco de dados |
| Testes | Requisições HTTP para testes |
| Properties | Configurações de execução |
| Program.cs | Configuração e endpoints da API |
| ESTUDOS.md | Anotações de aprendizado |

## 🔗 Endpoints da API

| Método | Endpoint | Descrição |
|---|---|---|
| GET | /classes/listar | Listar classes |
| POST | /classes/cadastro | Cadastrar classe |
| PUT | /classes/alterar/{id} | Alterar classe |
| DELETE | /classes/excluir/{id} | Excluir classe |
| GET | /personagens/listar | Listar personagens |
| POST | /personagens/cadastrar | Cadastrar personagem |
| PUT | /personagens/alterar/{id} | Alterar personagem |
| DELETE | /personagens/excluir/{id} | Excluir personagem |
| POST | /equipamentos/cadastrar | Cadastrar equipamento |

## 🚀 Como executar

### Pré-requisitos

- SDK do .NET 10
- Ferramenta dotnet-ef compatível com EF Core 10

Na pasta principal do projeto, execute:

```powershell
cd SistemaBuilds.API
dotnet restore
dotnet ef database update
dotnet run
```

O endereço da API será informado no terminal.

## 📚 Aprendizados

- Desenvolvimento de APIs REST.
- Operações CRUD.
- Injeção de dependências.
- Relacionamentos entre entidades.
- Consultas com LINQ.
- Migrações com Entity Framework Core.
- Validação de dados e respostas HTTP.
- Persistência de informações.

As anotações detalhadas do desenvolvimento estão disponíveis em [ESTUDOS.md](ESTUDOS.md).

## 📌 Estado do projeto

O desenvolvimento encontra-se pausado.

O CRUD de classes e personagens foi implementado, assim como o cadastro de equipamentos.

A funcionalidade de montagem de builds não foi concluída. O projeto permanece como registro de aprendizado.