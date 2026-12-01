# ADR-003: Política de Retry com Backoff Exponencial, DLQ Separada e Replay Manual

## Status
Aceito

## Contexto
Endpoints de clientes B2B podem ficar temporariamente indisponíveis (manutenções planejadas de até 2 horas, oscilações de rede ou respostas lentas). Sem uma política clara de timeout, retentativa e tratamento de falhas permanentes, eventos de mudança de status seriam perdidos ou ficariam travando a fila indefinidamente (`[09:15]–[09:17] Diego`).

## Decisão
1. **Timeout HTTP de 10 segundos:** Cada tentativa de entrega HTTP do worker terá timeout de 10s; respostas que excederem esse tempo serão tratadas como falha elegível a retry (`[09:42] Diego`, `[09:42] Sofia`).
2. **Até 5 tentativas de retry com backoff exponencial fixo:** Em caso de falha na entrega, o evento será reagendado seguindo a progressão **1 minuto, 5 minutos, 30 minutos, 2 horas e 12 horas** — cobrindo uma janela total aproximada de **14h36m (~15 horas)** (`[09:15]–[09:17] Diego`, `[09:17] Larissa`).
3. **Tabela separada `webhook_dead_letter` (DLQ):** Após esgotar as 5 tentativas de retry sem sucesso, o evento é considerado falha permanente e movido para a tabela `webhook_dead_letter`, preservando payload, motivo da falha e timestamp para auditoria, debug e reprocessamento (`[09:18] Diego`).
4. **Replay manual restrito a `ADMIN`:** Disponibilizar o endpoint administrativo `POST /api/v1/admin/webhooks/dead-letter/:id/replay` protegido por `authenticate` e `requireRole('ADMIN')` (`src/middlewares/auth.middleware.ts`), que recoloca o evento na `webhook_outbox` como pendente e registra em log de auditoria qual administrador executou a ação (`[09:18] Diego`, `[09:35]–[09:36] Sofia`, `[09:36] Larissa`).

## Alternativas Consideradas

### 1. Retry indefinido com backoff
- **Descrição:** Continuar retentando o envio indefinidamente até o endpoint responder `2xx`.
- **Motivo do descarte:** Se um cliente desativar ou abandonar o endpoint, o evento ficaria pendurado eternamente na outbox consumindo recursos (`[09:15] Diego`).

### 2. Limite de 3 tentativas (mais agressivo)
- **Descrição:** Tentar apenas 3 vezes em uma janela curta (~30 minutos) antes de mover para DLQ.
- **Motivo do descarte:** Insuficiente para janelas reais de manutenção planejada dos clientes, que já duraram cerca de 2 horas (`[09:16] Bruno`, `[09:16] Diego`).

### 3. Manter eventos falhos na própria tabela `webhook_outbox` com status `FAILED`
- **Descrição:** Não criar tabela de DLQ e apenas marcar o registro na outbox como falha permanente.
- **Motivo do descarte:** Polui a tabela operacional principal (`webhook_outbox`), degrada a clareza das consultas do worker e dificulta isolar evidências de falhas permanentes para diagnóstico e replay (`[09:17] Larissa`, `[09:18] Diego`).

## Consequências

### Positivas
- **Resiliência a indisponibilidades reais:** A janela de ~15 horas absorve manutenções programadas e quedas temporárias dos clientes sem intervenção humana.
- **Outbox enxuta:** Separar falhas permanentes na `webhook_dead_letter` mantém o conjunto ativo da `webhook_outbox` limpo e focado em entregas em andamento.
- **Governança e auditabilidade:** O replay exige perfil `ADMIN` e gera log auditável de quem reprocessou o evento.

### Negativas e Trade-offs
- **Intervenção operacional necessária para DLQ:** Eventos que excederem ~15 horas de falha exigem ação manual de um administrador para reprocessamento (não há alerta automático por e-mail nesta fase, conforme `[09:37] Larissa`).
- **Complexidade adicional de schema:** Requer manter mais uma tabela (`webhook_dead_letter`) e transições transacionais entre outbox e DLQ.
