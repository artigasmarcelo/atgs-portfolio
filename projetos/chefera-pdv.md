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

