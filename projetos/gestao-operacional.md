# Sistema de gestão operacional

[← Voltar ao portfólio](../README.md)

**Área:** Gestão empresarial · Operações · Financeiro

## Desafio

Organizar atividades operacionais e financeiras em uma plataforma que facilite o acompanhamento dos registros e a rastreabilidade.

## Solução

Sistema web com gestão de produtos, estoque, registros financeiros, contas a pagar e receber, emissão de registros e relatórios operacionais.

## Destaques técnicos

- Organização de contas e estados de operações financeiras.
- Registro de ações e histórico para auditoria.
- Identificação de produtos por etiquetas e QR Code.
- Separação de ambientes de desenvolvimento, homologação e produção.
- Rotinas de backup e armazenamento de arquivos.

## Interface real | ambiente de demonstração

Capturas produzidas a partir das interfaces originais do projeto, executadas em uma prévia local isolada. Sessões, dados e respostas da API são simulados; não há conexão com o ambiente comercial. A identificação do cliente foi substituída por um nome genérico. As imagens apresentam os módulos em execução isolada, sem acesso ao banco comercial.

### Resumo financeiro

Indicadores do período, valores pagos e recebidos, saldos pendentes e acompanhamento visual das movimentações. Todos os valores são fictícios.

![Resumo financeiro do sistema de gestão com valores de demonstração](../assets/gestao-financeiro-dashboard-demo.png)

### Auditoria administrativa

Indicadores de atividades e lista de eventos por usuário, módulo, ação e referência. Os registros não correspondem a operações reais.

![Painel de auditoria administrativa com registros fictícios](../assets/gestao-auditoria-demo.png)

## Visão conceitual e arquitetura

A plataforma organiza o ciclo de atendimento técnico de equipamentos, os registros comerciais e os controles financeiros. O projeto usa uma aplicação web com backend TypeScript em Cloudflare Workers, persistência D1 e armazenamento de fotos em R2.

### 1. Arquitetura da aplicação

```mermaid
flowchart TD
    U["Operadores e administração"] --> WEB["Interface web modular"]
    WEB --> API["API TypeScript<br/>Cloudflare Workers"]
    API --> AUTH["Autenticação e permissões por grupo e ação"]
    AUTH --> CAD["Clientes e cadastro de equipamentos"]
    AUTH --> OP["Entradas, saídas e histórico técnico"]
    AUTH --> ORC["Orçamentos e referências comerciais"]
    AUTH --> FIN["Financeiro, faturamento e recibos"]
    AUTH --> REL["Relatórios técnicos e gerenciais"]
    AUTH --> AUD["Auditoria"]
    CAD & OP & ORC & FIN & REL & AUD --> DB[("Cloudflare D1")]
    OP --> R2[("Cloudflare R2<br/>Fotos de equipamentos")]
    ORC --> EMAIL["Envio de orçamentos por e-mail"]
    OP --> LABEL["Etiquetas e QR Code"]

    classDef core fill:#dcfce7,stroke:#16a34a,color:#14532d
    classDef storage fill:#fef3c7,stroke:#d97706,color:#78350f
    classDef interface fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    class AUTH,CAD,OP,ORC,FIN,REL,AUD core
    class DB,R2 storage
    class WEB,API,EMAIL,LABEL interface
```

### 2. Ciclo de atendimento técnico e comercial

```mermaid
flowchart TD
    A["Cadastro do cliente e equipamento"] --> B["Registro de entrada"]
    B --> C["Identificação por etiqueta e QR Code"]
    B --> D["Fotos e informações técnicas"]
    C & D --> E["Avaliação e registros técnicos"]
    E --> F["Orçamento de peças e serviços"]
    F --> G["Envio e acompanhamento da proposta"]
    G --> H{"Situação do orçamento"}
    H -->|Aprovado| I["Execução e registros comerciais"]
    H -->|Não aprovado| J["Tratamento conforme situação"]
    H -->|Em análise| G
    I --> K["Faturamento e financeiro"]
    I & J --> L["Registro de saída do equipamento"]
    L --> M["Histórico do cliente e equipamento"]
    K --> N["Contas e recibos"]
    B & F & K & L -.-> O["Auditoria"]

    classDef core fill:#dcfce7,stroke:#16a34a,color:#14532d
    classDef control fill:#fef3c7,stroke:#d97706,color:#78350f
    class A,B,C,D,E,F,G,I,J,K,L,M,N core
    class H,O control
```

O diagrama apresenta a relação entre entrada, avaliação, orçamento e saída. Nem todo atendimento percorre as mesmas etapas, e os registros comerciais variam conforme a situação do equipamento e a aprovação da proposta.

### 3. Controle financeiro e rastreabilidade

```mermaid
flowchart TD
    REG["Registros comerciais e financeiros"] --> AR["Contas a receber"]
    REG --> AP["Contas a pagar"]
    AR & AP --> PARC["Parcelamentos e vencimentos"]
    PARC --> MOVE["Registro de recebimento ou pagamento"]
    MOVE --> STATUS["Atualização da situação da conta"]
    MOVE --> REV["Estorno quando aplicável"]
    REV --> STATUS
    STATUS --> REPORT["Consultas, recibos e relatórios"]
    MOVE & REV -.-> AUD["Trilha de auditoria"]

    classDef core fill:#dcfce7,stroke:#16a34a,color:#14532d
    classDef control fill:#fef3c7,stroke:#d97706,color:#78350f
    class REG,AR,AP,PARC,MOVE,STATUS,REPORT core
    class REV,AUD control
```

### 4. Recursos de engenharia

| Área | Recursos do projeto |
| --- | --- |
| Operação | Cadastros, entradas, saídas, histórico de serviços, identificação e registros técnicos. |
| Comercial | Orçamentos detalhados, vínculo com registros operacionais e envio por e-mail. |
| Financeiro | Contas a pagar e receber, parcelamentos, registros, estornos e recibos. |
| Documentação | Fotos em armazenamento de objetos, relatórios técnicos e impressão configurável. |
| Segurança | Login individual, grupos, permissões por ação e auditoria. |
| Infraestrutura | Workers, D1, R2, migrations, versionamento Git e ambientes separados. |

A visão é conceitual, baseada nos módulos e estruturas do projeto, sem disponibilizar dados de equipamentos, clientes ou lançamentos reais.

## Confidencialidade

A empresa atendida, os dados financeiros e os detalhes operacionais internos foram omitidos.

