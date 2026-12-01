# ADR-005: Garantia de Entrega At-Least-Once com Idempotência via X-Event-Id

## Status
Aceito

## Contexto
Em comunicações HTTP distribuídas com retentativas automáticas ([ADR-003](ADR-003-retry-backoff-exponencial-e-dlq.md)), falhas de rede após o cliente processar o evento — como timeout na leitura da resposta ou queda do worker antes de confirmar a entrega no banco — podem causar o reenvio do mesmo evento. É necessário definir explicitamente o contrato de garantia de entrega entre o OMS e os clientes integradores (`[09:24]–[09:26] Diego`).

## Decisão
1. **Semântica *at-least-once*:** O sistema garante que todo evento confirmado na outbox será entregue **pelo menos uma vez** (dentro da janela de retries/DLQ), podendo eventualmente ser entregue mais de uma vez em cenários de falha de rede ou timeout (`[09:24] Diego`, `[09:26] Larissa`).
2. **Header `X-Event-Id` imutável:** Gerar um UUID único (`event_id`) no momento em que o evento é inserido na `webhook_outbox`, incluí-lo no corpo JSON (`event_id`) e enviá-lo no header HTTP `X-Event-Id` em todas as tentativas e eventuais replays (`[09:25] Diego`, `[09:43]–[09:44] Diego`).
3. **Deduplicação no consumidor:** Os clientes integradores devem implementar processamento idempotente utilizando o `X-Event-Id` como chave de deduplicação, requisito que será destacado na documentação de integração pelo time de Produto (`[09:25]–[09:26] Diego`, `[09:26] Marcos`).

## Alternativas Consideradas

### 1. Garantia *exactly-once*
- **Descrição:** Assegurar que cada evento seja entregue exatamente uma única vez sem duplicatas.
- **Motivo do descarte:** Exigiria protocolo de coordenação distribuída entre os dois lados (emissor e receptor externo), elevando drasticamente a complexidade e contrariando o padrão consolidado de mercado (como Stripe e GitHub) (`[09:25] Diego`).

## Consequências

### Positivas
- **Alta confiabilidade sem complexidade distribuída excessiva:** Evita perda de notificações mantendo o protocolo HTTP simples e alinhado às práticas de mercado.
- **Rastreabilidade ponta a ponta:** O mesmo `X-Event-Id` correlaciona o registro da outbox, o histórico de tentativas (`deliveries`), a DLQ e o processamento no cliente.

### Negativas e Trade-offs
- **Responsabilidade compartilhada com o cliente:** Transfere ao consumidor a obrigação de deduplicar eventos repetidos usando `X-Event-Id` (`[09:25] Sofia`, `[09:25] Diego`).
- **Necessidade de documentação clara:** Se o cliente ignorar a idempotência, reenvios após timeout podem gerar efeitos duplicados no ERP/sistema dele.
