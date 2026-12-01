# FDD: Sistema de Webhooks de Notificação de Pedidos

- **Versão:** 1.0.0
- **Data:** 2026-12-01
- **Responsável:** Engenharia OMS (Backend & Plataforma)
- **Documentos relacionados:** [PRD](PRD.md) | [RFC](RFC.md) | [ADRs](adrs/) | [Tracker](TRACKER.md)

---

## 1. Contexto e motivação técnica

O OMS (`order-management-api`) gerencia o ciclo de vida de pedidos em `src/modules/orders/order.service.ts` com máquina de estados definida em `src/modules/orders/order.status.ts` (`PENDING`, `PAID`, `PROCESSING`, `SHIPPED`, `DELIVERED`, `CANCELLED`), controle transacional de estoque e trilha de auditoria em `order_status_history`. Atualmente não há mecanismo de publicação de eventos ou notificações externas.

Este FDD especifica, em nível acionável de implementação, o módulo `src/modules/webhooks/` e o processo worker `src/worker.ts` responsáveis por:
- Gerenciar configurações de webhooks outbound por cliente (`Customer`);
- Registrar eventos de transição de status atomicamente na tabela `webhook_outbox` dentro da transação de `OrderService.changeStatus`;
- Entregar notificações HTTPS assinadas com `HMAC-SHA256`, retentativas com backoff exponencial, histórico de entregas e Dead Letter Queue (DLQ) com replay manual por `ADMIN`.

---

## 2. Objetivos técnicos

- **Atomicidade transacional:** 100% das mudanças de status confirmadas em `OrderService.changeStatus` que possuam webhooks ativos inscritos devem persistir o evento na `webhook_outbox` na mesma transação MySQL ([ADR-001](adrs/ADR-001-outbox-no-mysql.md)).
- **Latência de disparo:** Intervalo de polling de **2 segundos** no worker, garantindo entrega inicial abaixo do limite de **10 segundos** acordado com os clientes ([ADR-002](adrs/ADR-002-worker-separado-em-polling.md)).
- **Resiliência controlada:** Timeout HTTP de **10 segundos**, até **5 tentativas de retry** (`1m`, `5m`, `30m`, `2h`, `12h` — janela total ~15h) e persistência de falhas permanentes em `webhook_dead_letter` ([ADR-003](adrs/ADR-003-retry-backoff-exponencial-e-dlq.md)).
- **Segurança criptográfica:** Assinatura `HMAC-SHA256` por endpoint, rotação com *grace period* de **24 horas**, URLs estritamente `https://` e limite máximo de payload de **64KB** (`65536` bytes) ([ADR-004](adrs/ADR-004-autenticacao-hmac-sha256-e-rotacao-de-secret.md)).
- **Aderência total ao repositório:** Reuso integral de `AppError`, `errorMiddleware`, `validate` (Zod), `authenticate`, `requireRole`, Pino e Prisma sem adição de brokers externos ([ADR-006](adrs/ADR-006-reuso-dos-padroes-existentes-do-projeto.md)).

---

## 3. Escopo e exclusões

### Incluído
- CRUD autenticado de webhooks por `customerId`, com filtro por lista de `OrderStatus`.
- Geração de secret única por endpoint e endpoint de rotação com *grace period* de 24h.
- Consulta de histórico de entregas (`GET /api/v1/webhooks/:id/deliveries`, ex.: últimas 100 entregas paginadas).
- Função transacional `publishWebhookEvent(tx, order, fromStatus, toStatus)` integrada em `OrderService.changeStatus`.
- Processo worker separado (`src/worker.ts` + `src/modules/webhooks/webhook.worker.ts`) com polling de 2s.
- Política de retry com backoff exponencial, tabela `webhook_dead_letter` e replay manual via endpoint `ADMIN` auditado.

### Excluído
- Webhooks inbound (clientes enviando eventos para o OMS).
- Envio de e-mails de alerta em caso de falhas consecutivas (adiado para fase futura).
- Rate limiting de envio outbound por cliente (registrado em aberto no RFC para observação).
- Painel/dashboard visual de webhooks (projeto separado de frontend).
- Rotina automatizada de arquivamento/expurgo da `webhook_outbox` após 30 dias.
- Execução multi-worker com particionamento/lock pessimista e ordenação global.

---

## 4. Fluxos detalhados e diagramas

### 4.1 Modelagem de Dados (Prisma / MySQL)
> **Nota:** `webhook_outbox` e `webhook_dead_letter` foram nomeadas explicitamente na reunião; os nomes `webhooks` e `webhook_deliveries`, tipos de coluna e campos de suporte à rotação/auditoria abaixo são **proposta técnica** derivada dos requisitos levantados, seguindo o padrão UUID (`@db.Char(36)`) de `prisma/schema.prisma`.

- **`webhooks`** *(proposta técnica)*: `id`, `customerId` (FK `customers.id`), `url` (`VarChar(2048)`), `events` (`Json` — array de `OrderStatus`), `secret` (`VarChar(128)`), `previousSecret` (`VarChar(128)?`), `previousSecretExpiresAt` (`DateTime?`), `active` (`Boolean @default(true)`), `createdAt`, `updatedAt`. Índices: `[customerId, active]`.
- **`webhook_outbox`**: `id` (`event_id`, UUID), `webhookId` (FK `webhooks.id`), `orderId` (FK `orders.id`), `eventType` (`VarChar(64)` — `"order.status_changed"`), `payload` (`Json` — snapshot renderizado), `status` (enum `WebhookOutboxStatus`: `PENDING`, `PROCESSING`, `DELIVERED`, `FAILED`), `attempts` (`Int @default(0)`), `nextRetryAt` (`DateTime?`), `lastError` (`Text?`), `createdAt`, `updatedAt`. Índices: `[status, nextRetryAt, createdAt]`, `[webhookId]`, `[orderId]`.
- **`webhook_deliveries`** *(proposta técnica)*: `id`, `webhookId` (FK `webhooks.id`), `eventId` (`Char(36)`), `attempt` (`Int`), `requestPayload` (`Json`), `responseStatus` (`Int?`), `responseBody` (`Text?`), `durationMs` (`Int`), `success` (`Boolean`), `errorMessage` (`Text?`), `deliveredAt` (`DateTime @default(now())`). Índices: `[webhookId, deliveredAt]`, `[eventId]`.
- **`webhook_dead_letter`**: `id`, `webhookId` (FK `webhooks.id`), `eventId` (`Char(36)`), `orderId` (`Char(36)`), `eventType` (`VarChar(64)`), `payload` (`Json`), `failureReason` (`Text`), `attempts` (`Int`), `failedAt` (`DateTime @default(now())`), `replayedAt` (`DateTime?`), `replayedById` (`Char(36)?`). Índices: `[webhookId]`, `[failedAt]`.

### 4.2 Fluxo 1: Criação do evento na outbox (síncrono na transação de pedido)
1. `OrderService.changeStatus(id, input, userId)` valida a transição (`canTransition`), ajusta estoque, atualiza `tx.order` e grava `tx.orderStatusHistory`.
2. Ainda dentro do mesmo callback `this.prisma.$transaction(async (tx) => ...)`, chama `publishWebhookEvent(tx, refreshedOrder, from, to)`.
3. `publishWebhookEvent` busca webhooks com `customerId = order.customerId` e `active = true` cuja lista `events` contenha `toStatus`.
4. Se nenhum webhook corresponder ao filtro, retorna imediatamente sem inserir linhas na `webhook_outbox`.
5. Para cada webhook correspondente:
   - Gera `eventId = uuidv4()`;
   - Monta o snapshot JSON do payload (`event_id`, `event_type`, `timestamp`, `order_id`, `order_number`, `from_status`, `to_status`, `customer_id`, `order: { subtotal_cents, discount_cents, total_cents }` — sem `items`);
   - Valida `Buffer.byteLength(JSON.stringify(payload), 'utf8') <= 65536` (64KB). Caso exceda, lança `WebhookPayloadTooLargeError` (`WEBHOOK_PAYLOAD_TOO_LARGE`), causando rollback da transação;
   - Insere registro na `webhook_outbox` com `status = 'PENDING'`, `attempts = 0`, `nextRetryAt = null`.
6. Se qualquer operação na outbox falhar, a transação sofre rollback integral.

### 4.3 Fluxo 2: Processamento pelo worker (assíncrono)
1. O processo `src/worker.ts` inicializa sua própria instância de `PrismaClient` (`createPrismaClient()`) e entra em loop de polling a cada **2 segundos**.
2. A cada ciclo, busca um **lote pequeno configurável** na `webhook_outbox` onde `status = 'PENDING'` e (`nextRetryAt IS NULL` ou `nextRetryAt <= now()`), ordenado por `createdAt ASC`.
3. Para cada evento do lote:
   - Atualiza `status = 'PROCESSING'` na `webhook_outbox`;
   - Carrega o registro do webhook associado;
   - Serializa o snapshot `payload` para string JSON (`rawBody`) e gera `timestamp = new Date().toISOString()`;
   - Calcula `HMAC-SHA256(rawBody, webhook.secret)` em hexadecimal (`sha256=<hex>` — *formato proposto, sujeito à revisão de segurança*). Durante o *grace period* de 24h após rotação (`previousSecretExpiresAt > now()`), inclui a assinatura da secret anterior em paralelo (`sha256=<current>,sha256=<previous>`);
   - Executa `POST` HTTPS com timeout de **10 segundos** (`fetch` nativo do Node.js >=20 com `AbortSignal.timeout(10_000)` — *proposta técnica*);
   - Mede `durationMs` e persiste o resultado em `webhook_deliveries`;
   - Se a resposta HTTP for `2xx`: atualiza `webhook_outbox.status = 'DELIVERED'` e registra log estruturado de sucesso.

### 4.4 Fluxo 3: Retry com backoff exponencial
1. Dispara quando a chamada HTTP retorna status não-`2xx` (ex.: `4xx`/`5xx`), erro de rede/DNS/TLS ou `TimeoutError` após 10 segundos.
2. Incrementa `attempts` (`nextAttempt = event.attempts + 1`).
3. Se `nextAttempt <= 5`:
   - Calcula `nextRetryAt = now() + BACKOFF_SCHEDULE[nextAttempt - 1]`, onde `BACKOFF_SCHEDULE = [60s, 300s, 1800s, 7200s, 43200s]` (`1m`, `5m`, `30m`, `2h`, `12h`);
   - Atualiza `webhook_outbox` com `status = 'PENDING'`, `attempts = nextAttempt`, `nextRetryAt`, `lastError`;
   - Registra log estruturado `webhook_delivery_retry_scheduled`.

### 4.5 Fluxo 4: Encaminhamento para DLQ e Replay Manual
1. Quando `nextAttempt > 5` (esgotadas todas as 5 retentativas):
   - Em uma transação Prisma no worker, cria registro em `webhook_dead_letter` com `webhookId`, `eventId`, `orderId`, `eventType`, `payload`, `failureReason`, `attempts`, `failedAt`;
   - Atualiza `webhook_outbox.status = 'FAILED'` (ou remove da fila ativa após gravar na DLQ, mantendo histórico em `webhook_deliveries`);
   - Registra log de erro `webhook_moved_to_dlq`.
2. **Replay manual (`POST /api/v1/admin/webhooks/dead-letter/:id/replay`):**
   - Valida JWT (`authenticate`) e papel `ADMIN` (`requireRole('ADMIN')`);
   - Busca o registro em `webhook_dead_letter` (retorna `WEBHOOK_DLQ_NOT_FOUND` se inexistente);
   - Em transação: reinsere/reabre o evento na `webhook_outbox` como `status = 'PENDING'`, `attempts = 0`, `nextRetryAt = null` (preservando o mesmo `eventId` para idempotência), e atualiza `replayedAt` e `replayedById = req.user.id` na DLQ;
   - Registra log de auditoria `webhook_dlq_replayed` contendo `adminUserId`, `dlqId`, `eventId`, `webhookId`.

### 4.6 Diagrama de Sequência
```mermaid
sequenceDiagram
    participant API as OrderService.changeStatus
    participant DB as MySQL (Prisma)
    participant Worker as Worker (src/worker.ts)
    participant Client as Endpoint Cliente (HTTPS)

    API->>DB: BEGIN TRANSACTION
    API->>DB: UPDATE orders + INSERT order_status_history + stock
    API->>DB: publishWebhookEvent -> INSERT webhook_outbox (PENDING, snapshot)
    API->>DB: COMMIT

    loop Polling a cada 2s
        Worker->>DB: SELECT PENDING FROM webhook_outbox ORDER BY created_at
        Worker->>DB: UPDATE status = PROCESSING
        Worker->>Client: POST /webhook (X-Event-Id, X-Signature, X-Timestamp, X-Webhook-Id) [timeout 10s]
        alt HTTP 2xx
            Worker->>DB: INSERT webhook_deliveries (success=true) + UPDATE outbox DELIVERED
        else Erro / Timeout / Non-2xx (tentativa <= 5)
            Worker->>DB: INSERT webhook_deliveries (success=false) + UPDATE outbox PENDING (next_retry_at)
        else Falha após 5 tentativas
            Worker->>DB: INSERT webhook_dead_letter + UPDATE outbox FAILED
        end
    end
```

---

## 5. Contratos públicos

Todas as rotas da API são montadas sob o prefixo `/api/v1` (`src/app.ts`) e exigem header `Authorization: Bearer <jwt>`. Envelopes de erro seguem o padrão de `src/middlewares/error.middleware.ts`: `{ "error": { "code", "message", "details?" } }`.

### 5.1 [FDD-CONTRATO-01] Cadastrar webhook
- **Método e Rota:** `POST /api/v1/webhooks`
- **Autenticação / Permissão:** `authenticate` (`OPERATOR` ou `ADMIN`)
- **Headers:** `Authorization: Bearer <token>`, `Content-Type: application/json`
- **Status codes:** `201 Created`, `400 Bad Request` (`VALIDATION_ERROR` / `WEBHOOK_INVALID_URL`), `401 Unauthorized`, `404 Not Found` (`CUSTOMER_NOT_FOUND` / `NOT_FOUND`)

**Exemplo de requisição**
```json
{
  "customerId": "550e8400-e29b-41d4-a716-446655440000",
  "url": "https://erp.atlascomercial.com.br/hooks/oms",
  "events": ["PAID", "SHIPPED", "DELIVERED"]
}
```

**Exemplo de resposta (`201 Created`)**
> A `secret` é gerada pelo servidor e exibida **apenas** nesta resposta (e na rotação).
```json
{
  "id": "a1b2c3d4-1111-4222-8333-444455556666",
  "customerId": "550e8400-e29b-41d4-a716-446655440000",
  "url": "https://erp.atlascomercial.com.br/hooks/oms",
  "events": ["PAID", "SHIPPED", "DELIVERED"],
  "secret": "whsec_9f86d081884c7d659a2feaa0c55ad015a3bf4f1b2b0b822cd15d6c15b0f00a08",
  "active": true,
  "createdAt": "2026-12-01T12:00:00.000Z",
  "updatedAt": "2026-12-01T12:00:00.000Z"
}
```

---

### 5.2 [FDD-CONTRATO-02] Listar webhooks de um cliente
- **Método e Rota:** `GET /api/v1/webhooks?customerId=<uuid>&page=1&pageSize=20`
- **Autenticação / Permissão:** `authenticate` (`OPERATOR` ou `ADMIN`)
- **Status codes:** `200 OK`, `400 Bad Request`, `401 Unauthorized`

**Exemplo de resposta (`200 OK`)**
> A `secret` nunca é retornada na listagem. Usa `paginated()` de `src/shared/http/response.ts`.
```json
{
  "data": [
    {
      "id": "a1b2c3d4-1111-4222-8333-444455556666",
      "customerId": "550e8400-e29b-41d4-a716-446655440000",
      "url": "https://erp.atlascomercial.com.br/hooks/oms",
      "events": ["PAID", "SHIPPED", "DELIVERED"],
      "active": true,
      "createdAt": "2026-12-01T12:00:00.000Z",
      "updatedAt": "2026-12-01T12:00:00.000Z"
    }
  ],
  "pagination": {
    "page": 1,
    "pageSize": 20,
    "total": 1,
    "totalPages": 1
  }
}
```

---

### 5.3 [FDD-CONTRATO-03] Atualizar webhook
- **Método e Rota:** `PATCH /api/v1/webhooks/:id`
- **Autenticação / Permissão:** `authenticate` (`OPERATOR` ou `ADMIN`)
- **Status codes:** `200 OK`, `400 Bad Request` (`WEBHOOK_INVALID_URL`), `401 Unauthorized`, `404 Not Found` (`WEBHOOK_NOT_FOUND`)

**Exemplo de requisição**
```json
{
  "url": "https://erp.atlascomercial.com.br/v2/hooks/oms",
  "events": ["SHIPPED", "DELIVERED", "CANCELLED"],
  "active": true
}
```

**Exemplo de resposta (`200 OK`)**
```json
{
  "id": "a1b2c3d4-1111-4222-8333-444455556666",
  "customerId": "550e8400-e29b-41d4-a716-446655440000",
  "url": "https://erp.atlascomercial.com.br/v2/hooks/oms",
  "events": ["SHIPPED", "DELIVERED", "CANCELLED"],
  "active": true,
  "createdAt": "2026-12-01T12:00:00.000Z",
  "updatedAt": "2026-12-01T12:15:00.000Z"
}
```

---

### 5.4 [FDD-CONTRATO-04] Remover webhook
- **Método e Rota:** `DELETE /api/v1/webhooks/:id`
- **Autenticação / Permissão:** `authenticate` (`OPERATOR` ou `ADMIN`)
- **Status codes:** `204 No Content`, `401 Unauthorized`, `404 Not Found` (`WEBHOOK_NOT_FOUND`)

**Exemplo de resposta (`204 No Content`)**
*(Corpo vazio)*

---

### 5.5 [FDD-CONTRATO-05] Rotacionar secret do webhook
> **Proposta técnica:** path `/rotate-secret` definido como convenção REST para o endpoint de rotação de secret solicitado na reunião.
- **Método e Rota:** `POST /api/v1/webhooks/:id/rotate-secret`
- **Autenticação / Permissão:** `authenticate` (`OPERATOR` ou `ADMIN`)
- **Status codes:** `200 OK`, `401 Unauthorized`, `404 Not Found` (`WEBHOOK_NOT_FOUND`)

**Exemplo de requisição**
```json
{}
```

**Exemplo de resposta (`200 OK`)**
```json
{
  "id": "a1b2c3d4-1111-4222-8333-444455556666",
  "secret": "whsec_3c9909afec25354d551dae21590bb26e38d53f2173b8d3dc3eee4c047e7ab1c1",
  "previousSecretExpiresAt": "2026-12-02T12:20:00.000Z"
}
```

---

### 5.6 [FDD-CONTRATO-06] Consultar histórico de entregas do webhook
- **Método e Rota:** `GET /api/v1/webhooks/:id/deliveries?page=1&pageSize=100`
- **Autenticação / Permissão:** `authenticate` (`OPERATOR` ou `ADMIN`)
- **Status codes:** `200 OK`, `401 Unauthorized`, `404 Not Found` (`WEBHOOK_NOT_FOUND`)

**Exemplo de resposta (`200 OK`)**
```json
{
  "data": [
    {
      "id": "d1e2f3a4-2222-4333-8444-555566667777",
      "webhookId": "a1b2c3d4-1111-4222-8333-444455556666",
      "eventId": "f9e8d7c6-3333-4444-8555-666677778888",
      "attempt": 1,
      "success": true,
      "responseStatus": 200,
      "responseBody": "{\"received\":true}",
      "durationMs": 142,
      "requestPayload": {
        "event_id": "f9e8d7c6-3333-4444-8555-666677778888",
        "event_type": "order.status_changed",
        "timestamp": "2026-12-01T12:05:00.120Z",
        "order_id": "770e8400-e29b-41d4-a716-446655440099",
        "order_number": "ORD-000042",
        "from_status": "PAID",
        "to_status": "SHIPPED",
        "customer_id": "550e8400-e29b-41d4-a716-446655440000",
        "order": {
          "subtotal_cents": 25000,
          "discount_cents": 0,
          "total_cents": 25000
        }
      },
      "deliveredAt": "2026-12-01T12:05:01.850Z"
    }
  ],
  "pagination": {
    "page": 1,
    "pageSize": 100,
    "total": 1,
    "totalPages": 1
  }
}
```

---

### 5.7 [FDD-CONTRATO-07] Replay manual de evento em DLQ (Admin)
- **Método e Rota:** `POST /api/v1/admin/webhooks/dead-letter/:id/replay`
- **Autenticação / Permissão:** `authenticate` + `requireRole('ADMIN')`
- **Status codes:** `202 Accepted` *(proposta técnica para reenfileiramento assíncrono)*, `401 Unauthorized`, `403 Forbidden` (`FORBIDDEN`), `404 Not Found` (`WEBHOOK_DLQ_NOT_FOUND`)

**Exemplo de requisição**
```json
{}
```

**Exemplo de resposta (`202 Accepted`)**
```json
{
  "deadLetterId": "e1f2a3b4-4444-4555-8666-777788889999",
  "eventId": "f9e8d7c6-3333-4444-8555-666677778888",
  "status": "PENDING",
  "replayedBy": "111e8400-e29b-41d4-a716-446655440001",
  "replayedAt": "2026-12-01T14:00:00.000Z"
}
```

---

### 5.8 [FDD-CONTRATO-08] Disparo Outbound HTTP (Worker -> Endpoint do Cliente)
- **Método e Rota:** `POST <webhook.url>` (estritamente `https://`)
- **Headers enviados:**
  - `Content-Type: application/json`
  - `X-Event-Id: <uuid>` (chave de idempotência)
  - `X-Signature: sha256=<hmac_hex>` *(formato proposto a validar na revisão de segurança; durante o grace period de 24h: `sha256=<hmac_current>,sha256=<hmac_previous>`)*
  - `X-Timestamp: <ISO-8601 UTC>` (proteção contra replay attack)
  - `X-Webhook-Id: <webhook.id>` (identifica qual cadastro disparou o evento)

**Exemplo de payload enviado**
> `total_cents` foi citado explicitamente na reunião; `subtotal_cents` e `discount_cents` são campos básicos adicionais do modelo `Order` (`prisma/schema.prisma`) incluídos como proposta técnica sem `items`.
```json
{
  "event_id": "f9e8d7c6-3333-4444-8555-666677778888",
  "event_type": "order.status_changed",
  "timestamp": "2026-12-01T12:05:00.120Z",
  "order_id": "770e8400-e29b-41d4-a716-446655440099",
  "order_number": "ORD-000042",
  "from_status": "PAID",
  "to_status": "SHIPPED",
  "customer_id": "550e8400-e29b-41d4-a716-446655440000",
  "order": {
    "subtotal_cents": 25000,
    "discount_cents": 0,
    "total_cents": 25000
  }
}
```

---

## 6. Matriz de erros previstos

Todos os erros de domínio estendem `AppError` (`src/shared/errors/app-error.ts`) e utilizam o prefixo obrigatório `WEBHOOK_`, sendo serializados automaticamente pelo `src/middlewares/error.middleware.ts`. (`WEBHOOK_NOT_FOUND`, `WEBHOOK_INVALID_URL` e `WEBHOOK_SECRET_REQUIRED` foram citados na reunião; os demais códigos são **proposta técnica** derivada dos requisitos sob o mesmo prefixo.)

| Código | HTTP Status | Cenário / Causa | Comportamento / Mensagem |
| --- | --- | --- | --- |
| `WEBHOOK_NOT_FOUND` | `404` | `id` de webhook não encontrado em `PATCH`, `DELETE`, `rotate-secret` ou `deliveries`. | Retorna `Webhook not found`. |
| `WEBHOOK_INVALID_URL` | `400` | URL informada não usa protocolo `https://` ou possui formato inválido. | Rejeita cadastro/atualização na validação Zod/serviço. |
| `WEBHOOK_INVALID_EVENTS` | `400` | Lista `events` vazia ou contém status fora do enum `OrderStatus`. | Rejeita com detalhes dos valores inválidos. |
| `WEBHOOK_SECRET_REQUIRED` | `400` | Tentativa interna/contratual de assinar ou operar webhook sem secret ativa válida. | Bloqueia operação e registra erro. |
| `WEBHOOK_PAYLOAD_TOO_LARGE` | `422` | Snapshot do payload serializado excede o limite de **64KB** (`65536` bytes). | Lança erro sem truncar payload; interrompe publicação e faz rollback. |
| `WEBHOOK_DLQ_NOT_FOUND` | `404` | `id` informado no endpoint de replay não existe em `webhook_dead_letter`. | Retorna `Webhook dead letter entry not found`. |
| `WEBHOOK_DELIVERY_TIMEOUT` | *(interno worker)* | Endpoint externo não responde dentro do timeout de **10 segundos**. | Registra tentativa em `webhook_deliveries` e agenda retry (ou DLQ após 5 tentativas). |
| `WEBHOOK_DELIVERY_FAILED` | *(interno worker)* | Endpoint externo retorna status não-`2xx` ou falha de rede/TLS. | Registra tentativa em `webhook_deliveries` e agenda retry (ou DLQ após 5 tentativas). |

---

## 7. Estratégias de resiliência

- **Timeouts:** Cada requisição HTTP do worker usa `AbortSignal.timeout(10_000)` (10 segundos). Estouro de timeout gera `WEBHOOK_DELIVERY_TIMEOUT` e entra na política de retry.
- **Retries e Backoff Exponencial:** Até **5 retentativas** após a tentativa inicial falha, com intervalos fixos progressivos:
  - Tentativa 1: `+1 minuto`
  - Tentativa 2: `+5 minutos`
  - Tentativa 3: `+30 minutos`
  - Tentativa 4: `+2 horas`
  - Tentativa 5: `+12 horas`
  - Janela total aproximada: **14h36m (~15 horas)**.
- **Fallback / DLQ:** Esgotadas as 5 retentativas, o evento é movido para `webhook_dead_letter` com `failureReason` e `payload` preservados para investigação e replay manual via `POST /api/v1/admin/webhooks/dead-letter/:id/replay`.
- **Idempotência (*at-least-once*):** O mesmo `event_id` (UUID) é mantido em `X-Event-Id` em todas as tentativas e replays para permitir deduplicação determinística no cliente.
- **Graceful shutdown do worker:** `src/worker.ts` trata `SIGINT` e `SIGTERM` (análogo a `src/server.ts`), encerrando o loop de polling após finalizar o item atual e executando `prisma.$disconnect()`.

---

## 8. Observabilidade

> **Proposta técnica de instrumentação:** construída sobre o logger Pino (`src/shared/logger/index.ts`) e o `X-Request-Id` (`src/middlewares/request-logger.middleware.ts`) já existentes no projeto.

### Métricas
Como o projeto base ainda não possui cliente Prometheus/OpenTelemetry, propõe-se emitir métricas inicialmente via eventos estruturados de log (prontos para agregação/extração) e preparadas para futura instrumentação:
- `webhook_outbox_enqueued_total` (counter, labels: `to_status`)
- `webhook_delivery_attempts_total` (counter, labels: `status_class` [`2xx`/`4xx`/`5xx`/`timeout`/`network`], `attempt`)
- `webhook_delivery_duration_ms` (histogram, latência da chamada HTTP externa)
- `webhook_dlq_entries_total` (counter/gauge, eventos movidos para `webhook_dead_letter`)
- `webhook_dlq_replays_total` (counter, replays executados por `ADMIN`)

### Logs
Reutiliza `logger` (Pino) de `src/shared/logger/index.ts` com `redactPaths` estendido para ocultar `*.secret`, `*.previousSecret` e `req.headers['x-signature']`:
- **API:** `webhook_created`, `webhook_updated`, `webhook_deleted`, `webhook_secret_rotated`, `webhook_dlq_replayed` (incluindo `adminUserId`, `dlqId`, `eventId` para auditoria).
- **Worker:** `worker_started`, `webhook_delivery_succeeded`, `webhook_delivery_retry_scheduled`, `webhook_moved_to_dlq`, `worker_shutdown_initiated` — sempre contendo `eventId`, `webhookId`, `orderId`, `attempt`, `statusCode`, `durationMs`.

### Tracing
- Propagação de correlação a partir do `X-Request-Id` já gerado em `src/middlewares/request-logger.middleware.ts` (armazenável como metadado/log na publicação do evento) combinada ao `X-Event-Id` (UUID único do evento) presente nos logs da transação de `changeStatus`, na `webhook_outbox`, no worker, em `webhook_deliveries`, na `webhook_dead_letter` e no header enviado ao cliente externo.

---

## 9. Dependências e compatibilidade

- **Dependências de runtime:** Nenhuma dependência externa nova é obrigatória. O projeto exige `node >= 20` (`package.json`), que já fornece `fetch`, `AbortSignal.timeout` e `node:crypto` (`createHmac`, `randomBytes`) nativamente, além de `uuid`, `zod`, `pino` e `@prisma/client` já instalados.
- **Banco de dados e migrações:** Migração Prisma estritamente aditiva (novas tabelas e relação opcional em `Customer`), sem alterar colunas existentes de `orders`, `order_status_history` ou `products`.
- **Compatibilidade retroativa:** Todos os endpoints existentes (`/api/v1/orders`, `/api/v1/customers`, etc.) mantêm exatamente seus contratos atuais. Clientes sem webhooks cadastrados não sofrem impacto funcional.

---

## 10. Integração com o sistema existente

| Arquivo existente no código base | Papel atual | Como o módulo de webhooks se integra |
| --- | --- | --- |
| `src/modules/orders/order.service.ts` | Executa `changeStatus()` dentro de `this.prisma.$transaction(async (tx) => ...)`, validando transição, ajustando estoque e gravando `orderStatusHistory`. | Invocar `await publishWebhookEvent(tx, refreshed, from, to)` dentro da mesma transação após criar o histórico de status e antes de retornar `refreshed`. Falha na outbox provoca rollback integral. |
| `prisma/schema.prisma` | Define os modelos `User`, `Customer`, `Product`, `Order`, `OrderItem`, `OrderStatusHistory` e enums `UserRole` e `OrderStatus` em MySQL. | Adicionar relação `webhooks Webhook[]` em `Customer` e os novos modelos `Webhook`, `WebhookOutbox`, `WebhookDelivery`, `WebhookDeadLetter` e enum `WebhookOutboxStatus` com IDs `@db.Char(36)`. |
| `src/routes/index.ts` e `src/app.ts` | Centraliza a instanciação de repositórios/serviços/controllers (`buildControllers`) e registra rotas sob `/api/v1` (`buildApiRouter`). | Instanciar `WebhookRepository`, `WebhookService` e `WebhookController` em `src/app.ts` e registrar `/webhooks` e `/admin/webhooks` em `src/routes/index.ts`. |
| `src/shared/errors/app-error.ts` e `src/middlewares/error.middleware.ts` | Define a classe base `AppError` e converte instâncias de `AppError`, `ZodError` e erros Prisma em respostas HTTP padronizadas. | Criar classes de erro do domínio de webhooks estendendo `AppError` com códigos `WEBHOOK_*`, aproveitando o tratamento automático já existente no `errorMiddleware`. |
| `src/middlewares/auth.middleware.ts` | Fornece `authenticate` (validação JWT Bearer em `req.user`) e `requireRole(...roles)`. | Aplicar `authenticate` em todas as rotas de `/api/v1/webhooks` e `authenticate` + `requireRole('ADMIN')` em `POST /api/v1/admin/webhooks/dead-letter/:id/replay`. |
| `src/middlewares/validate.middleware.ts` | Middleware `validate({ body, query, params })` baseado em Zod que converte falhas em `ValidationError`. | Validar payloads de criação/edição (incluindo exigência de URL `https://` e `OrderStatus` válidos) e parâmetros UUID de todas as rotas de webhooks. |
| `src/shared/logger/index.ts` | Configura o logger estruturado Pino com `redactPaths` para dados sensíveis. | Reutilizar `logger` na API e no worker (`src/worker.ts`), estendendo `redactPaths` para incluir `*.secret`, `*.previousSecret` e `req.headers['x-signature']`. |
| `src/config/database.ts`, `src/config/env.ts` e `package.json` | Exporta `createPrismaClient()`, valida variáveis de ambiente via Zod e define scripts npm (`dev`, `start`, `build`). | Reutilizar `createPrismaClient()` no novo entrypoint `src/worker.ts`, adicionar variáveis opcionais de configuração do worker em `envSchema` e o script `"worker"` no `package.json`. |

---

## 11. Critérios de aceite técnicos

- [ ] Mudança de status em `OrderService.changeStatus` grava o evento na `webhook_outbox` na mesma transação SQL; rollback da outbox desfaz a mudança de status.
- [ ] Eventos são filtrados por `events` no momento da inserção na outbox e armazenam snapshot JSON <= 64KB (erro `WEBHOOK_PAYLOAD_TOO_LARGE` se exceder).
- [ ] Worker roda em processo separado (`src/worker.ts` / `npm run worker`) com polling de 2s e instância própria de `PrismaClient`.
- [ ] Entregas enviam headers `X-Event-Id`, `X-Signature` (HMAC-SHA256), `X-Timestamp`, `X-Webhook-Id` e `Content-Type: application/json` exclusivamente para URLs `https://`.
- [ ] Rotação de secret mantém a secret anterior válida em paralelo por 24 horas.
- [ ] Falhas/timeouts (>10s) seguem backoff `1m / 5m / 30m / 2h / 12h` (5 tentativas) e movem o evento para `webhook_dead_letter` ao esgotar.
- [ ] Endpoint `POST /api/v1/admin/webhooks/dead-letter/:id/replay` exige role `ADMIN` e registra log de auditoria com o ID do administrador.
- [ ] Todos os erros de domínio usam prefixo `WEBHOOK_` e passam pelo `errorMiddleware` existente.
- [ ] Testes unitários e de integração (Vitest + Supertest) cobrem CRUD, assinatura HMAC, rotação, transação outbox, retries, DLQ e replay.

---

## 12. Riscos e mitigação

| Risco técnico | Probabilidade | Impacto | Mitigação |
| --- | --- | --- | --- |
| Degradação de performance no MySQL por crescimento de `webhook_outbox` e `webhook_deliveries` | Média | Médio | Índices compostos em `(status, nextRetryAt, createdAt)` e `(webhookId, deliveredAt)`, leitura em lotes pequenos e filtro de eventos antes da inserção. |
| Exposição acidental de `secret` em logs ou respostas de listagem | Baixa | Alto | `redactPaths` no Pino, projeção explícita de campos sem `secret` em `GET /webhooks` e revisão de segurança dedicada (2 dias úteis) antes do deploy. |
| Reenvio duplicado em queda do worker entre resposta `2xx` do cliente e commit no banco | Baixa | Médio | Contrato *at-least-once* com `X-Event-Id` imutável documentado para deduplicação no consumidor. |
| Quebra de transação em `OrderService.changeStatus` por payload inválido ou erro inesperado na outbox | Baixa | Alto | Payload enxuto sem `items` (muito abaixo de 64KB) e testes de integração garantindo atomicidade e rollback determinístico. |
