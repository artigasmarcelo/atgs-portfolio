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

## Visão conceitual

```mermaid
flowchart LR
  A[Operadores do restaurante] --> B[Interface web]
  B --> C[API de gestão]
  C --> D[(Banco de dados)]
  C <--> E[Plataformas de delivery]
```

## Situação

Projeto comercial em desenvolvimento e homologação de integrações. Não representa a disponibilização pública do sistema de produção.

