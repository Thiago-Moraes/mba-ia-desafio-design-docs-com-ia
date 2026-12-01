# ADR-002: Worker em Processo Separado com Polling de 2 Segundos

## Status
Aceito

## Contexto
Com a adoção do padrão Outbox no MySQL ([ADR-001](ADR-001-outbox-no-mysql.md)), é necessário definir como e onde os eventos pendentes serão lidos e entregues aos endpoints HTTP dos clientes. Os clientes aceitam latência inferior a 10 segundos como "tempo real" (`[09:02] Marcos`).

Atualmente a aplicação possui um único entrypoint HTTP em `src/server.ts`, que inicializa Express (`src/app.ts`) e compartilha a instância `prisma` de `src/config/database.ts`. O MySQL não possui mecanismo nativo de pub/sub como `LISTEN/NOTIFY` do PostgreSQL (`[09:09] Diego`).

## Decisão
1. **Processo Node.js separado:** Criar um novo entrypoint `src/worker.ts` (com script `npm run worker` no `package.json`, análogo ao `src/server.ts`), executando a lógica de processamento em `src/modules/webhooks/webhook.worker.ts` (`[09:11] Diego`, `[09:11] Larissa`, `[09:28] Bruno`).
2. **Conexão própria ao banco:** O worker conectará ao mesmo MySQL usando a mesma `DATABASE_URL`, porém com sua própria instância de `PrismaClient` (via `createPrismaClient()` de `src/config/database.ts`), visto que `PrismaClient` é por processo (`[09:11] Bruno`, `[09:30] Bruno`).
3. **Polling a cada 2 segundos:** O loop do worker consultará a `webhook_outbox` a cada 2 segundos, buscando eventos pendentes elegíveis em lotes pequenos ordenados por `created_at` (`[09:08]–[09:09] Diego`, `[09:10] Larissa`).
4. **Execução single-worker nesta fase:** Operar inicialmente com uma única instância do worker, o que fornece ordenação implícita por `order_id` (via `created_at`). Garantia de ordenação global e paralelismo com múltiplos workers (ex.: particionamento por `order_id` ou lock pessimista) ficam registrados como evolução futura (`[09:12]–[09:13] Diego`, `[09:13] Larissa`).

## Alternativas Consideradas

### 1. Executar o worker dentro do mesmo processo da API (`src/server.ts`)
- **Descrição:** Rodar `setInterval` ou loop assíncrono no mesmo processo Express da API.
- **Motivo do descarte:** Reinícios, deploys ou falhas da API derrubariam ou interromperiam o processamento de webhooks, além de competir por CPU e conexões com requisições HTTP de pedidos (`[09:11] Diego`).

### 2. Triggers do MySQL para disparo reativo
- **Descrição:** Utilizar triggers SQL no MySQL ao inserir na outbox para acordar o worker imediatamente.
- **Motivo do descarte:** Triggers no MySQL executam apenas SQL e não notificam processos externos nativamente; improvisar comunicação externa (arquivos/HTTP) seria frágil e não justificável diante do SLA de 10 segundos (`[09:09] Bruno`, `[09:09] Diego`).

### 3. Múltiplos workers em paralelo desde a fase 1
- **Descrição:** Escalar horizontalmente múltiplos workers com particionamento por `order_id` ou lock pessimista.
- **Motivo do descarte:** Complexidade desnecessária para o volume inicial (três clientes B2B). Adiado para quando houver necessidade real de escala (`[09:12]–[09:13] Diego`).

## Consequências

### Positivas
- **Isolamento de falhas e ciclos de vida:** Reiniciar ou escalar a API HTTP não interrompe a fila de entregas do worker (e vice-versa).
- **Simplicidade operacional e atendimento ao SLA:** Polling de 2s atende com folga o requisito de entrega abaixo de 10s, sem exigir extensões ou recursos inexistentes no MySQL.
- **Ordenação implícita por pedido:** Com um único worker processando por `created_at`, transições rápidas de um mesmo pedido tendem a ser entregues na ordem cronológica.

### Negativas e Trade-offs
- **Latência mínima de até 2 segundos:** No pior caso, um evento aguarda até 2s para ser coletado pelo ciclo de polling (`[09:10] Larissa`).
- **Consultas periódicas mesmo ocioso:** O worker executa uma query leve no MySQL a cada 2 segundos, mesmo quando não há eventos pendentes.
- **Limite de throughput e ordenação não global:** Um único worker limita o throughput máximo em picos e não garante ordenação global caso futuramente múltiplas instâncias sejam ativadas sem particionamento/lock (`[09:13] Larissa`).
