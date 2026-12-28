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

## Fluxo conceitual

```mermaid
flowchart LR
  A[Cliente e equipamento] --> B[Diagnóstico]
  B --> C[Peças e serviços]
  C --> D[Orçamento em PDF]
  D --> E[Acompanhamento]
```

