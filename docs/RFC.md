# RFC: Sistema de Webhooks Outbound para Notificação de Mudança de Status de Pedidos

- **Autor:** Arquitetura / Engenharia OMS
- **Status:** Em Revisão
- **Data:** 2026-12-01
- **Revisores:** Larissa (Tech Lead), Marcos (Product Manager), Bruno (Engenheiro Pleno — Pedidos), Diego (Engenheiro Sênior — Plataforma), Sofia (Engenheira de Segurança)

> **Escopo deste RFC:** Este documento consolida a proposta arquitetural discutida na reunião técnica ([TRANSCRICAO.md](../TRANSCRICAO.md)) para revisão formal do time. Ele foca em *o que propomos, por quê, alternativas descartadas e questões em aberto*; contratos detalhados de API, payloads e implementação estão especificados no [FDD](FDD.md).

---

## 1. Resumo executivo (TL;DR)

Propomos introduzir um **Sistema de Webhooks Outbound** no OMS utilizando o **padrão Transactional Outbox sobre o MySQL existente**, acoplado à transação de mudança de status de pedidos (`OrderService.changeStatus`), e um **worker em processo Node.js separado** que consome eventos via polling a cada 2 segundos. As entregas terão garantia **at-least-once** com deduplicação via `X-Event-Id`, assinatura **HMAC-SHA256** com secret única por endpoint (e rotação com *grace period* de 24h), política de **5 retries com backoff exponencial** (`1m / 5m / 30m / 2h / 12h`) e encaminhamento de falhas permanentes para uma **Dead Letter Queue (DLQ)** em tabela dedicada com replay manual restrito a `ADMIN`.

---

## 2. Contexto e problema

- **Estado atual:** O OMS (`order-management-api`) opera em Node.js + TypeScript + Express + Prisma + MySQL, com módulos para autenticação, usuários, clientes, produtos e pedidos. O ciclo de vida de pedidos já possui máquina de estados (`src/modules/orders/order.status.ts`), controle transacional de estoque e histórico de auditoria (`order_status_history`), porém **não possui nenhum mecanismo de notificação externa, eventos, filas ou webhooks**.
- **Problema a resolver:** Três clientes B2B (Atlas Comercial, MaxDistribuição e Nova Cargo) realizam polling constante em `GET /api/v1/orders` para detectar mudanças de status, gerando integrações lentas e custosas — com risco explícito de churn da Atlas caso a solução não seja entregue no trimestre.
- **Restrições conhecidas:**
  - Notificações são estritamente **outbound** (do OMS para os clientes), com latência percebida abaixo de **10 segundos**.
  - O time é enxuto e não deve introduzir nova infraestrutura operacional (como Redis Cluster ou broker de mensageria) nesta fase.
  - O prazo estimado para entrega completa (incluindo 2 dias úteis para revisão de segurança) é de **3 sprints**.

---

## 3. Proposta técnica

### Visão geral da solução
A arquitetura proposta estende o monólito modular atual com dois blocos complementares, reutilizando integralmente os padrões do repositório (Express, Prisma, Zod, `AppError`, Pino, `authenticate`/`requireRole`):

1. **Módulo de Webhooks na API (`src/modules/webhooks/`):**
   - Exporá operações autenticadas para cadastro, listagem, edição, remoção, rotação de secret e consulta de histórico de entregas (`deliveries`) por endpoint, além de um endpoint administrativo (`ADMIN`) para replay manual da DLQ.
   - Fornecerá uma função transacional `publishWebhookEvent(tx, order, fromStatus, toStatus)` invocada dentro da transação já existente de `OrderService.changeStatus`.
2. **Worker de Entrega em Processo Separado (`src/worker.ts`):**
   - Executará como processo Node.js independente (`npm run worker`) com sua própria instância de `PrismaClient` conectada ao mesmo MySQL.
   - Fará polling a cada **2 segundos** em lotes pequenos sobre a tabela `webhook_outbox`, disparando requisições HTTPS (`POST`) com timeout de **10 segundos**, assinatura HMAC-SHA256 e headers de rastreabilidade.

### Fluxo macro
1. Um operador altera o status de um pedido via API (`OrderService.changeStatus`).
2. Na **mesma transação SQL** que atualiza `orders`, grava `order_status_history` e ajusta estoque, o sistema verifica webhooks ativos do cliente inscritos no novo status e insere o **snapshot do payload JSON** na tabela `webhook_outbox`.
3. O worker separado lê eventos pendentes ordenados por `created_at`, assina o payload com HMAC-SHA256 e executa o `POST` HTTPS para a URL configurada.
4. Em caso de sucesso (`2xx`), marca o evento como entregue e registra a tentativa no histórico.
5. Em caso de erro ou timeout (10s), agenda retry com backoff exponencial (`1m`, `5m`, `30m`, `2h`, `12h`). Após 5 tentativas falhas, move o registro para a tabela `webhook_dead_letter`, onde pode ser reprocessado manualmente por um `ADMIN`.

### Principais propriedades arquiteturais
- **Confiabilidade e entrega:** Atomicidade entre mudança de status e enfileiramento (Outbox) + entrega *at-least-once* com `X-Event-Id` para idempotência no consumidor.
- **Segurança:** HTTPS obrigatório, assinatura `HMAC-SHA256` em `X-Signature`, secret única por endpoint com rotação sem downtime (*grace period* de 24h), limite de payload de 64KB e controle de acesso `ADMIN` no replay de DLQ.
- **Desacoplamento e execução:** Processo de worker isolado do servidor HTTP da API; execução inicial *single-worker* com ordenação implícita por `order_id`.

---

## 4. Alternativas consideradas

### [RFC-ALT-01] Disparo HTTP síncrono dentro de `OrderService.changeStatus`
- **Descrição:** Chamar o endpoint de webhook do cliente diretamente durante a requisição de mudança de status do pedido.
- **Motivo do descarte / Trade-off:** A transação de `changeStatus` já executa operações críticas (pedido, histórico e débito/estorno de estoque). Acoplar chamadas HTTP externas bloquearia a operação diante de clientes lentos e criaria dilema insolúvel de rollback quando o cliente estivesse indisponível.

### [RFC-ALT-02] Fila dedicada com Redis Streams (ou broker externo)
- **Descrição:** Introduzir Redis Streams para enfileirar e distribuir eventos de mudança de status para workers.
- **Motivo do descarte / Trade-off:** Exigiria provisionar e operar nova infraestrutura (Redis Cluster) por um time pequeno (*overengineering*), além de não oferecer atomicidade nativa com a transação MySQL sem implementar Outbox de qualquer forma.

### [RFC-ALT-03] Triggers do MySQL para notificação reativa do worker
- **Descrição:** Usar triggers no banco de dados para acionar o worker imediatamente após inserção na outbox, evitando polling.
- **Motivo do descarte / Trade-off:** O MySQL não possui `LISTEN/NOTIFY` nativo como o PostgreSQL; triggers só executam SQL e exigiriam artifícios frágeis para notificar processos externos. O polling de 2s atende com folga o limite de 10s acordado com os clientes.

### [RFC-ALT-04] Política de retry indefinido ou com apenas 3 tentativas
- **Descrição:** Retentar entregas indefinidamente até obter sucesso ou limitar a apenas 3 tentativas rápidas (~30 minutos).
- **Motivo do descarte / Trade-off:** Retry indefinido deixaria eventos órfãos para sempre quando um cliente desativasse o endpoint; apenas 3 tentativas não cobririam janelas reais de manutenção planejada (~2 horas) já observadas nos clientes. Cinco tentativas cobrem ~15 horas.

### [RFC-ALT-05] Secret HMAC global única para toda a plataforma
- **Descrição:** Utilizar uma única chave secreta compartilhada para assinar webhooks de todos os clientes.
- **Motivo do descarte / Trade-off:** O vazamento da chave por um único cliente comprometeria a segurança e autenticidade das notificações de todos os demais clientes.

### Síntese de trade-offs da abordagem escolhida
- **Prós:** Zero nova infraestrutura, consistência transacional forte, isolamento entre API e worker, segurança aderente a padrões de mercado e entrega estimada em 3 sprints.
- **Contras:** Latência mínima de até 2s pelo polling, carga adicional no MySQL transacional, responsabilidade de deduplicação transferida ao cliente (`X-Event-Id`) e ausência de ordenação global em futura escala multi-worker.

---

## 5. Questões em aberto

1. **[RFC-OQ-01] Rate limiting de envio por cliente:** Ainda não foi definido se será necessário limitar a taxa de chamadas outbound quando um cliente tiver dezenas de pedidos mudando de status no mesmo minuto. Decisão atual: observar em produção e implementar posteriormente se virar gargalo nos clientes.
2. **[RFC-OQ-02] Estratégia para escala multi-worker e ordenação:** Com o modelo inicial *single-worker*, há ordenação implícita por `order_id`. Caso o volume cresça e exija múltiplos workers em paralelo, será necessário decidir entre particionamento por `order_id` ou lock pessimista no MySQL.
3. **[RFC-OQ-03] Política de retenção e arquivamento da `webhook_outbox`:** Foi mencionado arquivar linhas entregues após ~30 dias, porém a rotina automatizada de expurgo/arquivamento ficou fora desta fase e precisará ser definida antes que o volume da tabela cresça significativamente.
4. **[RFC-OQ-04] Endurecimento de permissões (RBAC) no CRUD de webhooks:** Nesta fase, qualquer usuário autenticado (`OPERATOR` ou `ADMIN`) pode gerenciar configurações de webhooks. Resta avaliar em fases futuras se o CRUD deve ser restrito por papel ou escopo de cliente.
5. **[RFC-OQ-05] Notificação proativa por e-mail em falhas consecutivas:** Foi levantada a ideia de avisar clientes por e-mail após falhas repetidas (ex.: 3 falhas seguidas), mas foi adiada para fase posterior após medição de impacto em produção.

---

## 6. Impacto e riscos

### Impacto no sistema existente
- **Aplicação e banco de dados:** Alteração crítica e pontual no método `changeStatus` de `src/modules/orders/order.service.ts` para incluir a inserção na `webhook_outbox` dentro da transação existente. Adição de `webhook_outbox`, `webhook_dead_letter` e tabelas de configuração de webhooks e histórico de entregas no `prisma/schema.prisma`, com migração aditiva sem quebra de contratos existentes.
- **Operação e infraestrutura:** Introdução de um segundo processo Node.js (`npm run worker` via `src/worker.ts`), conectado à mesma `DATABASE_URL` do MySQL com instância própria de `PrismaClient`.

### Riscos e mitigação

| Risco | Impacto | Mitigação |
| --- | --- | --- |
| Falha na inserção da outbox causar rollback na mudança de status do pedido | Alto | Validar payload (limite de 64KB) e schema antes/durante o fluxo; cobertura rigorosa de testes de integração na transação de `changeStatus`. |
| Crescimento descontrolado das tabelas `webhook_outbox` e `webhook_deliveries` no MySQL | Médio | Índices compostos por `status`/`created_at`, filtragem de assinaturas antes da inserção e planejamento futuro de arquivamento (>30 dias). |
| Cliente não implementar deduplicação por `X-Event-Id` e processar pedidos duplicados | Médio | Documentar explicitamente a garantia *at-least-once* e o uso de `X-Event-Id` no portal de desenvolvedor antes do onboarding dos clientes. |
| Vazamento de secrets de webhook em logs da API ou do worker | Alto | Estender `redactPaths` no Pino (`src/shared/logger/index.ts`), retornar a secret apenas na criação/rotação e realizar revisão obrigatória de segurança (2 dias úteis) antes do deploy. |
| Indisponibilidade prolongada de endpoint de cliente (>15h) acumular eventos em DLQ | Médio | Monitorar contagem de eventos em `webhook_dead_letter` via logs/métricas e prover replay manual auditado para `ADMIN`. |

---

## 7. Decisões relacionadas

- [ADR-001 — Padrão Outbox no MySQL com Snapshot na Transação](adrs/ADR-001-outbox-no-mysql.md): Garante atomicidade entre mudança de status e registro do evento sem nova infraestrutura.
- [ADR-002 — Worker em Processo Separado com Polling de 2 Segundos](adrs/ADR-002-worker-separado-em-polling.md): Isola o processamento assíncrono em `src/worker.ts` atendendo o SLA de <10s.
- [ADR-003 — Política de Retry com Backoff Exponencial, DLQ Separada e Replay Manual](adrs/ADR-003-retry-backoff-exponencial-e-dlq.md): Define 5 tentativas (`1m/5m/30m/2h/12h`), timeout de 10s, tabela `webhook_dead_letter` e replay `ADMIN`.
- [ADR-004 — Autenticação HMAC-SHA256 com Secret por Endpoint e Rotação com Grace Period de 24h](adrs/ADR-004-autenticacao-hmac-sha256-e-rotacao-de-secret.md): Define autenticidade, integridade, TLS obrigatório e rotação segura de credenciais.
- [ADR-005 — Garantia de Entrega At-Least-Once com Idempotência via X-Event-Id](adrs/ADR-005-garantia-at-least-once-com-x-event-id.md): Formaliza o contrato de entrega e deduplicação no cliente consumidor.
- [ADR-006 — Reuso Integral dos Padrões e Infraestrutura Existentes do Projeto](adrs/ADR-006-reuso-dos-padroes-existentes-do-projeto.md): Padroniza o módulo `src/modules/webhooks/`, `AppError` (`WEBHOOK_*`), Pino, Zod e middlewares existentes.
