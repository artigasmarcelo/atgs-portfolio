# Chefera | Gestão de restaurantes e PDV

[← Voltar ao portfólio](../README.md)

**Área:** Food service · Gestão empresarial · Integrações

## Desafio

Centralizar a operação de restaurantes em uma aplicação que conecte atendimento, vendas, pedidos, mesas, caixa e delivery.

## Solução

Sistema web com módulos para operação de balcão, mesas, delivery próprio, pedidos de aplicativos externos, gestão de produtos, clientes, usuários, permissões e relatórios.

## Destaques técnicos

- Frontend responsivo em React.
- Backend modular em NestJS com Prisma e PostgreSQL.
- Controle de acesso e isolamento entre empresas.
- Integrações de pedidos e eventos com plataformas de delivery.
- Validação de fluxos e auditoria de operações.

## Interface real | ambiente de demonstração

As capturas abaixo foram produzidas a partir dos componentes originais do Chefera, executados em uma prévia isolada com sessão e dados fictícios. A interface, o layout responsivo e os indicadores são os do projeto existente. A prévia não está conectada ao backend comercial, às plataformas de delivery ou a dados de clientes.

### Dashboard desktop

![Dashboard Chefera com dados fictícios no desktop](../assets/dashboard-chefera-demo.png)

### Dashboard mobile

<img src="../assets/dashboard-chefera-mobile-demo.png" width="300" alt="Dashboard Chefera responsivo com dados fictícios no celular">

### Salão e gerenciamento de mesas

Visão das mesas do restaurante, com identificação de mesas livres, ocupadas ou aguardando pagamento, quantidade de pessoas e observações do atendimento.

![Salão Chefera com mesas em diferentes situações de atendimento e dados fictícios](../assets/chefera-salao-demo.png)

### Central de pedidos por aplicativos

Lista de pedidos externos e acompanhamento do fluxo de atendimento. A versão demonstrada exibe o fluxo do iFood com pedidos fictícios.

![Central de pedidos de aplicativos com dados fictícios](../assets/chefera-pedidos-apps-demo.png)

### Detalhamento de pedido iFood

Visualização dos itens e informações de um pedido de demonstração, com os controles disponíveis na interface original.

![Detalhes de um pedido iFood fictício](../assets/chefera-pedido-ifood-demo.png)

### Integrações com plataformas de delivery

Painel de configuração dos conectores externos, exibindo a estrutura de integração e o estágio de desenvolvimento de cada plataforma.

| Plataforma | Situação do projeto |
| --- | --- |
| iFood | Fluxo de pedidos implementado, com validações de integração. |
| 99Food | Em homologação, incluindo testes de retirada na loja. |
| Keeta | Integração prevista, ainda não finalizada. |
| Uber | Conector previsto para evolução futura. |

![Configurações de integração do Chefera com status ilustrativos](../assets/chefera-integracoes-demo.png)

### Configuração 99Food

Tela de autorização, ambiente sandbox e preferências operacionais do conector, ainda em evolução. Nenhuma credencial ou identificação comercial é exibida.

![Configuração do conector 99Food em ambiente de demonstração](../assets/chefera-99food-demo.png)

Os pedidos, os estabelecimentos e os estados de conexão apresentados nas capturas são fictícios. As imagens demonstram a interface existente na versão do código utilizada, não uma conexão ativa com as plataformas ou uma homologação concluída.

## Visão conceitual e arquitetura

O Chefera foi estruturado como uma aplicação web modular para centralizar a operação do restaurante, da abertura do atendimento até o controle financeiro e os relatórios gerenciais. A arquitetura considera múltiplas empresas, permissões por perfil e integração com serviços externos.

Os diagramas representam uma visão funcional de alto nível baseada nos módulos e no modelo de dados existentes. Não representam a topologia de produção, nem indicam que todos os conectores externos estejam homologados.

### 1. Arquitetura da aplicação

```mermaid
flowchart TD
    U["Operadores, caixa, gerência e administração"] --> WEB["Frontend web responsivo<br/>React + TypeScript"]
    WEB --> API["API REST<br/>NestJS + TypeScript"]
    API --> AUTH["Autenticação, sessão e permissões"]
    AUTH --> CONTEXT["Contexto da empresa"]

    subgraph MOD["Módulos de negócio"]
        direction TB
        OP["Operação<br/>Períodos, salão, balcão e delivery"]
        PED["Pedidos e pagamentos<br/>Itens, contas e cancelamentos"]
        CAD["Cadastros<br/>Produtos, categorias e clientes"]
        FIN["Financeiro<br/>Caixa e movimentações"]
        STORE["Loja<br/>Estoque e vendas"]
        REP["Relatórios gerenciais"]
        CONF["Configurações<br/>Impressão e fiscal"]
        INT["Integrações externas"]
    end

    CONTEXT --> OP & PED & CAD & FIN & STORE & REP & CONF & INT
    CONTEXT --> AUD["Auditoria e rastreabilidade"]
    OP & PED & CAD & FIN & STORE & REP & CONF & INT & AUD --> ORM["Prisma ORM"]
    ORM --> DB[("PostgreSQL<br/>Dados vinculados à empresa")]
    INT <--> FOOD["Plataformas de delivery"]
    CONF --> IMP["Configuração de impressoras"]
    CONF -.-> FISC["Emissão fiscal em evolução"]

    classDef interface fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    classDef core fill:#dcfce7,stroke:#16a34a,color:#14532d
    classDef storage fill:#fef3c7,stroke:#d97706,color:#78350f
    classDef external fill:#f3e8ff,stroke:#9333ea,color:#581c87
    class WEB,API interface
    class AUTH,CONTEXT,OP,PED,CAD,FIN,STORE,REP,CONF,INT,AUD core
    class ORM,DB storage
    class FOOD,IMP,FISC external
```

| Camada | Responsabilidade |
| --- | --- |
| Interface | Telas responsivas para operação, configurações, cadastros e acompanhamento gerencial. |
| API | Validação de solicitações, regras de negócio e comunicação entre os módulos. |
| Segurança | Autenticação, contexto de sessão, permissões e identificação da empresa. |
| Persistência | Modelagem relacional, transações e evolução do banco por migrations com Prisma e PostgreSQL. |
| Integrações | Comunicação com plataformas de pedidos, tratamento de eventos, acompanhamento de status e registros de integração. |

### 2. Fluxo operacional do restaurante

```mermaid
flowchart TD
    START["Abertura da operação<br/>Período e caixa"]
    START --> SAL["Salão<br/>Mesa e atendimento"]
    START --> BAL["Balcão"]
    START --> DEL["Delivery próprio"]
    START --> APP["Aplicativos externos"]

    SAL & BAL & DEL --> PED["Pedido interno<br/>Produtos, itens e valores"]
    PED --> AT["Acompanhamento do atendimento"]
    AT --> ACC["Conta ou total do pedido"]
    ACC --> PAY["Registro do pagamento"]
    PAY --> END["Encerramento do atendimento"]
    END --> CASH["Movimentações e fechamento de caixa"]
    CASH --> REPORT["Relatórios de vendas, produtos,<br/>canais, pagamentos e caixa"]

    APP --> EXT["Central de pedidos externos"]
    EXT --> STATE["Recebimento e acompanhamento<br/>dos estados de cada plataforma"]
    STATE --> ACT["Ações conforme o conector<br/>Confirmação, preparo e entrega"]

    PED -.-> PRINT["Impressão configurável"]
    AT & PAY & CASH -.-> AUD["Registros de auditoria"]

    classDef primary fill:#dcfce7,stroke:#16a34a,color:#14532d
    classDef external fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    classDef control fill:#fef3c7,stroke:#d97706,color:#78350f
    class START,SAL,BAL,DEL,PED,AT,ACC,PAY,END primary
    class APP,EXT,STATE,ACT external
    class PRINT,AUD,CASH,REPORT control
```

A operação interna e os pedidos externos são apresentados em fluxos distintos. Cada plataforma de delivery possui seus próprios estados e regras de integração. O fechamento financeiro interno considera os lançamentos registrados no sistema, sem pressupor conciliação automática com todas as plataformas.

### 3. Integrações de delivery e estágio dos conectores

```mermaid
flowchart TD
    IF["iFood<br/>Fluxo implementado em validação"] <--> IFC["Conector iFood"]
    N99["99Food<br/>Em homologação"] <--> N99C["Conector 99Food"]
    K["Keeta<br/>Planejado"] -.-> FUT["Estrutura para expansão"]
    UB["Uber<br/>Previsto"] -.-> FUT

    IFC & N99C --> EVT["Eventos e pedidos externos"]
    EVT --> STORE[("Persistência de pedidos,<br/>eventos e estados externos")]
    IFC & N99C --> LOG["Logs e diagnóstico"]
    STORE --> VIEW["Acompanhamento operacional<br/>Conforme suporte de cada conector"]
    VIEW --> ACT["Ações permitidas por plataforma"]
    ACT --> IFC & N99C

    IFC <--> SHIP["iFood Shipping<br/>Cotações, entregas e rastreamento"]
    FUT -.-> EVT

    classDef active fill:#dcfce7,stroke:#16a34a,color:#14532d
    classDef testing fill:#fef3c7,stroke:#d97706,color:#78350f
    classDef planned fill:#f1f5f9,stroke:#64748b,color:#334155
    classDef processing fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    class IF,IFC,SHIP active
    class N99,N99C testing
    class K,UB,FUT planned
    class EVT,STORE,LOG,VIEW,ACT processing
```

As ações disponíveis variam por provedor. O iFood possui fluxos de autorização, eventos, pedidos e logística em implementação e validação. O 99Food permanece em homologação. O suporte operacional completo e a liberação comercial de cada integração dependem das validações correspondentes. Keeta e Uber aparecem como possibilidades de expansão, não como integrações concluídas.

### 4. Organização dos dados e controle multiempresa

```mermaid
flowchart TD
    E["Empresa"] --> U["Usuários e perfis"]
    E --> P["Períodos de operação"]
    E --> M["Mesas"]
    E --> CAT["Categorias e produtos"]
    E --> C["Clientes"]
    E --> FIN["Caixa e movimentações"]
    E --> EXT["Integrações externas"]
    E --> LOJA["Loja, estoque e vendas"]
    E --> AUD["Auditoria"]

    M --> AT["Atendimentos"]
    P --> AT
    AT --> PED["Pedidos"]
    CAN["Atendimentos de balcão e delivery"] --> PED
    E --> CAN
    PED --> ITEM["Itens do pedido"]
    CAT --> ITEM
    PED --> PG["Pagamentos"]
    AT --> CONTA["Contas de mesa"]
    CONTA --> PG
    EXT --> EXTP["Eventos, pedidos externos e logs"]

    classDef root fill:#dcfce7,stroke:#16a34a,color:#14532d
    classDef data fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    classDef control fill:#fef3c7,stroke:#d97706,color:#78350f
    class E root
    class P,M,CAT,C,AT,PED,CAN,ITEM,PG,CONTA,EXT,EXTP,LOJA data
    class U,FIN,AUD control
```

A empresa é o contexto central para os dados operacionais. A estrutura relaciona estabelecimento, usuários, períodos, atendimentos, pedidos, pagamentos e integrações. Os vínculos do diagrama são conceituais e não substituem o modelo relacional completo.

### 5. Capacidades técnicas e evolução

| Área | Recursos presentes no projeto |
| --- | --- |
| Operação | Abertura e fechamento de períodos, gestão de mesas, balcão, delivery e pedidos. |
| Financeiro | Pagamentos, contas de mesa, movimentos e abertura/fechamento de caixa. |
| Loja | Cadastros de produtos, movimentação de estoque e vendas. |
| Gestão | Relatórios de vendas, produtos, canais, pagamentos, loja e caixa. |
| Segurança | Sessão, permissões, controle multiempresa e mecanismos de proteção de login. |
| Auditoria | Registro de operações e consultas de eventos de integração. |
| Impressão | Cadastro de impressoras, layout e destinos de impressão. |
| Fiscal | Configurações por estabelecimento, upload de certificado e testes de conexão; emissão fiscal ainda em evolução. |
| Qualidade | Testes automatizados de autenticação, permissões, operações, relatórios, integrações, impressão e fiscal, incluindo testes com PostgreSQL. |

## Situação

Projeto comercial em desenvolvimento e homologação de integrações. Não representa a disponibilização pública do sistema de produção.

