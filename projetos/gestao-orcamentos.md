# ATGS | Sistema de gestão de orçamentos

[← Voltar ao portfólio](../README.md)

**Área:** Serviços técnicos · Gestão comercial · Automação

## Desafio

Substituir a criação manual de orçamentos por um fluxo centralizado, com padronização de informações e acompanhamento das propostas.

## Solução

Aplicação responsiva para cadastro de clientes e equipamentos, criação de propostas com serviços e peças, registro de diagnósticos e controle de situações comerciais.

## Destaques técnicos

- Cadastro centralizado de clientes e equipamentos.
- Composição de itens, valores e observações.
- Exportação de propostas em PDF.
- Acompanhamento de orçamentos aprovados, recusados e em análise.
- Interface responsiva para uso no computador e celular.

## Interface real | ambiente de demonstração

Capturas produzidas a partir das interfaces originais do projeto, executadas em uma prévia local isolada. Sessões, dados e respostas da API são simulados; não há conexão com o ambiente comercial. Os clientes, equipamentos, valores e ordens apresentados são exemplos fictícios.

### Dashboard comercial

Indicadores mensais, distribuição das situações dos orçamentos e valores por categoria.

![Dashboard comercial ATGS com dados fictícios](../assets/orcamentos-dashboard-demo.png)

### Elaboração de orçamento

Cadastro dos dados do cliente, equipamento, modelo, número de série e acessórios.

![Editor de orçamento ATGS com dados fictícios](../assets/orcamentos-editor-demo.png)

### Diagnóstico, peças e serviços

Composição do orçamento com avaliação técnica, itens, quantidades, valores e total, incluindo a ação de impressão ou PDF disponível na interface.

![Composição de itens e diagnóstico do orçamento de demonstração](../assets/orcamentos-itens-demo.png)

## Visão conceitual e arquitetura

Sistema independente para organizar o atendimento técnico e a elaboração de propostas. A aplicação utiliza frontend web responsivo, Cloudflare Pages Functions, D1 e geração de documento pelo navegador.

### 1. Arquitetura da aplicação

```mermaid
flowchart TD
    U["Operador ATGS"] --> UI["Interface web responsiva<br/>HTML, CSS e JavaScript"]
    UI --> API["Cloudflare Pages Functions"]
    API --> AUTH["Autenticação e sessão"]
    AUTH --> CLIENT["Clientes e referências"]
    AUTH --> EQUIP["Equipamentos e acessórios"]
    AUTH --> CAT["Catálogo de peças e serviços"]
    AUTH --> ORC["Orçamentos, itens e situações"]
    CLIENT & EQUIP & CAT & ORC --> DB[("Cloudflare D1")]
    ORC --> PDF["Visualização e impressão em PDF"]
    ORC --> REPORT["Acompanhamento e relatórios"]

    classDef core fill:#dcfce7,stroke:#16a34a,color:#14532d
    classDef storage fill:#fef3c7,stroke:#d97706,color:#78350f
    class AUTH,CLIENT,EQUIP,CAT,ORC,REPORT core
    class DB storage
```

### 2. Fluxo comercial e organização dos dados

```mermaid
flowchart TD
    A["Cadastro do cliente"] --> B["Equipamento e itens recebidos"]
    B --> C["Sintomas, diagnóstico e observações"]
    C --> D["Itens de peças e serviços"]
    CAT["Catálogo de referência"] --> D
    D --> E["Composição de valores e orçamento"]
    E --> F["Documento PDF pelo navegador"]
    E --> G["Acompanhamento da situação"]
    G --> H["Em análise"]
    G --> I["Aprovado"]
    G --> J["Recusado"]
    H & I & J --> K["Histórico de situação e acompanhamento"]

    classDef core fill:#dcfce7,stroke:#16a34a,color:#14532d
    classDef control fill:#fef3c7,stroke:#d97706,color:#78350f
    class A,B,C,D,E,F,G,CAT core
    class H,I,J,K control
```

| Área | Recursos |
| --- | --- |
| Cadastros | Clientes, referência de indicação, equipamentos e acessórios. |
| Propostas | Diagnóstico, itens, valores, observações e composição do orçamento. |
| Persistência | Valores em centavos, histórico de situações e evolução do esquema por migrations. |
| Saída | Documento para impressão ou PDF pelo navegador e compartilhamento. |
| Controle | Sessões de acesso, acompanhamento comercial e consultas. |

Visão baseada na estrutura do projeto, sem divulgar cadastros nem propostas reais.

