# PRD: Order Management System (OMS) — Sistema de Webhooks de Notificação de Pedidos

- **Versão:** 1.0.0
- **Data:** 2026-12-01
- **Responsável:** Produto & Engenharia OMS (baseado na reunião técnica conduzida por Larissa e Marcos)

---

## 1. Resumo e contexto da feature

O Sistema de Webhooks de Notificação de Pedidos adiciona notificações assíncronas **outbound** (do OMS para sistemas externos) sempre que um pedido sofre transição de status no Order Management System (`order-management-api`). Hoje o OMS opera em produção com módulos de autenticação, usuários, clientes, produtos e pedidos, mas não possui nenhum mecanismo de eventos ou notificações externas. A feature permitirá que clientes B2B recebam atualizações em tempo quase real (abaixo de 10 segundos), com autenticidade verificável, confiabilidade de entrega e histórico consultável via API.

---

## 2. Problema e motivação

### Problemas priorizados
- **Integração lenta e custosa via polling (Prioridade Alta):** Os clientes B2B ficam consultando periodicamente `GET /api/v1/orders` para descobrir se algum pedido mudou de status, elevando custo operacional e latência nas integrações deles.
- **Risco iminente de churn comercial (Prioridade Alta):** Três clientes B2B — **Atlas Comercial**, **MaxDistribuição** e **Nova Cargo** — solicitaram formalmente notificações em tempo real; a Atlas sinalizou possibilidade de migrar para um concorrente caso a solução não seja entregue até o fim do trimestre (fim de novembro).
- **Ausência de infraestrutura de eventos no OMS (Prioridade Média):** O sistema atual não dispõe de fila, outbox ou histórico de entregas externas para suportar integrações orientadas a eventos.

### Motivação
Entregar uma solução confiável, segura e de baixo custo operacional dentro de **3 sprints**, eliminando o polling recorrente dos clientes B2B, retendo contas estratégicas (especialmente Atlas Comercial) e estabelecendo uma base sustentável de eventos sobre a stack atual do OMS.

---

## 3. Público-alvo e cenários de uso

### Público-alvo
- **Clientes B2B integradores (Atlas Comercial, MaxDistribuição, Nova Cargo):** Sistemas externos/ERPs que consomem notificações HTTPS de mudança de status de pedidos.
- **Usuários operadores do OMS (role `OPERATOR` e `ADMIN`):** Operadores autenticados que cadastram, editam, consultam e gerenciam webhooks em nome dos clientes via API.
- **Administradores da plataforma (role `ADMIN`):** Responsáveis por inspecionar falhas permanentes (DLQ) e acionar reprocessamento manual auditado.

### Cenários de uso chave
1. **Notificação de mudança de status em tempo quase real:** Quando um pedido da Atlas Comercial muda de `PAID` para `SHIPPED`, o ERP da Atlas recebe um `POST` HTTPS assinado em menos de 10 segundos e atualiza seu fluxo logístico automaticamente.
2. **Assinatura seletiva de eventos:** Um cliente configura um webhook para ouvir apenas `SHIPPED` e `DELIVERED`, evitando ruído de transições intermediárias que não lhe interessam.
3. **Troca segura de credencial sem downtime:** Após suspeita de vazamento de secret em logs do cliente, o webhook rotaciona a secret mantendo a anterior válida por 24 horas para migração gradual.
4. **Diagnóstico e recuperação de falhas:** Após uma manutenção planejada de 2 horas no ERP do cliente, as retentativas automáticas entregam os eventos pendentes; caso a queda ultrapasse ~15 horas, o administrador reprocessa os eventos manualmente a partir da DLQ.

### Onde essa feature será implantada
No repositório existente da API do OMS (`order-management-api` — Node.js, TypeScript, Express, Prisma, MySQL), sob o prefixo `/api/v1`, acrescido de um processo worker separado conectado ao mesmo banco de dados.

---

## 4. Objetivos e métricas de sucesso

| Objetivo | Métrica | Meta |
| --- | --- | --- |
| Entregar notificações em "tempo real" para clientes B2B | Latência entre mudança de status no OMS e envio HTTP inicial pelo worker | `< 10 segundos` (polling configurado em 2s) |
| Eliminar dependência de polling manual em `GET /api/v1/orders` | Migração dos clientes solicitantes (Atlas Comercial, MaxDistribuição, Nova Cargo) para notificações outbound | Atender os `3` clientes solicitantes sem necessidade de polling recorrente |
| Garantir resiliência durante manutenções planejadas dos clientes | Janela coberta por retentativas automáticas antes de DLQ | `5 tentativas` em janela de `~15 horas` (`1m / 5m / 30m / 2h / 12h`) |
| Reter conta estratégica dentro da janela comercial | Prazo de entrega completo (incluindo 2 dias úteis de revisão de segurança) | Entrega em até `3 sprints` (fim de novembro) |

---

## 5. Escopo

### Incluso
- API autenticada de CRUD de configurações de webhooks por `customerId` (`POST`, `GET`, `PATCH`, `DELETE`).
- Filtro de eventos por lista de `OrderStatus` no cadastro/edição do webhook.
- Geração automática de secret única por endpoint e endpoint de rotação com *grace period* de 24 horas.
- Enfileiramento transacional de eventos na mudança de status de pedidos (Outbox no MySQL com snapshot do payload).
- Disparo assíncrono outbound HTTPS via worker separado, assinado com `HMAC-SHA256` e headers padronizados (`X-Event-Id`, `X-Signature`, `X-Timestamp`, `X-Webhook-Id`).
- Retentativas com backoff exponencial (5 tentativas) e persistência de falhas permanentes em Dead Letter Queue (DLQ).
- Endpoint de consulta de histórico de entregas por webhook (`GET /api/v1/webhooks/:id/deliveries`).
- Endpoint administrativo (`ADMIN`) auditado para replay manual de eventos na DLQ (`POST /api/v1/admin/webhooks/dead-letter/:id/replay`).

### Fora de escopo
- **Webhooks inbound (descartado):** Clientes enviando eventos para o OMS — escopo estritamente outbound (`TRANSCRICAO.md [09:02] Marcos`).
- **Alerta por e-mail em falhas consecutivas (adiado):** Envio automático de e-mail ao cliente após falhas repetidas (ex.: 3 falhas seguidas) foi adiado para fase futura após medição de impacto (`TRANSCRICAO.md [09:37] Larissa`).
- **Painel / dashboard visual de webhooks (descartado nesta fase):** Interface gráfica para o cliente gerenciar webhooks é projeto separado do time de frontend; esta fase entrega apenas endpoints e documentação no portal (`TRANSCRICAO.md [09:39]–[09:40] Larissa`).
- **Rate limiting de envio outbound por cliente (adiado / em observação):** Controle de vazão por cliente será observado em produção e avaliado posteriormente (`TRANSCRICAO.md [09:38]–[09:39] Diego/Larissa`).
- **Rotina automatizada de arquivamento da outbox (fora de escopo):** Expurgo/arquivamento de registros entregues após ~30 dias não entra nesta fase (`TRANSCRICAO.md [09:08] Diego`).
- **Ordenação global e escala multi-worker (adiado):** Garantia de ordenação global entre múltiplos workers (particionamento por `order_id` ou lock pessimista) fica para evolução futura (`TRANSCRICAO.md [09:12]–[09:13] Diego/Larissa`).

---

## 6. Requisitos funcionais

### [PRD-FR-01] Cadastrar webhook para um cliente
Permitir que um usuário autenticado cadastre um endpoint de webhook para um `customerId`, informando `url` (obrigatório `https://`) e lista de `events` (`OrderStatus` desejados). O servidor gera automaticamente a `secret` única e a devolve na resposta de criação.
- **Prioridade:** Alta
- **Origem:** `TRANSCRICAO.md [09:21] Bruno`, `[09:23] Sofia`, `[09:31]–[09:32] Marcos/Larissa`

**Fluxo principal**
- Usuário autenticado envia `POST /api/v1/webhooks` com `customerId`, `url` e `events`.
- Sistema valida autenticação JWT, existência do cliente, protocolo HTTPS da URL e lista válida de status.
- Sistema gera `secret` criptográfica única, persiste o webhook como ativo e retorna `201 Created` contendo a `secret`.

**Fluxos alternativos e exceções**
- URL com `http://` ou formato inválido é rejeitada na validação.
- `customerId` inexistente retorna erro de recurso não encontrado.

**Erros previstos**
- `WEBHOOK_INVALID_URL` (`400`), `WEBHOOK_INVALID_EVENTS` (`400`), `NOT_FOUND` (`404`), `UNAUTHORIZED` (`401`).

---

### [PRD-FR-02] Listar webhooks de um cliente
Permitir consultar os webhooks cadastrados para um `customerId` com paginação, sem expor o valor da `secret`.
- **Prioridade:** Alta
- **Origem:** `TRANSCRICAO.md [09:33] Bruno`

**Fluxo principal**
- Usuário autenticado envia `GET /api/v1/webhooks?customerId=<uuid>`.
- Sistema retorna lista paginada com `id`, `customerId`, `url`, `events`, `active` e timestamps.

**Fluxos alternativos e exceções**
- Cliente sem webhooks cadastrados retorna lista vazia com paginação zerada.

**Erros previstos**
- `VALIDATION_ERROR` (`400`), `UNAUTHORIZED` (`401`).

---

### [PRD-FR-03] Editar configuração de webhook
Permitir alterar `url`, lista de `events` e estado `active` de um webhook existente.
- **Prioridade:** Alta
- **Origem:** `TRANSCRICAO.md [09:21] Bruno`, `[09:33] Bruno`

**Fluxo principal**
- Usuário autenticado envia `PATCH /api/v1/webhooks/:id` com os campos a atualizar.
- Sistema valida os novos valores (incluindo HTTPS na URL), persiste e retorna `200 OK` sem expor a `secret`.

**Fluxos alternativos e exceções**
- Desativar um webhook (`active: false`) interrompe o enfileiramento de novos eventos para aquele cadastro.

**Erros previstos**
- `WEBHOOK_NOT_FOUND` (`404`), `WEBHOOK_INVALID_URL` (`400`), `WEBHOOK_INVALID_EVENTS` (`400`).

---

### [PRD-FR-04] Remover webhook
Permitir excluir um webhook cadastrado.
- **Prioridade:** Alta
- **Origem:** `TRANSCRICAO.md [09:33] Bruno`

**Fluxo principal**
- Usuário autenticado envia `DELETE /api/v1/webhooks/:id`.
- Sistema remove o cadastro e retorna `204 No Content`.

**Fluxos alternativos e exceções**
- ID inexistente retorna `404`.

**Erros previstos**
- `WEBHOOK_NOT_FOUND` (`404`), `UNAUTHORIZED` (`401`).

---

### [PRD-FR-05] Rotacionar secret de webhook com grace period de 24 horas
Permitir gerar uma nova `secret` para um webhook existente mantendo a `secret` anterior válida em paralelo por 24 horas para migração sem downtime.
- **Prioridade:** Alta
- **Origem:** `TRANSCRICAO.md [09:21]–[09:22] Sofia`

**Fluxo principal**
- Usuário autenticado envia `POST /api/v1/webhooks/:id/rotate-secret`.
- Sistema gera nova `secret`, move a atual para `previousSecret` com expiração em `+24h` e retorna a nova `secret` e a data de expiração da anterior.

**Fluxos alternativos e exceções**
- Após 24 horas, a `previousSecret` deixa de ser utilizada nas assinaturas.

**Erros previstos**
- `WEBHOOK_NOT_FOUND` (`404`), `UNAUTHORIZED` (`401`).

---

### [PRD-FR-06] Enfileirar eventos de mudança de status com filtragem e snapshot atômico
Sempre que um pedido mudar de status (`OrderService.changeStatus`), filtrar webhooks ativos do cliente inscritos no novo status e gravar o snapshot do payload JSON na `webhook_outbox` dentro da mesma transação SQL.
- **Prioridade:** Alta
- **Origem:** `TRANSCRICAO.md [09:06] Diego`, `[09:34] Bruno`, `[09:40]–[09:41] Bruno`, `[09:52] Larissa`

**Fluxo principal**
- Transição de status ocorre em `OrderService.changeStatus`.
- Sistema localiza webhooks ativos do `customerId` cujo filtro `events` inclui `toStatus`.
- Para cada webhook elegível, persiste na `webhook_outbox` o snapshot JSON (sem `items`) e um `event_id` UUID.

**Fluxos alternativos e exceções**
- Nenhum webhook inscrito no `toStatus`: nenhuma linha é inserida na outbox.
- Falha na inserção da outbox ou payload > 64KB: transação inteira sofre rollback.

**Erros previstos**
- `WEBHOOK_PAYLOAD_TOO_LARGE` (`422`).

---

### [PRD-FR-07] Entregar notificações outbound assinadas com HMAC-SHA256
Consumir eventos pendentes na `webhook_outbox` via worker separado (polling de 2s) e enviar `POST` HTTPS com payload enxuto e headers `X-Event-Id`, `X-Signature` (HMAC-SHA256), `X-Timestamp`, `X-Webhook-Id` e `Content-Type: application/json`.
- **Prioridade:** Alta
- **Origem:** `TRANSCRICAO.md [09:09]–[09:11] Diego`, `[09:20] Sofia`, `[09:25] Diego`, `[09:43]–[09:45] Diego/Sofia`

**Fluxo principal**
- Worker busca lote de eventos pendentes ordenados por `created_at`.
- Assina o payload com HMAC-SHA256, executa `POST` HTTPS (timeout 10s) e marca como `DELIVERED` ao receber HTTP `2xx`.

**Fluxos alternativos e exceções**
- Durante *grace period* de 24h após rotação, envia assinatura compatível com ambas as secrets ativas.

**Erros previstos**
- `WEBHOOK_DELIVERY_TIMEOUT`, `WEBHOOK_DELIVERY_FAILED`.

---

### [PRD-FR-08] Retentar entregas com backoff exponencial e encaminhar falhas permanentes para DLQ
Reagendar automaticamente entregas falhas ou com timeout (>10s) por até 5 tentativas (`1m`, `5m`, `30m`, `2h`, `12h`) e mover para a tabela `webhook_dead_letter` após esgotamento.
- **Prioridade:** Alta
- **Origem:** `TRANSCRICAO.md [09:15]–[09:18] Diego/Larissa`, `[09:42] Diego`

**Fluxo principal**
- Em falha/timeout na entrega, incrementa contador de tentativas e agenda próximo envio conforme progressão exponencial.
- Ao esgotar 5 tentativas sem `2xx`, grava registro na `webhook_dead_letter` com payload, motivo da falha e timestamp.

**Fluxos alternativos e exceções**
- Se uma retentativa obtiver `2xx`, o evento é marcado como `DELIVERED` e não vai para DLQ.

**Erros previstos**
- `WEBHOOK_DELIVERY_TIMEOUT`, `WEBHOOK_DELIVERY_FAILED`.

---

### [PRD-FR-09] Consultar histórico de entregas por webhook
Permitir que o cliente/operador visualize o histórico recente de entregas de um webhook (ex.: últimas 100 entregas), contendo status (sucesso/falha), payload enviado, resposta recebida e tempo de resposta.
- **Prioridade:** Alta
- **Origem:** `TRANSCRICAO.md [09:34] Marcos`

**Fluxo principal**
- Usuário autenticado envia `GET /api/v1/webhooks/:id/deliveries`.
- Sistema retorna lista paginada das entregas ordenadas da mais recente para a mais antiga.

**Fluxos alternativos e exceções**
- Webhook sem entregas registradas retorna lista vazia.

**Erros previstos**
- `WEBHOOK_NOT_FOUND` (`404`), `UNAUTHORIZED` (`401`).

---

### [PRD-FR-10] Reprocessar manualmente eventos da DLQ (Admin)
Permitir que um usuário com role `ADMIN` reenvie manualmente um evento da `webhook_dead_letter` de volta para a `webhook_outbox` como pendente, registrando auditoria de quem executou a ação.
- **Prioridade:** Média
- **Origem:** `TRANSCRICAO.md [09:18] Diego`, `[09:35]–[09:36] Diego/Sofia/Larissa`

**Fluxo principal**
- Usuário `ADMIN` envia `POST /api/v1/admin/webhooks/dead-letter/:id/replay`.
- Sistema valida role `ADMIN` (`requireRole('ADMIN')`), recoloca o evento na `webhook_outbox` como `PENDING` mantendo o mesmo `X-Event-Id` e registra log de auditoria com o ID do administrador.

- **Fluxos alternativos e exceções**
  - Usuário com role `OPERATOR` recebe `403 Forbidden`.

**Erros previstos**
- `FORBIDDEN` (`403`), `WEBHOOK_DLQ_NOT_FOUND` (`404`).

---

## 7. Requisitos não funcionais

- **[PRD-NFR-01] Performance / Latência:** Polling do worker a cada **2 segundos** e timeout HTTP de **10 segundos** por tentativa, assegurando entrega inicial abaixo de 10 segundos em condições normais (`TRANSCRICAO.md [09:02] Marcos`, `[09:09] Diego`, `[09:42] Diego`).
- **[PRD-NFR-02] Isolamento e Disponibilidade:** Worker deve executar em processo Node.js separado da API HTTP (`src/worker.ts`) para que reinícios da API não interrompam entregas e vice-versa (`TRANSCRICAO.md [09:11] Diego`).
- **[PRD-NFR-03] Segurança e Autorização:** URLs obrigatoriamente `https://` (TLS), assinatura `HMAC-SHA256` com secret por endpoint, rotação com *grace period* de 24h, autenticação JWT no CRUD e role `ADMIN` obrigatória no replay de DLQ (`TRANSCRICAO.md [09:20]–[09:23] Sofia`, `[09:36] Sofia/Larissa`).
- **[PRD-NFR-04] Limite de Payload:** Payload máximo de **64KB** (`65536` bytes), retornando erro caso ultrapasse (sem truncar) e omitindo lista de `items` do pedido (`TRANSCRICAO.md [09:23]–[09:24] Sofia/Diego/Larissa`, `[09:43] Diego`).
- **[PRD-NFR-05] Confiabilidade e Integridade:** Atomicidade transacional via Outbox no MySQL e garantia *at-least-once* com `X-Event-Id` imutável (`TRANSCRICAO.md [09:06] Diego`, `[09:24]–[09:26] Diego/Larissa`).
- **[PRD-NFR-06] Observabilidade e Auditoria:** Logs estruturados via Pino (sem vazamento de secrets), registro de todas as tentativas em `webhook_deliveries` e auditoria do usuário `ADMIN` nos replays de DLQ (`TRANSCRICAO.md [09:29] Bruno`, `[09:34] Marcos`, `[09:36] Sofia`).
- **[PRD-NFR-07] Padronização e Manutenibilidade:** Reuso integral da stack e padrões existentes (Express, Prisma, Zod, `AppError` com códigos `WEBHOOK_*`, IDs UUID, sem nova infraestrutura de filas) (`TRANSCRICAO.md [09:07] Diego`, `[09:27]–[09:30] Bruno/Larissa`, `[09:51] Larissa`).

---

## 8. Decisões e trade-offs principais

### Decisão: Padrão Outbox no MySQL em vez de fila externa (Redis Streams) ou disparo síncrono
- **Justificativa:** Garante atomicidade com a mudança de status de pedidos sem adicionar nova infraestrutura para um time pequeno.
- **Trade-off:** Adiciona carga de leitura/escrita no MySQL existente e exige planejamento futuro de arquivamento da outbox.
- **Referência:** [ADR-001](adrs/ADR-001-outbox-no-mysql.md)

### Decisão: Worker único separado em polling de 2 segundos
- **Justificativa:** Isola falhas da API e atende com folga o limite de <10s sem depender de recursos inexistentes no MySQL.
- **Trade-off:** Latência mínima de até 2s no pior caso e ausência de ordenação global caso futuramente escale para múltiplos workers.
- **Referência:** [ADR-002](adrs/ADR-002-worker-separado-em-polling.md)

### Decisão: Garantia *at-least-once* com `X-Event-Id`
- **Justificativa:** Padrão de mercado que evita complexidade de coordenação *exactly-once* com sistemas externos.
- **Trade-off:** Transfere ao cliente a responsabilidade de deduplicar eventos repetidos usando `X-Event-Id`.
- **Referência:** [ADR-005](adrs/ADR-005-garantia-at-least-once-com-x-event-id.md)

### Decisão: 5 tentativas de retry (~15h) + DLQ com replay manual
- **Justificativa:** Cobre manutenções planejadas de clientes sem manter eventos pendurados indefinidamente.
- **Trade-off:** Falhas acima de ~15h exigem intervenção manual de um `ADMIN` (sem alerta por e-mail nesta fase).
- **Referência:** [ADR-003](adrs/ADR-003-retry-backoff-exponencial-e-dlq.md)

---

## 9. Dependências

### Segurança: Revisão de código de segurança (Sofia)
- Reservar **pelo menos 2 dias úteis** antes do deploy em produção para revisão dedicada da implementação de assinatura `HMAC-SHA256` e geração/rotação de secrets (`TRANSCRICAO.md [09:46] Sofia`).

### Produto / Documentação: Portal de desenvolvedor (Marcos)
- Publicar documentação de integração via API destacando validação de `X-Signature`, verificação de `X-Timestamp`, rotação de secret (24h) e deduplicação obrigatória por `X-Event-Id` (`TRANSCRICAO.md [09:26] Marcos`, `[09:40] Marcos`).

### Engenharia / Plataforma: Infraestrutura de execução do processo worker
- Provisionar execução contínua do novo processo `npm run worker` (`src/worker.ts`) conectado à mesma `DATABASE_URL` do MySQL em produção (`TRANSCRICAO.md [09:11] Larissa/Diego`).

---

## 10. Riscos e mitigação

### Risco de churn da Atlas Comercial caso o prazo de 3 sprints seja excedido
- **Probabilidade:** Média
- **Impacto:** Alto — perda de conta B2B estratégica para concorrente.
- **Mitigação:**
  - Manter escopo estritamente enxuto (sem dashboard visual, sem e-mail, sem nova infra de filas).
  - Seguir o fatiamento acordado: Sprint 1 (outbox/DLQ), Sprint 2 (worker/retry), Sprint 3 (CRUD/deliveries, integração `changeStatus`, testes e 2 dias úteis de revisão de segurança).
- **Plano de contingência:** Priorizar entrega antecipada do fluxo core (CRUD + disparo + HMAC) para homologação com a Atlas antes do replay de DLQ.

### Clientes não implementarem idempotência via `X-Event-Id` e duplicarem processamentos
- **Probabilidade:** Média
- **Impacto:** Médio — inconsistência operacional no ERP do cliente em cenários de timeout/reenvio.
- **Mitigação:**
  - Destacar explicitamente o contrato *at-least-once* e exemplos de deduplicação no portal de desenvolvedor antes do go-live.
- **Plano de contingência:** Usar o histórico de `deliveries` (`eventId`) para auxiliar o cliente na conciliação de eventos duplicados.

### Vazamento de secret de webhook (no cliente ou nos logs do OMS)
- **Probabilidade:** Baixa
- **Impacto:** Alto — risco de forjamento de eventos de pedidos.
- **Mitigação:**
  - Secret única por endpoint, exibida apenas na criação/rotação, com rotação sem downtime (*grace period* de 24h) e redaction no Pino.
  - Revisão obrigatória de segurança (2 dias úteis) antes do deploy.
- **Plano de contingência:** Rotacionar imediatamente a secret comprometida via endpoint dedicado e auditar entregas recentes.

### Sobrecarga no endpoint do cliente ou na tabela `webhook_outbox` em picos de pedidos
- **Probabilidade:** Baixa
- **Impacto:** Médio — degradação de entrega ou aumento de latência no MySQL.
- **Mitigação:**
  - Filtrar eventos por assinatura antes da inserção, manter payload enxuto (<= 64KB, sem `items`) e indexar `webhook_outbox` por `status`/`created_at`.
- **Plano de contingência:** Implementar rate limiting outbound por cliente (`RFC-OQ-01`) e rotina de arquivamento da outbox (`RFC-OQ-03`) como fast-follow.

---

## 11. Critérios de aceitação

- [ ] Operadores autenticados conseguem criar, listar, editar, remover webhooks e rotacionar secrets (com *grace period* de 24h) via API.
- [ ] Apenas URLs `https://` são aceitas no cadastro/edição.
- [ ] Mudanças de status em pedidos disparam notificações assinadas (`HMAC-SHA256`) em menos de 10 segundos para os webhooks inscritos no novo status.
- [ ] Falhas e timeouts (>10s) executam até 5 retries (`1m/5m/30m/2h/12h`) e encaminham falhas permanentes para a DLQ.
- [ ] Clientes/operadores conseguem consultar o histórico de entregas (`GET /api/v1/webhooks/:id/deliveries`).
- [ ] Apenas usuários `ADMIN` conseguem acionar o replay de DLQ, com registro de auditoria.
- [ ] Revisão de segurança (2 dias úteis) concluída e aprovada antes do deploy em produção.

---

## 12. Estratégia de testes e validação

### Tipos de teste obrigatórios
- **Testes unitários (Vitest):** Validação de schemas Zod (URL HTTPS, lista de `OrderStatus`), geração/rotação de secret, cálculo e verificação de `HMAC-SHA256` (incluindo janela de 24h), validação de tamanho <= 64KB e cálculo da agenda de backoff (`1m/5m/30m/2h/12h`).
- **Testes de integração (Vitest + Supertest + MySQL de teste):** CRUD completo de webhooks, controle de acesso (`authenticate` e `requireRole('ADMIN')` no replay de DLQ), atomicidade/rollback em `OrderService.changeStatus` com `webhook_outbox`, ciclo do worker (sucesso `2xx`, retry, DLQ) e consulta de `deliveries`.
- **Revisão de segurança:** Auditoria dedicada de 2 dias úteis conduzida por Segurança (Sofia) sobre geração de secrets, HMAC-SHA256, TLS e ausência de vazamento em logs.

### Estratégia de validação
- Executar a suíte automatizada (Vitest + Supertest) cobrindo testes unitários e ponta a ponta, seguida pela revisão obrigatória de segurança (2 dias úteis com Sofia) antes do deploy para Atlas Comercial, MaxDistribuição e Nova Cargo.
