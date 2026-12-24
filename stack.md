# Vaulta --- Stack e Arquitetura

> Documento de referência da stack tecnológica inicial do Vaulta.\
> Escopo inicial: módulo de gestão financeira para Pessoa Física (PF),
> com arquitetura preparada para expansão futura para Pessoa Jurídica
> (PJ) e aplicativos Android/iOS.

## 1. Visão geral

O Vaulta será desenvolvido como uma aplicação web com backend
independente, organizado inicialmente como um **monólito modular**.

A separação entre frontend e backend permitirá que diferentes clientes
--- web, Android e iOS --- utilizem a mesma API e compartilhem as regras
de negócio.

## 2. Stack tecnológica

  -----------------------------------------------------------------------
  Camada                  Tecnologia              Responsabilidade
  ----------------------- ----------------------- -----------------------
  Linguagem               TypeScript              Linguagem principal do
                                                  projeto

  Frontend web            Next.js                 Interface web e
                                                  navegação

  UI e estilos            Tailwind CSS            Estilização da
                                                  interface

  Componentes UI          shadcn/ui               Componentes
                                                  reutilizáveis

  Backend                 NestJS                  API, regras de negócio
                                                  e módulos

  Comunicação             REST API                Comunicação entre
                                                  clientes e backend

  Banco de dados          PostgreSQL              Persistência dos dados

  ORM                     Prisma                  Acesso ao banco e
                                                  migrations

  Validação               Zod                     Validação de dados,
                                                  especialmente nos
                                                  clientes

  Autenticação            Sessões seguras /       Identificação e
                          tokens conforme o       autorização
                          cliente                 

  Hash de senhas          Argon2id                Armazenamento seguro de
                                                  senhas

  Testes                  Vitest                  Testes automatizados

  Containers              Docker                  Ambiente reproduzível
                                                  de desenvolvimento

  Versionamento           Git + GitHub            Histórico e colaboração

  Documentação da API     Swagger / OpenAPI       Documentação dos
                                                  endpoints
  -----------------------------------------------------------------------

### Tecnologias futuras

  -----------------------------------------------------------------------
  Tecnologia              Uso previsto            Prioridade
  ----------------------- ----------------------- -----------------------
  React Native + Expo     Aplicativos Android e   Futura
                          iOS                     

  Redis + BullMQ          Filas e tarefas em      Quando necessário
                          segundo plano           

  Open Finance via        Importação autorizada   Futura
  provedor                de dados financeiros    

  Integração fiscal       Captura e processamento Futura
                          de documentos fiscais   

  Serviço de notificações Alertas nos aplicativos Futura
  push                                            
  -----------------------------------------------------------------------

Essas tecnologias futuras não precisam fazer parte da primeira entrega
do módulo PF.

## 3. Arquitetura

### 3.1. Modelo arquitetural

**Monólito modular:** o backend será uma única aplicação NestJS,
dividida em módulos com responsabilidades bem definidas.

Essa abordagem reduz a complexidade operacional do início do projeto,
mantendo uma organização que permite evoluir o produto.

### 3.2. Visão da aplicação

``` text
                    VAULTA
                       |
          +------------+------------+
          |            |            |
       Web App      Android       iOS
       Next.js    React Native  React Native
          |            |            |
          +------------+------------+
                       |
                  REST API
                       |
                 NestJS Backend
                       |
       +---------------+----------------+
       |       |        |       |        |
      Auth   Users   Accounts  Finance  Reports
                       |
                   Prisma ORM
                       |
                  PostgreSQL
```

Os aplicativos mobile serão clientes independentes da API. Não será
necessário duplicar as regras financeiras no Android ou no iOS.

## 4. Organização inicial dos módulos

O backend deverá ser organizado por domínio funcional. A estrutura
abaixo é uma referência inicial e poderá ser ajustada conforme o
desenvolvimento.

``` text
backend/
└── src/
    ├── auth/
    ├── users/
    ├── workspaces/
    ├── accounts/
    ├── transactions/
    ├── categories/
    ├── credit-cards/
    ├── card-invoices/
    ├── transfers/
    ├── budgets/
    └── reports/
```

### Responsabilidade dos módulos

  Módulo          Responsabilidade
  --------------- -------------------------------------
  Auth            Autenticação, sessões e credenciais
  Users           Dados e configurações do usuário
  Workspaces      Separação dos ambientes PF e PJ
  Accounts        Contas bancárias e carteiras
  Transactions    Receitas, despesas e lançamentos
  Categories      Categorias e subcategorias
  Credit Cards    Cartões de crédito
  Card Invoices   Faturas e seus lançamentos
  Transfers       Transferências entre contas
  Budgets         Orçamentos e limites
  Reports         Indicadores, consultas e relatórios

## 5. Diretrizes para o banco de dados

Mesmo que a primeira versão seja voltada somente para PF, o modelo de
dados deverá permitir a expansão para PJ.

### 5.1. Workspaces

Cada ambiente financeiro será representado por um `workspace`.

Exemplos:

-   Workspace PF: finanças pessoais do usuário.
-   Workspace PJ: finanças de uma empresa.

Os registros financeiros deverão pertencer ao workspace correspondente,
evitando mistura de informações entre ambientes.

### 5.2. Entidades iniciais

-   `User`
-   `Workspace`
-   `Account`
-   `Transaction`
-   `Category`
-   `CreditCard`
-   `CardInvoice`
-   `Transfer`
-   `Budget`

Os relacionamentos, campos e restrições definitivos serão especificados
durante a modelagem do banco.

### 5.3. Regras importantes

-   Utilizar tipos decimais apropriados para valores monetários; não
    utilizar `float` ou `double` para armazenar dinheiro.
-   Definir moeda e precisão de forma consistente.
-   Garantir que consultas e operações respeitem o `workspace_id` e as
    permissões do usuário.
-   Utilizar transações do banco em operações que alterem múltiplos
    registros.
-   Registrar eventos relevantes de auditoria, especialmente alterações
    financeiras.
-   Definir regras claras para estornos, exclusões e correções de
    lançamentos.

## 6. Segurança

Como o Vaulta tratará dados financeiros, segurança deverá ser
considerada desde a primeira versão.

Diretrizes iniciais:

-   Utilizar HTTPS em ambientes publicados.
-   Armazenar senhas com Argon2id, nunca em texto puro.
-   Proteger cookies de sessão com `HttpOnly`, `Secure` e `SameSite`,
    quando aplicável.
-   Implementar autorização no backend; não confiar apenas em controles
    de interface.
-   Validar dados recebidos pela API.
-   Aplicar isolamento entre usuários e workspaces em todas as
    operações.
-   Não expor segredos, chaves ou credenciais no repositório.
-   Manter logs sem registrar senhas, tokens ou dados financeiros
    sensíveis desnecessários.
-   Planejar backups e testar a restauração.
-   Utilizar controle de acesso e trilhas de auditoria para operações
    críticas.

A estratégia de autenticação deverá considerar os diferentes clientes. O
mecanismo escolhido para a web não deve ser acoplado de forma que impeça
o uso seguro por aplicativos mobile.

## 7. Estratégia para o aplicativo mobile

Quando o módulo PF web estiver estável, poderão ser desenvolvidos
aplicativos com:

-   **React Native:** interface mobile.
-   **Expo:** ferramentas de desenvolvimento e build.
-   **TypeScript:** linguagem compartilhada.
-   **TanStack Query:** comunicação e sincronização de dados com a API.
-   **Expo SecureStore:** armazenamento seguro de credenciais no
    dispositivo.

Android e iOS poderão compartilhar a maior parte do código. Recursos
nativos, como notificações push, biometria, câmera e armazenamento
offline, poderão exigir implementações específicas.

## 8. Escopo do MVP --- PF

A primeira versão deverá priorizar o controle financeiro pessoal.

Ordem inicial sugerida:

1.  Autenticação e cadastro do usuário.
2.  Estrutura de workspace PF.
3.  Cadastro de contas e carteiras.
4.  Cadastro de categorias.
5.  Registro de receitas e despesas.
6.  Transferências entre contas.
7.  Cartões de crédito e faturas.
8.  Dashboard e relatórios.
9.  Orçamentos e metas.

### Fora do escopo inicial

Os itens abaixo poderão ser adicionados em etapas posteriores:

-   Aplicativos Android e iOS.
-   Integração Open Finance.
-   Sincronização automática com bancos.
-   Consolidação de investimentos.
-   Captura automática de notas fiscais.
-   Assistente de IA via WhatsApp.
-   Módulo financeiro PJ.
-   Filas e processamento assíncrono, caso a necessidade ainda não
    exista.

## 9. Ambiente de desenvolvimento

Ferramentas recomendadas:

-   Node.js em versão LTS compatível com as dependências.
-   Gerenciador de pacotes npm ou pnpm; escolher um e manter o padrão no
    repositório.
-   Git.
-   Docker e Docker Compose.
-   Visual Studio Code ou editor equivalente.
-   PostgreSQL em container durante o desenvolvimento, se conveniente.

O arquivo `.env` deverá permanecer fora do versionamento. O repositório
deverá incluir um `.env.example` sem credenciais reais.

## 10. Princípios de arquitetura

1.  **Backend independente:** regras de negócio não devem depender do
    Next.js ou de componentes visuais.
2.  **API documentada:** endpoints e contratos devem ser documentados
    com OpenAPI.
3.  **Validação em camadas:** validar entradas nos clientes e,
    obrigatoriamente, no backend.
4.  **Separação PF/PJ:** preparar o domínio para múltiplos workspaces
    sem misturar dados.
5.  **Precisão financeira:** representar valores monetários com tipos
    decimais adequados.
6.  **Evolução incremental:** adicionar infraestrutura apenas quando
    houver necessidade concreta.
7.  **Testabilidade:** manter regras de negócio testáveis sem depender
    da interface.
8.  **Segurança por padrão:** autorização e isolamento de dados devem
    ser aplicados no servidor.

------------------------------------------------------------------------

## Resumo da stack

-   **Web:** Next.js + TypeScript + Tailwind CSS + shadcn/ui
-   **Mobile futuro:** React Native + Expo
-   **Backend:** NestJS + TypeScript + REST API
-   **Banco de dados:** PostgreSQL
-   **ORM:** Prisma
-   **Validação:** Zod
-   **Autenticação:** sessões seguras / estratégia compatível com mobile
-   **Senhas:** Argon2id
-   **Testes:** Vitest
-   **Infraestrutura:** Docker
-   **Versionamento:** Git + GitHub
-   **Documentação:** Swagger / OpenAPI

**Decisão arquitetural:** iniciar com um monólito modular, backend
independente e API REST compartilhada entre web e futuros aplicativos
mobile.
