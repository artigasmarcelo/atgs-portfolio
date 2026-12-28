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

## Visão conceitual

```mermaid
flowchart LR
  A[Canal de mensagens] <--> B[Serviço de integração]
  B <--> C[CRM]
  C --> D[(Histórico de atendimento)]
  E[Equipe de atendimento] <--> C
```

## Situação

Projeto comercial em desenvolvimento. A documentação pública não contém conversas, números de telefone ou informações de configuração.

