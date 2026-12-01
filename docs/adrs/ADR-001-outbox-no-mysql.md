# ADR-001: Padrão Outbox no MySQL com Snapshot na Transação

## Status
Aceito

## Contexto
O Order Management System (OMS) precisa notificar clientes B2B (Atlas Comercial, MaxDistribuição e Nova Cargo) quando o status de um pedido muda, com latência percebida abaixo de 10 segundos ([TRANSCRICAO.md](../../TRANSCRICAO.md) `[09:00]–[09:02] Marcos`).

Atualmente, a transição de status ocorre em `OrderService.changeStatus` (`src/modules/orders/order.service.ts`), dentro de uma transação Prisma (`this.prisma.$transaction`) que valida a máquina de estados (`src/modules/orders/order.status.ts`), atualiza `orders`, grava auditoria em `order_status_history` e ajusta `stockQuantity` em `products` (`prisma/schema.prisma`). A aplicação usa exclusivamente MySQL via Prisma e não possui broker de mensagens, filas ou infraestrutura de eventos.

Disparar chamadas HTTP de webhook de forma síncrona durante essa transação acoplaria a disponibilidade e latência da mudança de status à disponibilidade dos endpoints externos dos clientes. Além disso, o time é enxuto e evitar nova infraestrutura operacional (como Redis Cluster ou broker dedicado) é uma restrição explícita da reunião (`[09:07] Diego`).

## Decisão
Adotar o **Transactional Outbox Pattern** diretamente no banco MySQL existente, com as seguintes definições:
1. Criar a tabela `webhook_outbox` no `prisma/schema.prisma`, com IDs no padrão UUID (`@db.Char(36)`), seguindo o restante do projeto (`[09:51] Larissa`).
2. Dentro da mesma transação Prisma de `OrderService.changeStatus` (`src/modules/orders/order.service.ts`), invocar uma função desacoplada `publishWebhookEvent(tx, order, fromStatus, toStatus)` que filtra os webhooks ativos do cliente inscritos no `toStatus` e insere os eventos correspondentes na `webhook_outbox` (`[09:06] Diego`, `[09:34] Bruno`, `[09:41] Bruno`).
3. Persistir o **snapshot do payload JSON já renderizado** no momento da inserção na outbox, garantindo que alterações futuras no pedido não distorçam o estado referente àquela transição (`[09:52] Larissa`, `[09:52] Diego`).
4. Indexar a tabela por `status` e `created_at` (além de `next_retry_at` para reenvios) para manter a leitura de pendentes eficiente (`[09:08] Diego`).
5. Se a inserção na `webhook_outbox` falhar, toda a transação de mudança de status sofre rollback, evitando perda silenciosa de eventos (`[09:40] Bruno`, `[09:41] Diego`).

## Alternativas Consideradas

### 1. Disparo HTTP síncrono dentro de `OrderService.changeStatus`
- **Descrição:** Fazer a requisição HTTP para o endpoint do cliente diretamente no serviço de pedidos ao mudar o status.
- **Motivo do descarte:** A transação atual já realiza múltiplas escritas críticas (pedido, histórico e estoque). Uma chamada HTTP lenta ou um cliente fora do ar travaria a mudança de status e criaria dilema insolúvel de rollback (`[09:04] Bruno`, `[09:06] Diego`).

### 2. Fila dedicada em Redis Streams (ou broker externo)
- **Descrição:** Publicar eventos em Redis Streams para consumo assíncrono por workers.
- **Motivo do descarte:** Exigiria provisionar, monitorar e manter nova infraestrutura (ex.: Redis Cluster), considerada *overengineering* para um time pequeno, além de não oferecer atomicidade nativa com a transação MySQL sem um mecanismo adicional de outbox (`[09:07] Larissa`, `[09:07] Diego`).

### 3. Armazenar apenas `order_id` na outbox e montar o payload no envio
- **Descrição:** Gravar apenas referências na outbox e consultar `orders` no momento em que o worker disparar o webhook.
- **Motivo do descarte:** Se o pedido sofrer novas alterações antes do disparo ou durante retries, o payload enviado não refletiria o estado exato do momento da transição (`[09:51] Bruno`, `[09:52] Larissa`).

## Consequências

### Positivas
- **Atomicidade garantida:** Se o commit da mudança de status ocorre, o evento está garantidamente persistido na outbox; se houver rollback, nenhum evento órfão é gerado.
- **Zero nova infraestrutura:** Reutiliza integralmente o MySQL e o Prisma já operados pelo time.
- **Fidelidade histórica:** O snapshot do payload preserva o estado exato do pedido no instante da transição.
- **Menor volume de tabela:** Filtrar assinaturas no momento da inserção evita gravar linhas para clientes/status sem interesse (`[09:34] Bruno`).

### Negativas e Trade-offs
- **Carga adicional no MySQL:** A tabela `webhook_outbox` adiciona escritas na transação de pedidos e leituras periódicas do worker no mesmo banco transacional.
- **Crescimento contínuo da tabela:** Sem rotina de arquivamento/expurgo de linhas entregues (ex.: após 30 dias — explicitamente fora do escopo desta fase conforme `[09:08] Diego`), a tabela crescerá ao longo do tempo e exigirá manutenção futura.
- **Acoplamento transacional na falha de escrita:** Falhas na inserção da outbox causam rollback da mudança de status do pedido (trade-off aceito em favor da consistência forte).
