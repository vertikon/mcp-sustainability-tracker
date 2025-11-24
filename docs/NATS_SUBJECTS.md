# NATS Subjects Documentation

Este documento descreve todos os subjects NATS utilizados no MCP-HULK para comunicação entre serviços.

## Visão Geral

O MCP-HULK utiliza NATS JetStream para comunicação assíncrona entre componentes. Os subjects seguem o padrão hierárquico do NATS.

## Convenções de Nomenclatura

- **Formato:** `mcp-sustainability-tracker.<componente>.<ação>.<recurso>`
- **Exemplo:** `mcp-sustainability-tracker.state.update.mcp`
- **Wildcards:** `*` para qualquer palavra, `>` para qualquer sufixo

## Subjects por Componente

### State Management (B3)

#### Estado de MCPs
- `mcp-sustainability-tracker.state.mcp.create` - Criação de novo MCP
- `mcp-sustainability-tracker.state.mcp.update` - Atualização de MCP existente
- `mcp-sustainability-tracker.state.mcp.delete` - Exclusão de MCP
- `mcp-sustainability-tracker.state.mcp.snapshot` - Criação de snapshot de estado

#### Eventos de Estado
- `mcp-sustainability-tracker.state.events.>` - Todos os eventos de estado
- `mcp-sustainability-tracker.state.events.mcp` - Eventos relacionados a MCPs
- `mcp-sustainability-tracker.state.events.template` - Eventos relacionados a templates
- `mcp-sustainability-tracker.state.events.deployment` - Eventos relacionados a deployments

#### Cache
- `mcp-sustainability-tracker.state.cache.invalidate` - Invalidação de cache
- `mcp-sustainability-tracker.state.cache.update` - Atualização de cache

### MCP Protocol (B2)

#### Operações MCP
- `mcp-sustainability-tracker.mcp.generate` - Geração de projeto MCP
- `mcp-sustainability-tracker.mcp.validate` - Validação de projeto MCP
- `mcp-sustainability-tracker.mcp.deploy` - Deploy de projeto MCP
- `mcp-sustainability-tracker.mcp.status` - Status de operações MCP

#### Handlers
- `mcp-sustainability-tracker.mcp.handlers.>` - Todos os handlers MCP
- `mcp-sustainability-tracker.mcp.handlers.tools` - Handlers de tools
- `mcp-sustainability-tracker.mcp.handlers.resources` - Handlers de resources

### AI Layer (B6)

#### Operações de IA
- `mcp-sustainability-tracker.ai.chat` - Requisições de chat
- `mcp-sustainability-tracker.ai.rag` - Operações de RAG
- `mcp-sustainability-tracker.ai.memory` - Operações de memória
- `mcp-sustainability-tracker.ai.finetune` - Operações de fine-tuning

#### Modelos
- `mcp-sustainability-tracker.ai.models.>` - Operações com modelos
- `mcp-sustainability-tracker.ai.models.load` - Carregamento de modelo
- `mcp-sustainability-tracker.ai.models.unload` - Descarregamento de modelo

### Infrastructure (B7)

#### Mensageria
- `mcp-sustainability-tracker.infrastructure.messaging.>` - Mensagens de infraestrutura
- `mcp-sustainability-tracker.infrastructure.storage.>` - Operações de storage
- `mcp-sustainability-tracker.infrastructure.compute.>` - Operações de compute

### Services Layer (B15)

#### Orquestração
- `mcp-sustainability-tracker.services.orchestration.>` - Operações de orquestração
- `mcp-sustainability-tracker.services.workflows.>` - Workflows de serviços

### Monitoring (B14)

#### Métricas
- `mcp-sustainability-tracker.monitoring.metrics.>` - Publicação de métricas
- `mcp-sustainability-tracker.monitoring.alerts` - Alertas do sistema

#### Health Checks
- `mcp-sustainability-tracker.monitoring.health.>` - Health checks de componentes

## Padrões de Uso

### Request/Response
Para operações síncronas, use o padrão request/reply do NATS:
- **Request:** `mcp-sustainability-tracker.<componente>.<ação>`
- **Reply:** `_INBOX.<unique-id>`

### Pub/Sub
Para eventos assíncronos:
- **Publisher:** Publica em `mcp-sustainability-tracker.<componente>.<evento>`
- **Subscriber:** Subscreve em `mcp-sustainability-tracker.<componente>.<evento>` ou `mcp-sustainability-tracker.<componente>.>` para múltiplos eventos

### JetStream
Para garantia de entrega e persistência:
- **Stream:** `MCP_HULK_STREAM`
- **Consumer:** `mcp-sustainability-tracker-consumer-<componente>`

## Exemplos de Uso

### Publicar Evento de Criação de MCP
```go
nc.Publish("mcp-sustainability-tracker.state.mcp.create", data)
```

### Subscrever a Todos os Eventos de Estado
```go
nc.Subscribe("mcp-sustainability-tracker.state.events.>", handler)
```

### Request/Response para Validação
```go
msg, err := nc.Request("mcp-sustainability-tracker.mcp.validate", data, timeout)
```

## Segurança

- Todos os subjects são prefixados com `mcp-sustainability-tracker.` para evitar conflitos
- Use autenticação NATS para proteger os subjects
- Considere usar JetStream para operações críticas que requerem garantia de entrega

## Manutenção

Este documento deve ser atualizado sempre que novos subjects forem adicionados ao sistema.

**Última atualização:** 2025-11-18

