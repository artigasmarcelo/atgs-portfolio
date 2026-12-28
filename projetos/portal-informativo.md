# Portal informativo comunitário

[← Voltar ao portfólio](../README.md)

**Área:** Portais web · Experiência mobile · Organização de informações

## Desafio

Facilitar a consulta e o compartilhamento de informações úteis em uma comunidade, com boa experiência em dispositivos móveis.

## Solução

Portal web responsivo com diretório de serviços, pesquisa, organização de informações e recursos de compartilhamento.

## Destaques técnicos

- Interface responsiva com navegação simplificada.
- Busca e ordenação de registros.
- Apresentação resumida para celular e visualização de detalhes.
- Compartilhamento de informações com links.
- Hospedagem em Cloudflare Pages.

## Interface real | ambiente de demonstração

Capturas produzidas a partir das interfaces originais do projeto, executadas em uma prévia local isolada. Sessões, dados e respostas da API são simulados; não há conexão com o ambiente comercial. A marca e o nome da comunidade foram anonimizados; todos os registros de serviços, unidades e indicações são fictícios.

### Diretório de serviços desktop

Consulta em tabela com busca, filtros por tipo, ordenação e identificação de indicações externas.

![Diretório de serviços do portal comunitário anonimizado](../assets/portal-servicos-desktop-demo.png)

### Versão mobile

Listagem resumida e detalhes de um serviço com opções de compartilhamento.

<img src="../assets/portal-servicos-mobile-demo.png" width="310" alt="Portal de serviços no celular com registros fictícios"> <img src="../assets/portal-detalhes-mobile-demo.png" width="310" alt="Detalhes de serviço fictício no celular">

## Visão conceitual e arquitetura

Portal responsivo com frontend HTML, CSS e JavaScript, hospedagem Cloudflare Pages, API em Pages Functions e dados compartilhados em D1. A consulta pública e a administração autenticada possuem responsabilidades diferentes.

### 1. Arquitetura do portal

```mermaid
flowchart TD
    V["Visitante<br/>Celular ou computador"] --> WEB["Portal responsivo"]
    ADM["Administrador"] --> LOGIN["Área autenticada"]
    WEB --> QUERY["Pesquisa, listagem e detalhes"]
    LOGIN --> MAN["Cadastro e manutenção de serviços e publicações"]
    QUERY & MAN --> API["Cloudflare Pages Functions"]
    API --> DB[("Cloudflare D1<br/>Serviços e publicações")]
    QUERY --> SH["Compartilhamento de informações"]
    LOGIN --> SESSION["Controle de sessão"]
    SESSION --> DB

    classDef core fill:#dcfce7,stroke:#16a34a,color:#14532d
    classDef storage fill:#fef3c7,stroke:#d97706,color:#78350f
    class WEB,QUERY,MAN,SH,API core
    class DB,SESSION storage
```

### 2. Jornada de consulta e publicação

```mermaid
flowchart TD
    A["Acesso ao portal"] --> B["Diretório de serviços"]
    A --> C["Outras informações"]
    B --> D["Busca e ordenação"]
    D --> E["Registro resumido"]
    E --> F["Detalhes e referência<br/>Morador ou indicação"]
    F --> G["Compartilhamento do registro"]
    C --> H["Consulta às publicações"]
    I["Administração"] --> J["Cadastro e atualização"]
    J --> B & C

    classDef core fill:#dcfce7,stroke:#16a34a,color:#14532d
    class A,B,C,D,E,F,G,H,I,J core
```

| Área | Recursos |
| --- | --- |
| Consulta | Busca, ordenação, visualização resumida no celular e detalhes. |
| Conteúdo | Diretório de serviços e publicações informativas. |
| Administração | Cadastro e atualização de registros com acesso autenticado. |
| Infraestrutura | Cloudflare Pages, Pages Functions e D1, sem dependência de build do frontend. |
| Privacidade | Demonstração pública do projeto sem nomes, contatos ou identificação da comunidade. |

A arquitetura é uma visão funcional e não inclui registros pessoais do portal original.

## Confidencialidade

A identidade da comunidade e as informações pessoais dos participantes foram omitidas.

