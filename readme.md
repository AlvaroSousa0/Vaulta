# Vaulta

**Vaulta** é uma aplicação web de **controle financeiro pessoal** que permite registrar, organizar e analisar receitas e despesas.
O sistema foi projetado utilizando **Clean Architecture**, garantindo separação clara entre regras de negócio, infraestrutura e interface.

Este documento descreve os **requisitos, arquitetura e stack tecnológica do projeto**.

---

# Objetivo do Projeto

O Vaulta permite que usuários:

* registrem receitas e despesas
* acompanhem saldo financeiro
* organizem gastos por categorias
* visualizem relatórios financeiros
* tenham maior controle sobre seu orçamento pessoal

Além disso, o projeto também serve como estudo de:

* arquitetura de software
* desenvolvimento full stack
* APIs REST modernas
* modelagem de banco de dados
* boas práticas de engenharia de software

---

# Stack Tecnológica

## Frontend

* React
* JavaScript
* HTML
* CSS

---

## Backend

O backend será desenvolvido com **Java e Spring Boot**, utilizando ferramentas modernas do ecossistema Spring.

Principais tecnologias:

* Spring Boot
* Spring Security
* JWT (JSON Web Token)
* Spring Data JPA
* Hibernate
* MapStruct
* Flyway
* Swagger / OpenAPI

---

## Banco de Dados

* PostgreSQL

---

## Testes

* JUnit
* Mockito

---

## Build e Gerenciamento de Dependências

* Maven

---

# Arquitetura

O projeto utiliza **Clean Architecture**, separando responsabilidades em camadas independentes.

Estrutura conceitual:

```
Entities
   ↓
Use Cases
   ↓
Interface Adapters
   ↓
Frameworks & Drivers
```

Descrição das camadas:

**Entities**

Contém as entidades centrais do domínio financeiro:

* User
* Account
* Transaction
* Category
* Goal

---

**Use Cases**

Contém as regras de negócio da aplicação.

Exemplos:

* criar transação
* calcular saldo
* gerar relatório
* transferir entre contas

---

**Interface Adapters**

Responsável por conectar o domínio com o mundo externo:

* controllers
* DTOs
* mappers
* repositories

---

**Frameworks & Drivers**

Camada externa contendo tecnologias e infraestrutura:

* Spring Boot
* banco de dados PostgreSQL
* autenticação JWT
* API REST

---

# Funcionalidades

## Usuários

O sistema deve permitir:

* cadastro de usuário
* autenticação (login/logout)
* edição de perfil

---

## Transações

Permite registrar movimentações financeiras.

Funcionalidades:

* registrar receitas
* registrar despesas
* editar transações
* excluir transações
* listar histórico financeiro

Campos principais:

* descrição
* valor
* tipo (receita ou despesa)
* categoria
* conta
* data
* observação

---

## Categorias

Permitem organizar receitas e despesas.

Exemplos:

Despesas

* alimentação
* transporte
* moradia
* lazer

Receitas

* salário
* freelances
* investimentos

Funcionalidades:

* criar categoria
* editar categoria
* excluir categoria
* listar categorias

---

## Contas Financeiras

Representam onde o dinheiro está armazenado.

Exemplos:

* carteira
* conta bancária
* poupança
* cartão

Funções:

* cadastrar conta
* editar conta
* visualizar saldo

---

## Dashboard

Tela principal do sistema exibindo:

* saldo atual
* receitas do mês
* despesas do mês
* últimas transações
* gráficos financeiros

---

## Relatórios

O sistema permite gerar relatórios como:

* relatório mensal
* relatório por categoria
* relatório por período

---

# Estrutura do Projeto

Exemplo de organização baseada em Clean Architecture:

```
vaulta/

backend/
    src/main/java/
        domain/
            entities/
            repositories/

        application/
            usecases/
            services/

        interfaces/
            controllers/
            dtos/
            mappers/

        infrastructure/
            persistence/
            config/

frontend/
    src/
        components/
        pages/
        services/
        hooks/
```

---

# Segurança

A autenticação do sistema será baseada em **JWT (JSON Web Token)**.

Fluxo de autenticação:

1. Usuário realiza login
2. Backend valida credenciais
3. Um token JWT é gerado
4. O frontend envia o token em cada requisição
5. O backend valida o token usando Spring Security

---

# Documentação da API

A API será documentada automaticamente utilizando **Swagger / OpenAPI**.

Isso permitirá:

* visualizar endpoints
* testar requisições
* facilitar integração com o frontend

---

# Controle de Versão do Banco

O versionamento do banco será feito com **Flyway**, permitindo:

* migrações controladas
* histórico de alterações do banco
* sincronização entre ambientes de desenvolvimento

---

# Possíveis Melhorias Futuras

* metas financeiras
* planejamento de orçamento mensal
* controle de cartão de crédito
* importação de extratos bancários
* exportação de relatórios (CSV / PDF)
* notificações financeiras
* aplicativo mobile

---

# Objetivo Educacional

O projeto Vaulta também tem como objetivo servir como prática em:

* Clean Architecture
* desenvolvimento full stack
* modelagem de banco de dados
* APIs REST
* sistemas escaláveis

---

# Licença

Projeto desenvolvido para fins educacionais e de estudo.
Pode ser adaptado, modificado e expandido conforme necessário.
