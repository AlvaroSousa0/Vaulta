# Financy

**Financy** é uma aplicação web de **controle financeiro pessoal** que permite registrar, organizar e analisar receitas e despesas.

O objetivo do projeto é fornecer uma ferramenta eficiente para gerenciamento financeiro enquanto aplica boas práticas modernas de engenharia de software.

---

# Objetivo do Projeto

O Financy permite que usuários:

* registrem receitas e despesas
* acompanhem saldo financeiro
* organizem gastos por categorias
* visualizem relatórios financeiros
* tenham maior controle sobre seu orçamento pessoal

Além disso, o projeto também serve como estudo de:

* arquitetura de software
* desenvolvimento full stack
* organização de sistemas escaláveis

---

# Funcionalidades

## Usuários

* cadastro de usuário
* autenticação (login/logout)
* edição de perfil

## Transações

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
* serializers
* repositories
* DTOs

---

**Frameworks & Drivers**

Camada externa contendo tecnologias e infraestrutura:

* API backend
* banco de dados
* interface web

---

# Estrutura do Projeto

Exemplo de organização baseada em Clean Architecture:

```
financy/

backend/
    domain/
        entities/
        value_objects/

    usecases/
        transactions/
        accounts/
        reports/

    adapters/
        controllers/
        repositories/
        serializers/

    infrastructure/
        django/
        database/

frontend/
    src/
        components/
        pages/
        services/
        hooks/
```

---

# Tecnologias Utilizadas

Frontend

* React

Backend

* Django
* Django REST Framework

Banco de Dados

* PostgreSQL

Outros

* REST API
* JSON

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

O projeto Financy também tem como objetivo servir como prática em:

* Clean Architecture
* desenvolvimento full stack
* modelagem de banco de dados
* APIs REST
* organização de sistemas escaláveis

---

# Licença

Projeto desenvolvido para fins educacionais e de estudo.
Pode ser adaptado, modificado e expandido conforme necessário.
