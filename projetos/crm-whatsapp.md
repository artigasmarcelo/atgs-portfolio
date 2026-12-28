# CRM de atendimento via WhatsApp

[← Voltar ao portfólio](../README.md)

**Área:** Atendimento empresarial · CRM · Integrações

## Desafio

Organizar conversas de atendimento, distribuir solicitações entre departamentos e preservar um histórico consistente dentro de uma plataforma multiempresa.

## Solução

Aplicação web de atendimento centralizado com caixa de entrada, gerenciamento de conversas, transferências internas, departamentos e histórico de mensagens.

## Destaques técnicos

- Integração com a WhatsApp Business Platform.
- Processamento de eventos por webhooks.
- Interface adaptada para desktop e dispositivos móveis.
- Arquitetura serverless com Cloudflare Workers e D1.
- Controle de acesso e contexto por empresa.

## Interface real | ambiente de demonstração

Capturas produzidas a partir das interfaces originais do projeto, executadas em uma prévia local isolada. Sessões, dados e respostas da API são simulados; não há conexão com o ambiente comercial. Os nomes, as mensagens, as filas e os usuários exibidos são exemplos fictícios. Nenhuma mensagem foi enviada ao WhatsApp durante a captura.

### Inbox e atendimento desktop

Central de conversas com filtros, indicação de fila, histórico de mensagens, informações do contato e ações de transferência e encerramento.

![Central de atendimento CRM com dados de demonstração](../assets/crm-inbox-desktop-demo.png)

### Experiência mobile

Lista de conversas e visualização do atendimento em tela de celular.

<img src="../assets/crm-inbox-mobile-demo.png" width="310" alt="Inbox do CRM no celular com conversas fictícias"> <img src="../assets/crm-conversa-mobile-demo.png" width="310" alt="Conversa de demonstração do CRM no celular">

## Visão conceitual e arquitetura

O CRM utiliza uma arquitetura serverless para centralizar mensagens, triagem e atendimento humano. A aplicação tem interface React e TypeScript, API Hono em Cloudflare Workers e banco Cloudflare D1. O modelo prevê empresas, usuários, departamentos e canais separados.

### 1. Arquitetura da aplicação e comunicação

```mermaid
flowchart TD
    CLIENT["Cliente no WhatsApp"] <--> META["WhatsApp Business Platform"]
    META --> EVENT["Webhook<br/>Recebimento de eventos"]
    EVENT --> CHECK["Validação de eventos e canal"]
    CHECK --> CRM["API CRM<br/>Hono + Cloudflare Workers"]
    TEAM["Operadores e supervisores"] <--> UI["Interface React + TypeScript<br/>Desktop e mobile"]
    UI <--> CRM
    CRM --> AUTH["Autenticação, sessão e permissões"]
    AUTH --> TEN["Contexto da empresa e setores"]
    TEN --> QUEUE["Conversas, filas e transferências"]
    TEN --> BOT["Triagem configurável"]
    QUEUE & BOT --> DB[("Cloudflare D1<br/>Mensagens e histórico")]
    CRM --> SEND["Envio de respostas"]
    SEND --> META
    CRM --> LOG["Eventos de atendimento"]
    LOG --> DB

    classDef core fill:#dcfce7,stroke:#16a34a,color:#14532d
    classDef interface fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    classDef storage fill:#fef3c7,stroke:#d97706,color:#78350f
    class CRM,AUTH,TEN,QUEUE,BOT,SEND,CHECK core
    class CLIENT,META,EVENT,TEAM,UI interface
    class DB,LOG storage
```

| Camada | Responsabilidade |
| --- | --- |
| Interface | Inbox, histórico, administração de equipes, triagem e atendimento em desktop e celular. |
| API | Regras de negócio, autorização de ações e comunicação com a plataforma de mensagens. |
| Integração | Recepção de webhooks, identificação do canal, envio de mensagens e tratamento de eventos. |
| Persistência | Empresas, usuários, contatos, conversas, mensagens e eventos em D1, com evolução por migrations. |
| Segurança | Sessão autenticada, controle de acesso por empresa e departamento e validações do webhook. |

### 2. Jornada do atendimento

```mermaid
flowchart TD
    A["Nova mensagem"] --> B["Identificação do contato e canal"]
    B --> C{"Conversa em andamento?"}
    C -->|Sim| D["Continuidade do atendimento"]
    C -->|Não| E["Triagem inicial"]
    E --> F["Menu de opções configurável"]
    F --> G["Fila do departamento"]
    G --> H["Operador assume a conversa"]
    D --> I["Histórico e mensagens"]
    H --> I
    I --> J{"Ação de atendimento"}
    J -->|Responder| K["Envio da resposta"]
    K --> I
    J -->|Transferir| L["Outro departamento ou fila"]
    L --> H
    J -->|Encerrar| M["Encerramento"]
    I & L & M -.-> N["Registro dos eventos"]
    M --> O["Histórico preservado"]

    classDef core fill:#dcfce7,stroke:#16a34a,color:#14532d
    classDef control fill:#fef3c7,stroke:#d97706,color:#78350f
    class A,B,D,E,F,G,H,I,K,L,M,O core
    class C,J,N control
```

O fluxo acima resume a triagem, continuidade de conversas, atribuição, transferência, resposta e encerramento. As regras dependem da configuração de cada empresa e do estado da conversa.

### 3. Organização multiempresa

```mermaid
flowchart TD
    E["Empresa"] --> CH["Canais WhatsApp"]
    E --> MEMBERS["Vínculos de usuários"]
    USERS["Usuários"] --> MEMBERS
    E --> DEPT["Departamentos"]
    MEMBERS --> AGENT["Agentes por departamento"]
    DEPT --> AGENT
    E --> CONTACT["Contatos"]
    CH --> CONV["Conversas"]
    CONTACT --> CONV
    DEPT --> CONV
    CONV --> MSG["Mensagens"]
    CONV --> EV["Eventos do atendimento"]
    AGENT -.-> CONV

    classDef root fill:#dcfce7,stroke:#16a34a,color:#14532d
    classDef data fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    class E root
    class CH,MEMBERS,USERS,DEPT,AGENT,CONTACT,CONV,MSG,EV data
```

### 4. Recursos e evolução

| Área | Situação no projeto |
| --- | --- |
| Atendimento | Inbox, histórico, filas, atribuição, transferências, encerramento e notas internas. |
| Triagem | Administração de menu e configurações de encaminhamento. |
| Mobile | Interface responsiva, ajustes para inbox mobile e recursos de PWA. |
| Segurança | Autenticação, escopo de acesso e validações; código inclui tratamento de assinatura do webhook. |
| WhatsApp | Integração oficial com recepção de eventos e envio de mensagens, em validação operacional. |
| Expansão | Integração futura com outros sistemas empresariais, sem pressupor compartilhamento de sessão ou banco. |

Os diagramas são funcionais e baseados nas estruturas existentes. Não demonstram uma homologação comercial concluída nem expõem a configuração do ambiente.

## Situação

Projeto comercial em desenvolvimento. A documentação pública não contém conversas, números de telefone ou informações de configuração.

