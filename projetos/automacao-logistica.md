# Consultoria | WMS, WCS e automação intralogística

[← Voltar ao portfólio](../README.md)

**Área:** Logística · Integração de sistemas · Consultoria técnica

## Objetivo

Apoiar empresas no planejamento técnico e na preparação de integrações entre sistemas de gestão de armazéns, sistemas de controle e equipamentos de automação logística.

## Escopo de atuação

- Análise da documentação de APIs e interfaces existentes.
- Mapeamento das informações e eventos necessários à automação.
- Definição de fluxos e contratos de comunicação entre WMS, WCS e sistemas relacionados.
- Orientação técnica e recomendações de arquitetura.
- Preparação de integrações com sorters e outras soluções de intralogística.
- Planejamento de validação e tratamento de exceções.

## Demonstração visual | interfaces conceituais

As imagens abaixo são protótipos visuais originais criados para ilustrar possíveis interfaces de gestão de armazém, supervisão de automação e acompanhamento de integrações. Todos os indicadores, volumes, eventos e estados são fictícios. Não são capturas de sistemas de clientes, nem de uma implantação em produção.

### WMS | Gestão e operação do armazém

Exemplo de painel com indicadores de pedidos e volumes, ocupação de estoque, produtividade por hora e acompanhamento de ondas de separação até a expedição.

![Protótipo conceitual WMS com indicadores de estoque, produtividade e ondas de separação](../assets/logistica-wms-conceito.png)

### WCS | Supervisão do sorter

Exemplo de supervisão com representação esquemática de esteira, leitura, volumes, chutes, ocupação de destinos e exceções operacionais. O desenho é funcional e não representa uma linha física específica nem permite comandar equipamentos.

![Protótipo conceitual WCS com mapa de esteira, sorter, chutes e status de volumes](../assets/logistica-wcs-conceito.png)

### Monitor de integração WMS e WCS

Exemplo visual de acompanhamento de eventos entre sistemas, correlação de mensagens, confirmações, tratamento de exceções e estrutura ilustrativa de um contrato de dados. As mensagens e os estados não correspondem a uma API real de fornecedor.

![Protótipo conceitual de monitor de integrações com rastreamento de eventos e exemplo de mensagem](../assets/logistica-events-conceito.png)

## Arquitetura conceitual de referência

O foco da consultoria é preparar as interfaces do WMS para a automação, definir responsabilidades, documentar contratos e estabelecer critérios de integração e validação. A referência de cada desenho é o processo logístico: o WMS informa e acompanha a demanda operacional; o WCS coordena a automação conforme o equipamento e as interfaces disponíveis.

### 1. Arquitetura integrada: ERP, WMS, WCS e automação

```mermaid
flowchart TD
    ERP["ERP / OMS<br/>Pedidos, cadastros e informações comerciais"] <--> WMS
    subgraph G["WMS | Gestão logística"]
        WMS["Orquestração do armazém"]
        IN["Recebimento e armazenagem"]
        EST["Estoque, endereços e reservas"]
        OUT["Ondas, picking, packing e expedição"]
        WMS --> IN & EST & OUT
    end

    OUT -->|Tarefas, volumes e destinos| INT
    INT -->|Confirmações e exceções| WMS
    subgraph I["Integração de sistemas"]
        INT["Serviço de integração / API"]
        MAP["Validação e mapeamento de dados"]
        PERSIST["Persistência de eventos e correlação"]
        MON["Monitoramento e reconciliação"]
        INT --> MAP & PERSIST & MON
    end
    INT <-->|Solicitações e eventos| WCS
    subgraph C["WCS | Coordenação da automação"]
        WCS["Gerenciamento de tarefas e estados"]
        ROUTE["Regras de destino e capacidade"]
        EQ["Interface de comunicação com equipamentos"]
        WCS --> ROUTE --> EQ
    end
    EQ <--> PLC["Controle industrial<br/>Conforme fornecedor e projeto"]
    PLC <--> S["Sorter, leitores e transportadores"]
    WCS -.-> MON

    classDef business fill:#dcfce7,stroke:#16a34a,color:#14532d
    classDef integration fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    classDef equipment fill:#fef3c7,stroke:#d97706,color:#78350f
    class ERP,WMS,IN,EST,OUT business
    class INT,MAP,PERSIST,MON,WCS,ROUTE,EQ integration
    class PLC,S equipment
```

| Camada | Responsabilidade de referência |
| --- | --- |
| ERP / OMS | Origem de pedidos, cadastros e informações comerciais, conforme escopo. |
| WMS | Planejamento e execução logística, posição e reserva de estoque, ondas, tarefas e confirmação de resultados. |
| Integração | Validação, tradução dos contratos, autenticação, correlação de mensagens, persistência de eventos e reconciliação. |
| WCS | Coordenação de tarefas automatizadas, estados da operação, regras de destino e retorno de eventos. |
| Controle industrial | Controle físico, intertravamentos e funções de segurança conforme projeto e fornecedor. A integração administrativa não substitui as proteções do equipamento. |
| Equipamentos | Leitura, movimentação, classificação e sinalização de volumes. |

A camada de integração pode ser independente, embutida no WMS ou distribuída entre os sistemas. A origem da decisão de roteamento deve ser acordada; pode estar no WMS, WCS ou em outro serviço responsável.

## WMS | Fluxos operacionais detalhados

### 2. Recebimento, conferência e armazenagem

```mermaid
flowchart TD
    A["Pedido de compra / aviso de recebimento"] --> B["Agendamento e chegada à doca"]
    B --> C["Identificação de volumes e produtos"]
    C --> D["Conferência física<br/>Quantidade, lote, série, validade ou condição"]
    D --> E{"Conferência conforme?"}
    E -->|Não| F["Registrar divergência e segregar<br/>conforme procedimento"]
    F --> G{"Regularização aprovada?"}
    G -->|Não| H["Tratamento de devolução ou bloqueio"]
    G -->|Sim| I["Confirmar entrada conforme autorização"]
    E -->|Sim| I
    I --> J["Definir endereço de armazenagem"]
    J --> K{"Endereço disponível e compatível?"}
    K -->|Não| L["Replanejar endereço ou aguardar vaga"]
    L --> J
    K -->|Sim| M["Gerar tarefa de putaway"]
    M --> N["Movimentar e confirmar no endereço"]
    N --> O["Atualizar saldo, localização e disponibilidade"]
    O --> P["Disponibilizar estoque conforme regras"]
    I & N & H -.-> AUD["Histórico e rastreabilidade"]

    classDef normal fill:#dcfce7,stroke:#16a34a,color:#14532d
    classDef decision fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    classDef exception fill:#fef3c7,stroke:#d97706,color:#78350f
    class A,B,C,D,I,J,M,N,O,P normal
    class E,G,K decision
    class F,H,L,AUD exception
```

O fluxo considera entrada física, validação documental, regras de compatibilidade de endereço e liberação de estoque. Produtos com controle de lote, validade, temperatura, número de série ou qualidade podem exigir etapas adicionais.

### 3. Estoque, reposição e inventário

```mermaid
flowchart TD
    A["Estoque disponível por endereço"] --> B["Monitorar saldo e demanda de picking"]
    B --> C{"Área de picking exige reposição?"}
    C -->|Sim| D["Selecionar estoque de reserva<br/>Critério definido pelo negócio"]
    D --> E["Gerar tarefa de reposição"]
    E --> F["Confirmar origem e destino"]
    F --> G["Atualizar saldos e disponibilidade"]
    C -->|Não| H["Manter acompanhamento"]
    G & H --> I["Contagem cíclica ou inventário"]
    I --> J["Comparar quantidade física e sistêmica"]
    J --> K{"Existe divergência?"}
    K -->|Não| L["Concluir contagem"]
    K -->|Sim| M["Recontagem e análise da causa"]
    M --> N{"Ajuste autorizado?"}
    N -->|Sim| O["Registrar ajuste e motivo"]
    N -->|Não| P["Manter divergência em análise"]
    O & L --> Q["Saldo reconciliado"]
    P --> M
    F & O -.-> R["Trilha de movimentações"]

    classDef normal fill:#dcfce7,stroke:#16a34a,color:#14532d
    classDef decision fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    classDef exception fill:#fef3c7,stroke:#d97706,color:#78350f
    class A,B,D,E,F,G,H,I,J,L,Q normal
    class C,K,N decision
    class M,O,P,R exception
```

O desenho separa a reposição operacional da correção de inventário. A alteração de saldo deve respeitar as permissões, os motivos definidos e o histórico de movimentações.

### 4. Pedido, ondas, picking, packing e expedição

```mermaid
flowchart TD
    A["Pedido de saída recebido do ERP / OMS"] --> B["Validar cadastro, itens, quantidades e prioridade"]
    B --> C{"Estoque disponível?"}
    C -->|Não| D["Tratar ruptura, pendência ou atendimento parcial"]
    D --> E["Reavaliar após resolução"]
    E --> B
    C -->|Sim| F["Reservar estoque"]
    F --> G["Planejar onda e gerar tarefas"]
    G --> H["Executar picking por endereço"]
    H --> I{"Itens separados conferem?"}
    I -->|Não| J["Registrar falta ou divergência"]
    J --> K["Replanejar tarefa ou tratar pedido"]
    K --> H
    I -->|Sim| L["Conferência e packing"]
    L --> M["Identificar volume e vínculo com pedido / onda"]
    M --> N{"Automação prevista para o volume?"}
    N -->|Sim| O["Publicar tarefa e destino ao WCS"]
    O --> P["Aguardar confirmação da classificação"]
    P --> Q{"Classificação confirmada?"}
    Q -->|Não| R["Tratar exceção e reconciliar"]
    R --> P
    Q -->|Sim| S["Consolidar volume por rota ou doca"]
    N -->|Não| S
    S --> T["Conferir carga e documentos"]
    T --> U["Confirmar expedição"]
    U --> V["Atualizar saldo e pedido no WMS"]
    V --> W["Retorno ao ERP / OMS"]

    classDef normal fill:#dcfce7,stroke:#16a34a,color:#14532d
    classDef integration fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    classDef exception fill:#fef3c7,stroke:#d97706,color:#78350f
    class A,B,F,G,H,L,M,S,T,U,V,W normal
    class C,I,N,O,P,Q integration
    class D,E,J,K,R exception
```

Os marcos de reserva, separação, classificação e expedição são distintos. O contato com o sorter não comprova a saída física do pedido. A baixa de estoque e as confirmações ao ERP devem seguir a política de negócio definida para cada etapa.

## WCS | Supervisão da automação e sorter

### 5. Ciclo de classificação de um volume

```mermaid
flowchart TD
    A["Tarefa, volume e destino recebidos"] --> B["Validar dados e registrar tarefa"]
    B --> C{"Tarefa aceita?"}
    C -->|Não| D["Retornar rejeição com motivo"]
    C -->|Sim| E["Confirmar recebimento ao WMS"]
    E --> F["Aguardar evento de entrada e leitura"]
    F --> G{"Identificação válida?"}
    G -->|Não| X["Registrar exceção de identificação"]
    G -->|Sim| H["Associar leitura à tarefa vigente"]
    H --> I{"Destino conhecido e disponível?"}
    I -->|Não| Y["Registrar exceção de destino"]
    I -->|Sim| J["Encaminhar instrução lógica de destino<br/>pela interface do fornecedor"]
    J --> K["Aguardar resultado físico de classificação"]
    K --> L{"Resultado confirmado?"}
    L -->|Sim| M["Registrar classificação concluída"]
    L -->|Não| Z["Registrar divergência ou ausência de retorno"]
    M --> N["Publicar evento com volume, destino e estado"]
    N --> O["WMS confirma recebimento do resultado"]
    X & Y & Z --> EX["Fluxo de exceção e conferência"]
    EX --> RET["Publicar estado e motivo ao WMS"]
    B & F & M & EX -.-> LOG["Histórico de eventos e correlação"]

    classDef normal fill:#dcfce7,stroke:#16a34a,color:#14532d
    classDef integration fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    classDef exception fill:#fef3c7,stroke:#d97706,color:#78350f
    class A,B,E,F,H,J,K,M,N,O normal
    class C,G,I,L integration
    class D,X,Y,Z,EX,RET,LOG exception
```

O recebimento de uma tarefa é um marco de integração; a leitura, o direcionamento e a confirmação física são marcos operacionais independentes. A implementação real depende das interfaces e das condições de segurança da linha.

### 6. Exceções operacionais, disponibilidade de destinos e retomada

```mermaid
flowchart TD
    A["Evento de exceção identificado"] --> B{"Origem da exceção"}
    B -->|Identificação| C["Sem leitura / código não reconhecido"]
    B -->|Destino| D["Destino indisponível ou divergente"]
    B -->|Comunicação| E["Timeout ou ausência de confirmação"]
    B -->|Equipamento| F["Indisponibilidade sinalizada pelo controle industrial"]
    C & D & E & F --> G["Preservar tarefa e registrar motivo, evento e correlação"]
    G --> H["Informar WMS / monitoramento"]
    H --> I{"Estado físico confirmado?"}
    I -->|Não| J["Solicitar conferência e conciliar situação"]
    I -->|Sim| K["Comparar resultado com a tarefa original"]
    J --> K
    K --> L{"Ação definida e autorizada?"}
    L -->|Não| M["Manter pendência e escalar operação"]
    M --> J
    L -->|Sim| N{"Tratamento aplicável"}
    N -->|Reprocessar mensagem| O["Reenviar evento sem duplicar a execução"]
    N -->|Nova tarefa| P["Gerar nova instrução vinculada à anterior"]
    N -->|Encerrar exceção| Q["Registrar resultado da conferência"]
    O & P & Q --> R["Reconciliar WMS, WCS e retorno físico"]
    R --> S["Encerrar pendência e preservar histórico"]

    classDef normal fill:#dcfce7,stroke:#16a34a,color:#14532d
    classDef decision fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    classDef exception fill:#fef3c7,stroke:#d97706,color:#78350f
    class G,H,J,K,O,P,Q,R,S normal
    class B,I,L,N decision
    class A,C,D,E,F,M exception
```

Reprocessar uma mensagem não significa executar fisicamente o volume outra vez. Antes de criar nova tarefa, é necessário conciliar a situação real e a autorização operacional. Regras de recirculação ou desvio para conferência somente se aplicam quando previstas pelo fornecedor, pelo projeto e pela operação segura.

## Integração WMS e WCS | APIs, contratos e eventos

Os exemplos de API a seguir constituem um contrato fictício de referência, criado para demonstrar a abordagem de consultoria. Não são endpoints oficiais de Atlante, de um sorter específico ou de outro fornecedor. Protocolos, esquemas, autenticação e semântica HTTP devem ser definidos e validados com os responsáveis pelos sistemas.

### 7. Sequência ponta a ponta

```mermaid
sequenceDiagram
    participant W as WMS
    participant I as Serviço de integração
    participant C as WCS
    participant P as Controle industrial
    W->>I: Solicitação de classificação com ID e destino
    I->>I: Autenticar, validar e registrar solicitação
    I-->>W: Recebimento persistido ou rejeição
    I->>C: Encaminhar tarefa correlacionada
    C-->>I: Tarefa aceita ou rejeitada
    I-->>W: Evento de aceite ou rejeição
    alt Tarefa aceita
        P->>C: Evento de leitura do volume
        C->>C: Identificar tarefa e validar disponibilidade
        alt Volume identificado e destino disponível
            C->>P: Encaminhar destino pela interface definida
            P-->>C: Resultado físico da classificação
            C->>I: Publicar evento de resultado
            I->>I: Deduplicar e persistir evento
            I-->>C: Confirmação de recebimento do evento
            I->>W: Entregar resultado correlacionado
            W->>W: Atualizar estado logístico
            W-->>I: Confirmação de aplicação
        else Identificação ou destino em exceção
            C->>I: Evento de exceção com motivo
            I->>W: Informar pendência e referência
            W-->>I: Confirmação de recebimento
        end
    else Tarefa rejeitada
        W->>W: Analisar motivo e corrigir demanda
    end
```

Há três confirmações distintas: recebimento persistido pela integração, aceite operacional da tarefa pelo WCS e resultado físico da classificação. O WMS não deve confundir essas confirmações.

### 8. Exemplo de catálogo de endpoints REST

| Método e rota ilustrativa | Direção | Finalidade | Resposta esperada |
| --- | --- | --- | --- |
| `POST /api/v1/sortation/tasks` | WMS para integração/WCS | Criar solicitação correlacionada de classificação | 202 se recebida para processamento |
| `GET /api/v1/sortation/tasks/{taskId}` | WMS/integrador consulta | Consultar estado conhecido e última atualização | 200 |
| `GET /api/v1/sortation/destinations` | WMS/integrador consulta | Consultar destinos e disponibilidade informada | 200 |
| `POST /api/v1/events` | WCS para receptor de eventos | Notificar leitura, aceite, resultado ou exceção | 200 ou 202 conforme contrato |
| `GET /api/v1/events?correlationId=...` | Suporte/integrador consulta | Consultar eventos correlacionados para diagnóstico | 200 |
| `GET /api/v1/health` | Monitoramento autorizado | Consultar disponibilidade da API | 200 ou 503 |

As rotas acima são alternativas de referência. Dependendo do fornecedor, a integração pode usar APIs REST, webhooks, filas, mensageria ou mecanismos específicos de automação.

### 9. Exemplos de payload JSON

#### Solicitação de classificação

```http
POST /api/v1/sortation/tasks
Content-Type: application/json
Authorization: Bearer <token>
Idempotency-Key: DEMO-0008462-CREATE
X-Correlation-Id: DEMO-0008462
```

```json
{
  "schemaVersion": 1,
  "correlationId": "DEMO-0008462",
  "taskId": "TASK-010024",
  "warehouseId": "CD-DEMO-01",
  "orderId": "PED-DEMO-0127",
  "waveId": "OND-0127",
  "volumeId": "VOL-008462",
  "barcode": "DEMO-008462",
  "destination": "CH-01",
  "createdAt": "2026-12-28T17:32:38.020Z"
}
```

#### Aceite de recebimento da integração

Exemplo de resposta assíncrona HTTP 202. O estado `RECEIVED` representa somente o recebimento da solicitação, não a conclusão da classificação.

```json
{
  "taskId": "TASK-010024",
  "correlationId": "DEMO-0008462",
  "status": "RECEIVED",
  "receivedAt": "2026-12-28T17:32:38.065Z"
}
```

#### Evento de classificação concluída

```json
{
  "schemaVersion": 1,
  "eventId": "EVT-DEMO-001",
  "correlationId": "DEMO-0008462",
  "taskId": "TASK-010024",
  "eventType": "volume.classificado",
  "source": "WCS",
  "volumeId": "VOL-008462",
  "requestedDestination": "CH-01",
  "actualDestination": "CH-01",
  "result": "confirmado",
  "occurredAt": "2026-12-28T17:32:40.226Z"
}
```

#### Evento de exceção

```json
{
  "schemaVersion": 1,
  "eventId": "EVT-DEMO-002",
  "correlationId": "DEMO-0008464",
  "taskId": "TASK-010026",
  "eventType": "volume.excecao",
  "source": "WCS",
  "volumeId": "VOL-008464",
  "result": "pendente",
  "reasonCode": "NO_READ",
  "occurredAt": "2026-12-28T17:32:43.000Z"
}
```

Neste exemplo, o ID do volume na exceção é uma referência lógica previamente conhecida; quando a leitura não puder ser associada a um volume, esse campo deverá ser omitido ou tratado conforme contrato, usando a referência do evento de leitura.

| Campo | Finalidade |
| --- | --- |
| `taskId` | Identidade estável da tarefa no fluxo. |
| `volumeId` | Identificação do volume, quando conhecida. |
| `correlationId` | Rastrear o mesmo fluxo entre componentes e eventos. |
| `eventId` | Identidade única do evento para deduplicação. |
| `schemaVersion` | Versão do contrato de mensagem. |
| `requestedDestination` / `actualDestination` | Distinguir destino solicitado de destino efetivamente confirmado. |
| `occurredAt` | Data e hora do evento em UTC, distinta do horário de recebimento. |
| `reasonCode` | Motivo acordado para tratamento de exceção. |

### 10. Estados da tarefa e transições

```mermaid
stateDiagram-v2
    [*] --> Recebida
    Recebida --> Rejeitada: dados invalidos
    Recebida --> Aceita: tarefa registrada no WCS
    Aceita --> AguardandoLeitura
    AguardandoLeitura --> Identificada: leitura associada
    AguardandoLeitura --> Excecao: leitura inconsistente
    Identificada --> Direcionada: destino validado
    Identificada --> Excecao: destino indisponivel
    Direcionada --> Classificada: resultado confirmado
    Direcionada --> Excecao: retorno divergente
    Classificada --> ConfirmadaWMS: resultado aplicado
    Excecao --> EmConferencia: reconciliar
    EmConferencia --> Identificada: retomada autorizada da mesma tarefa
    EmConferencia --> EncerradaComExcecao: tratamento concluido
    Rejeitada --> [*]
    ConfirmadaWMS --> [*]
    EncerradaComExcecao --> [*]
```

O modelo é ilustrativo. As transições reais, inclusive cancelamentos, correções, reabertura e eventual criação de uma nova tarefa, dependem do contrato. Um estado final não deve ser sobrescrito por um evento atrasado sem regra explícita de reconciliação.

### 11. Retornos, idempotência e tolerância a falhas

| HTTP | Interpretação de referência | Tratamento esperado |
| --- | --- | --- |
| 200 | Operação de consulta ou confirmação processada. | Registrar o estado retornado. |
| 202 | Recebido para processamento assíncrono. | Aguardar evento ou consultar estado. |
| 400 / 422 | Requisição inválida ou regra de validação não atendida. | Corrigir dados antes de nova tentativa. |
| 401 / 403 | Identidade inválida ou permissão insuficiente. | Corrigir autenticação ou autorização. |
| 409 | Conflito de estado ou tentativa incompatível com a chave de idempotência. | Consultar tarefa e resolver divergência. |
| 429 | Limite de requisições excedido. | Respeitar intervalo informado e política de tentativa. |
| 500 / 503 | Falha transitória ou serviço indisponível. | Repetir com limite, intervalo progressivo e o mesmo identificador quando permitido. |

```mermaid
flowchart TD
    A["Solicitação ou evento recebido"] --> B["Autenticação e validação do contrato"]
    B --> C{"Válido?"}
    C -->|Não| D["Rejeitar com motivo"]
    C -->|Sim| E{"Identificador já registrado?"}
    E -->|Sim| F{"Conteúdo compatível?"}
    F -->|Sim| G["Retornar resultado existente<br/>Sem repetir efeito"]
    F -->|Não| H["Registrar conflito e rejeitar"]
    E -->|Não| I["Gravar identidade e conteúdo durável"]
    I --> J["Aplicar ou enfileirar ação conforme contrato"]
    J --> K{"Resultado conhecido?"}
    K -->|Sim| L["Atualizar estado e confirmar"]
    K -->|Não| M["Consultar estado e conciliar"]
    M --> N{"Falha transitória confirmada?"}
    N -->|Sim| O["Nova tentativa limitada com mesma identidade"]
    O --> J
    N -->|Não| P["Registrar pendência para investigação"]
    L & G --> Q["Histórico correlacionado"]
    D & H & P --> Q

    classDef normal fill:#dcfce7,stroke:#16a34a,color:#14532d
    classDef decision fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    classDef exception fill:#fef3c7,stroke:#d97706,color:#78350f
    class A,B,G,I,J,L,Q normal
    class C,E,F,K,N decision
    class D,H,M,O,P exception
```

A persistência da identidade e a aplicação do efeito precisam ter garantias adequadas ao desenho (por exemplo, transação, restrição de unicidade e registro de estado). Timeout não equivale a falha de execução. A nova tentativa só é segura quando a operação é idempotente ou o estado anterior foi reconciliado.

### 12. Segurança, observabilidade e evolução do contrato

- Autenticação entre serviços com credenciais de máquina, conforme padrão acordado (por exemplo, OAuth 2.0, mTLS ou mecanismo do fornecedor).
- Autorização por ambiente, sistema e escopo; comunicação criptografada e credenciais fora do código e dos logs.
- Validação de esquema, limites de tamanho, versão da mensagem, assinatura de callbacks quando exigida pelo contrato e proteção contra repetição indevida.
- Registro de eventos com identificador, correlação, direção, estado, latência e motivo de falha, evitando conteúdo sensível desnecessário.
- Métricas de volume de eventos, taxa de confirmação, tempo de confirmação, acúmulo de pendências e divergências de reconciliação.
- Controle de mudanças com versionamento, documentação dos campos obrigatórios, compatibilidade, cenários de erro e critérios de aceite.

## Preparação técnica e homologação

### 13. Processo de consultoria e validação

```mermaid
flowchart TD
    A["Diagnóstico dos sistemas existentes"] --> B["Mapear processos e responsabilidades"]
    B --> C["Inventariar interfaces e restrições do fornecedor"]
    C --> D["Definir contrato de APIs e eventos"]
    D --> E["Criar cenários e dados de homologação"]
    E --> F["Teste isolado de cada interface"]
    F --> G{"Contrato e comportamento validados?"}
    G -->|Não| H["Documentar falha e orientar correção"]
    H --> F
    G -->|Sim| I["Teste integrado ponta a ponta"]
    I --> J["Testar exceções, duplicidade e indisponibilidade"]
    J --> K["Reconciliar estados WMS, WCS e execução"]
    K --> L{"Critérios de aceite atendidos?"}
    L -->|Não| H
    L -->|Sim| M["Documentação, evidências e plano de implantação"]
    M --> N["Aprovação pelos times responsáveis"]

    classDef normal fill:#dcfce7,stroke:#16a34a,color:#14532d
    classDef decision fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    classDef exception fill:#fef3c7,stroke:#d97706,color:#78350f
    class A,B,C,D,E,F,I,J,K,M,N normal
    class G,L decision
    class H exception
```

### 14. Cenários de teste de referência

| Cenário | Critério de aceite ilustrativo |
| --- | --- |
| Tarefa normal | Volume, tarefa, destino e evento de resultado correlacionados corretamente. |
| Volume sem leitura | Exceção registrada e encaminhada sem confirmar destino fictício. |
| Destino indisponível | Pendência identificada e tratada de acordo com a regra acordada. |
| Evento duplicado | Mesmo evento não gera atualização financeira, logística ou física duplicada. |
| Evento fora de ordem | Estado anterior não sobrescreve indevidamente um estado posterior confirmado. |
| Timeout após envio | Estado consultado antes de repetir uma ação potencialmente já executada. |
| Serviço indisponível | Pendências persistidas ou recuperáveis segundo o contrato; retomada e reconciliação verificadas. |
| Retorno divergente | Destino solicitado e resultado informado comparados; exceção auditável. |
| Recuperação / reinicialização | Estado persistido e retomada testada sem perda ou duplicação de efeitos. |
| Carga e desempenho | Latência, vazão, capacidade de filas e limites testados conforme metas acordadas com o fornecedor. |

A arquitetura é conceitual. Interfaces, responsabilidades, protocolos, critérios de segurança e parâmetros de desempenho dependem dos equipamentos, dos sistemas existentes e do desenho operacional de cada cliente. A documentação não comprova implantação específica nem homologação industrial.

## Entregáveis possíveis

- Mapeamento de eventos e interfaces.
- Documentação de integração e requisitos técnicos.
- Recomendações de arquitetura e critérios de validação.
- Plano técnico de preparação para a automação.

**Observação:** esta página apresenta o escopo de consultoria oferecido, sem afirmar a conclusão de uma implantação específica nem divulgar clientes ou fornecedores.

