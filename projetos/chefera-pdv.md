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

