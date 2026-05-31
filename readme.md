# 🏦 Vaulta

<div align="center">

### Controle financeiro pessoal moderno, simples e eficiente.

Gerencie receitas, despesas, contas e categorias em uma única plataforma.

</div>

---

## 📖 Sobre o Projeto

O **Vaulta** é uma aplicação web de controle financeiro pessoal desenvolvida para auxiliar usuários no gerenciamento de suas finanças de forma simples, organizada e intuitiva.

O sistema permite registrar receitas e despesas, organizar movimentações por categorias, acompanhar saldos de contas e visualizar relatórios financeiros através de dashboards e gráficos.

Além de seu propósito funcional, o projeto também serve como estudo prático de:

- Desenvolvimento Full Stack
- APIs REST
- Arquitetura modular
- Banco de dados relacionais
- Boas práticas de desenvolvimento
- Deploy de aplicações web

---

# 🚀 Tecnologias Utilizadas

## Frontend

- React
- Vite
- React Router DOM
- Axios
- Bootstrap
- React Bootstrap
- React Icons

## Backend

- Django
- Django REST Framework
- JWT Authentication
- PostgreSQL

## Banco de Dados

- PostgreSQL

## Ferramentas

- Git
- GitHub
- VS Code

---

# 🏗 Arquitetura do Sistema

O projeto utiliza arquitetura modular baseada em aplicações independentes do Django.

```text
Frontend (React)
        │
        ▼
API REST (Django REST Framework)
        │
        ▼
PostgreSQL
```

---

# 📂 Estrutura do Projeto

```text
VAULTA/

├── backend/
│
│   ├── apps/
│   │   ├── users/
│   │   ├── accounts/
│   │   ├── categories/
│   │   ├── transactions/
│   │   └── reports/
│   │
│   ├── core/
│   │
│   ├── media/
│   ├── static/
│   ├── tests/
│   │
│   ├── .env
│   ├── manage.py
│   └── requirements.txt
│
├── frontend/
│
│   ├── public/
│   ├── src/
│   │
│   ├── .env
│   ├── package.json
│   ├── package-lock.json
│   └── vite.config.js
│
├── docs/
│
├── .gitignore
└── README.md
```

---

# 🎯 Funcionalidades da Versão 1.0

## 👤 Usuários

- Cadastro de usuários
- Login
- Logout
- Atualização de perfil
- Alteração de senha
- Autenticação JWT

---

## 💳 Contas Financeiras

Cadastro e gerenciamento de contas financeiras.

Exemplos:

- Carteira
- Conta Corrente
- Conta Digital
- Poupança

Funcionalidades:

- Criar conta
- Editar conta
- Excluir conta
- Visualizar saldo

---

## 🏷 Categorias

Organização das movimentações financeiras.

Exemplos:

### Receitas

- Salário
- Freelance
- Investimentos

### Despesas

- Alimentação
- Transporte
- Moradia
- Saúde
- Lazer

Funcionalidades:

- Criar categoria
- Editar categoria
- Excluir categoria
- Listar categorias

---

## 💸 Transações

Registro completo das movimentações financeiras.

Campos:

- Descrição
- Valor
- Tipo
- Categoria
- Conta
- Data
- Observação

Funcionalidades:

- Registrar receita
- Registrar despesa
- Editar transação
- Excluir transação
- Filtrar transações

---

## 📊 Dashboard

Visão geral das finanças.

Indicadores:

- Saldo total
- Receitas do mês
- Despesas do mês
- Resultado mensal
- Últimas transações
- Gastos por categoria
- Evolução financeira

---

## 📈 Relatórios

Relatórios financeiros detalhados.

Tipos:

- Relatório mensal
- Relatório por categoria
- Relatório por período

---

# 🗄 Estrutura Inicial do Banco de Dados

## Users

```text
id
name
email
password
created_at
```

## Accounts

```text
id
user_id
name
type
initial_balance
created_at
```

## Categories

```text
id
user_id
name
type
```

## Transactions

```text
id
user_id
account_id
category_id
type
amount
description
date
notes
created_at
```

---

# ⚙️ Configuração do Ambiente

## Backend

Criar ambiente virtual:

```bash
python -m venv .venv
```

Ativar ambiente:

Linux:

```bash
source .venv/bin/activate
```

Windows:

```bash
.venv\Scripts\activate
```

Instalar dependências:

```bash
pip install -r requirements.txt
```

Executar migrações:

```bash
python manage.py migrate
```

Executar servidor:

```bash
python manage.py runserver
```

---

## Frontend

Instalar dependências:

```bash
npm install
```

Executar aplicação:

```bash
npm run dev
```

---

# 🔐 Variáveis de Ambiente

## Backend (.env)

```env
SECRET_KEY=
DEBUG=True

DB_NAME=
DB_USER=
DB_PASSWORD=
DB_HOST=
DB_PORT=
```

---

## Frontend (.env)

```env
VITE_API_URL=http://localhost:8000/api
```

---

# 🛣 Roadmap

## Versão 1.0

- [x] Planejamento do projeto
- [ ] Autenticação JWT
- [ ] Contas financeiras
- [ ] Categorias
- [ ] Transações
- [ ] Dashboard
- [ ] Relatórios
- [ ] Deploy

---

## Versão 1.1

- [ ] Metas financeiras
- [ ] Exportação CSV

---

## Versão 1.2

- [ ] Exportação PDF
- [ ] Tema escuro

---

## Versão 2.0

- [ ] Cartões de crédito
- [ ] Parcelamentos
- [ ] Orçamentos mensais

---

## Versão 3.0

- [ ] Integração Open Finance
- [ ] Sincronização bancária automática

---

# 📚 Objetivos de Aprendizado

O Vaulta também tem como objetivo aprofundar conhecimentos em:

- React
- Django REST Framework
- PostgreSQL
- APIs REST
- Arquitetura de Software
- Controle de Versionamento
- Deploy de Aplicações

---

# 📄 Licença

Este projeto está sendo desenvolvido para fins de estudo, aprendizado e evolução profissional.

Sinta-se livre para utilizar a estrutura como referência em projetos próprios.

---

<div align="center">

### Vaulta © 2026

Controle financeiro inteligente.

</div>