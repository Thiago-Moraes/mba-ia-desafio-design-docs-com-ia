# Tracker de Rastreabilidade

Este documento mapeia os requisitos, decisões, contratos, alternativas descartadas, questões em aberto e integrações registrados no pacote de Design Docs (`PRD.md`, `RFC.md`, `FDD.md` e `ADRs`) para sua origem verificável em `TRANSCRICAO.md` ou no código fonte do repositório.

| ID | Documento | Tipo | Conteúdo (resumo) | Fonte | Localização |
| --- | --- | --- | --- | --- | --- |
| PRD-CTX-01 | docs/PRD.md | Problema / Motivação | Demanda formal de 3 clientes B2B (Atlas Comercial, MaxDistribuição, Nova Cargo), polling em GET /orders e risco de churn da Atlas | TRANSCRICAO | [09:00] Marcos |
| PRD-OBJ-01 | docs/PRD.md | Métrica / SLA | Latência percebida de entrega abaixo de 10 segundos considerada "tempo real" pelos clientes | TRANSCRICAO | [09:02] Marcos |
| PRD-OBJ-02 | docs/PRD.md | Restrição / Prazo | Estimativa de entrega completa em 3 sprints (fim de novembro) com revisão de segurança incluída | TRANSCRICAO | [09:46] Larissa |
| PRD-ESC-01 | docs/PRD.md | Fora de Escopo | Webhooks inbound descartados; escopo estritamente outbound (OMS -> clientes) | TRANSCRICAO | [09:02] Marcos |
| PRD-ESC-02 | docs/PRD.md | Fora de Escopo | Envio de alerta por e-mail em falhas consecutivas adiado para próxima fase | TRANSCRICAO | [09:37] Larissa |
| PRD-ESC-03 | docs/PRD.md | Fora de Escopo | Painel / dashboard visual fora de escopo (projeto separado de frontend) | TRANSCRICAO | [09:40] Larissa |
| PRD-ESC-04 | docs/PRD.md | Fora de Escopo | Arquivamento automático de registros entregues na outbox após 30 dias fora de escopo | TRANSCRICAO | [09:08] Diego |
| PRD-FR-01 | docs/PRD.md | Requisito Funcional | Cadastro de webhook (POST) com url, lista de status e secret gerada pelo servidor e devolvida na criação | TRANSCRICAO | [09:31] Marcos |
| PRD-FR-01B | docs/PRD.md | Requisito Funcional | Endpoint autenticado com customer_id passado no body/path (não extraído do JWT de operador) | TRANSCRICAO | [09:32] Larissa |
| PRD-FR-02 | docs/PRD.md | Requisito Funcional | Listagem de webhooks de um customer (GET) | TRANSCRICAO | [09:33] Bruno |
| PRD-FR-03 | docs/PRD.md | Requisito Funcional | Edição de configuração de webhook (PATCH: url, eventos, estado ativo) | TRANSCRICAO | [09:33] Bruno |
| PRD-FR-04 | docs/PRD.md | Requisito Funcional | Remoção de webhook cadastrado (DELETE) | TRANSCRICAO | [09:33] Bruno |
| PRD-FR-05 | docs/PRD.md | Requisito Funcional | Rotação de secret por endpoint mantendo a secret anterior válida por 24 horas (grace period) | TRANSCRICAO | [09:21] Sofia |
| PRD-FR-06 | docs/PRD.md | Requisito Funcional | Filtrar eventos na inserção da outbox conforme status assinados pelo webhook do cliente | TRANSCRICAO | [09:34] Bruno |
| PRD-FR-07 | docs/PRD.md | Requisito Funcional | Entrega assíncrona outbound assinada com HMAC-SHA256 e headers padronizados | TRANSCRICAO | [09:20] Sofia |
| PRD-FR-08 | docs/PRD.md | Requisito Funcional | Retry com backoff exponencial (5 tentativas: 1m/5m/30m/2h/12h) e encaminhamento para DLQ | TRANSCRICAO | [09:17] Diego |
| PRD-FR-09 | docs/PRD.md | Requisito Funcional | Consulta de histórico de entregas do webhook (GET /webhooks/:id/deliveries, últimas 100 entregas) | TRANSCRICAO | [09:34] Marcos |
| PRD-FR-10 | docs/PRD.md | Requisito Funcional | Replay manual de evento em DLQ restrito à role ADMIN com log de auditoria do executor | TRANSCRICAO | [09:36] Sofia |
| PRD-NFR-01 | docs/PRD.md | Requisito Não Funcional | Timeout HTTP de 10 segundos por tentativa de disparo no worker | TRANSCRICAO | [09:42] Diego |
| PRD-NFR-02 | docs/PRD.md | Requisito Não Funcional | URL do webhook obrigatoriamente HTTPS (TLS obrigatório validado em schema Zod) | TRANSCRICAO | [09:23] Sofia |
| PRD-NFR-03 | docs/PRD.md | Requisito Não Funcional | Limite máximo de payload de 64KB, retornando erro caso ultrapasse (sem truncar) | TRANSCRICAO | [09:24] Diego |
| PRD-DEP-01 | docs/PRD.md | Dependência | Reserva de pelo menos 2 dias úteis para revisão de código de segurança (HMAC e secrets) antes do deploy | TRANSCRICAO | [09:46] Sofia |
| PRD-DEP-02 | docs/PRD.md | Dependência | Documentação no portal de desenvolvedor destacando idempotência via X-Event-Id e integração via API | TRANSCRICAO | [09:26] Marcos |
| RFC-ALT-01 | docs/RFC.md | Alternativa Descartada | Disparo HTTP síncrono em changeStatus descartado por risco de bloqueio e dilema de rollback | TRANSCRICAO | [09:04] Bruno |
| RFC-ALT-02 | docs/RFC.md | Alternativa Descartada | Redis Streams descartado por exigir nova infra (overengineering para time pequeno) | TRANSCRICAO | [09:07] Diego |
| RFC-ALT-03 | docs/RFC.md | Alternativa Descartada | Triggers do MySQL descartadas por não notificarem processos externos nativamente | TRANSCRICAO | [09:09] Diego |
| RFC-ALT-04 | docs/RFC.md | Alternativa Descartada | Retry indefinido (eventos eternos) e limite de 3 tentativas (insuficiente para manutenção de 2h) descartados | TRANSCRICAO | [09:16] Diego |
| RFC-ALT-05 | docs/RFC.md | Alternativa Descartada | Secret HMAC global única descartada por raio de impacto em caso de vazamento | TRANSCRICAO | [09:21] Sofia |
| RFC-OQ-01 | docs/RFC.md | Questão em Aberto | Rate limiting de envio outbound por cliente deixado em aberto para observação em produção | TRANSCRICAO | [09:39] Diego |
| RFC-OQ-02 | docs/RFC.md | Questão em Aberto | Escala multi-worker e ordenação global (particionamento por order_id ou lock pessimista) adiados | TRANSCRICAO | [09:13] Diego |
| RFC-OQ-03 | docs/RFC.md | Questão em Aberto | Política de arquivamento/expurgo da outbox (>30 dias) adiada | TRANSCRICAO | [09:08] Diego |
| RFC-OQ-04 | docs/RFC.md | Questão em Aberto | Endurecimento futuro de permissões (roles) no CRUD de configuração de webhooks | TRANSCRICAO | [09:37] Sofia |
| RFC-OQ-05 | docs/RFC.md | Questão em Aberto | Notificação proativa por e-mail em falhas consecutivas adiada para avaliação futura | TRANSCRICAO | [09:37] Larissa |
| FDD-FLUXO-01 | docs/FDD.md | Fluxo / Design | Função publishWebhookEvent(tx, order, fromStatus, toStatus) recebendo o tx client dentro de changeStatus | TRANSCRICAO | [09:41] Bruno |
| FDD-FLUXO-02 | docs/FDD.md | Fluxo / Design | Snapshot do payload JSON renderizado no momento da inserção na outbox | TRANSCRICAO | [09:52] Larissa |
| FDD-FLUXO-03 | docs/FDD.md | Fluxo / Design | Tabela webhook_dead_letter separada armazenando payload, motivo da falha e timestamp | TRANSCRICAO | [09:18] Diego |
| FDD-CONTRATO-01 | docs/FDD.md | Contrato Público | Formato do payload JSON (event_id, event_type, timestamp, order_id, order_number, from_status, to_status, customer_id, total_cents; sem items) | TRANSCRICAO | [09:43] Diego |
| FDD-CONTRATO-02 | docs/FDD.md | Contrato Público | Headers outbound X-Event-Id, X-Signature, X-Timestamp e Content-Type: application/json | TRANSCRICAO | [09:44] Diego |
| FDD-CONTRATO-03 | docs/FDD.md | Contrato Público | Header outbound X-Webhook-Id identificando o cadastro de webhook disparado | TRANSCRICAO | [09:44] Sofia |
| FDD-CONTRATO-04 | docs/FDD.md | Contrato Público | Endpoint administrativo POST /api/v1/admin/webhooks/dead-letter/:id/replay | TRANSCRICAO | [09:18] Diego |
| FDD-ERR-01 | docs/FDD.md | Matriz de Erros | Códigos de erro de domínio do módulo padronizados com prefixo WEBHOOK_ (ex: WEBHOOK_NOT_FOUND, WEBHOOK_INVALID_URL) | TRANSCRICAO | [09:28] Bruno |
| FDD-INT-01 | docs/FDD.md | Integração Código | Extensão de OrderService.changeStatus dentro de prisma.$transaction após update e orderStatusHistory | CODIGO | src/modules/orders/order.service.ts |
| FDD-INT-02 | docs/FDD.md | Integração Código | Máquina de estados de pedidos (PENDING, PAID, PROCESSING, SHIPPED, DELIVERED, CANCELLED) e canTransition | CODIGO | src/modules/orders/order.status.ts |
| FDD-INT-03 | docs/FDD.md | Integração Código | Schema Prisma MySQL com IDs UUID (@db.Char(36)), enum OrderStatus e modelo Customer para relação de webhooks | CODIGO | prisma/schema.prisma |
| FDD-INT-04 | docs/FDD.md | Integração Código | Montagem de controllers e prefixo /api/v1 no Express | CODIGO | src/app.ts |
| FDD-INT-05 | docs/FDD.md | Integração Código | Registro centralizado de rotas dos módulos em buildApiRouter | CODIGO | src/routes/index.ts |
| FDD-INT-06 | docs/FDD.md | Integração Código | Hierarquia de erros AppError reutilizada pelos erros WEBHOOK_* | CODIGO | src/shared/errors/app-error.ts |
| FDD-INT-07 | docs/FDD.md | Integração Código | Middleware centralizado tratando AppError, ZodError e erros Prisma no envelope { error: { code, message } } | CODIGO | src/middlewares/error.middleware.ts |
| FDD-INT-08 | docs/FDD.md | Integração Código | Middlewares authenticate (JWT) e requireRole('ADMIN') reutilizados nas rotas de webhook e replay | CODIGO | src/middlewares/auth.middleware.ts |
| FDD-INT-09 | docs/FDD.md | Integração Código | Middleware validate baseado em Zod para validação de body, query e params | CODIGO | src/middlewares/validate.middleware.ts |
| FDD-INT-10 | docs/FDD.md | Integração Código | Logger Pino e lista redactPaths já configurados no projeto para logs estruturados | CODIGO | src/shared/logger/index.ts |
| FDD-INT-11 | docs/FDD.md | Integração Código | Helper paginated() e formato PaginatedResponse reutilizados em listagens de webhooks e deliveries | CODIGO | src/shared/http/response.ts |
| FDD-INT-12 | docs/FDD.md | Integração Código | Factory createPrismaClient() reutilizada no processo separado src/worker.ts | CODIGO | src/config/database.ts |
| FDD-INT-13 | docs/FDD.md | Integração Código | Geração e propagação de X-Request-Id para correlação de logs/tracing | CODIGO | src/middlewares/request-logger.middleware.ts |
| FDD-INT-14 | docs/FDD.md | Integração Código | Runtime Node.js >=20 e scripts npm do projeto onde será adicionado o script worker | CODIGO | package.json |
| ADR-001 | docs/adrs/ADR-001-outbox-no-mysql.md | Decisão Arquitetural | Padrão Outbox no MySQL na mesma transação da mudança de status com IDs UUID e snapshot do payload | TRANSCRICAO | [09:06] Diego |
| ADR-002 | docs/adrs/ADR-002-worker-separado-em-polling.md | Decisão Arquitetural | Worker em processo separado (src/worker.ts, npm run worker) com polling de 2s e single-worker inicial | TRANSCRICAO | [09:11] Larissa |
| ADR-003 | docs/adrs/ADR-003-retry-backoff-exponencial-e-dlq.md | Decisão Arquitetural | Política de 5 tentativas com backoff exponencial (1m/5m/30m/2h/12h), DLQ separada e replay manual ADMIN | TRANSCRICAO | [09:17] Larissa |
| ADR-004 | docs/adrs/ADR-004-autenticacao-hmac-sha256-e-rotacao-de-secret.md | Decisão Arquitetural | Assinatura HMAC-SHA256 sobre payload, secret única por endpoint e rotação com grace period de 24h | TRANSCRICAO | [09:22] Sofia |
| ADR-005 | docs/adrs/ADR-005-garantia-at-least-once-com-x-event-id.md | Decisão Arquitetural | Garantia de entrega at-least-once com deduplicação no cliente via X-Event-Id | TRANSCRICAO | [09:26] Larissa |
| ADR-006 | docs/adrs/ADR-006-reuso-dos-padroes-existentes-do-projeto.md | Decisão Arquitetural | Reuso máximo de AppError, Pino, error middleware, módulo em src/modules/webhooks, Zod e prefixo WEBHOOK_ | TRANSCRICAO | [09:30] Larissa |
