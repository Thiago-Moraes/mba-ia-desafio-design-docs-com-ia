# ADR-004: Autenticação HMAC-SHA256 com Secret por Endpoint e Rotação com Grace Period de 24h

## Status
Aceito

## Contexto
O sistema enviará eventos contendo dados de pedidos (ID, número, status, valor total) para URLs externas pertencentes aos clientes B2B. O receptor precisa verificar de forma criptográfica que a requisição originou-se legitimamente do OMS e que o payload não foi adulterado em trânsito (`[09:19] Sofia`). Além disso, já houve histórico de cliente vazando credencial em logs de aplicação, o que exige mecanismo seguro de rotação sem causar downtime na integração (`[09:21]–[09:22] Sofia`, `[09:22] Diego`).

## Decisão
1. **Assinatura HMAC-SHA256:** Assinar o corpo bruto (*raw body*) do payload JSON com `HMAC-SHA256` (usando módulo nativo `node:crypto`) e enviar o resultado no header `X-Signature` (junto aos headers `X-Timestamp` e `X-Webhook-Id` para proteção contra replay e identificação do cadastro) (`[09:20] Sofia`, `[09:44] Diego`, `[09:44] Sofia`).
2. **Secret única por endpoint:** Cada webhook cadastrado recebe uma secret própria gerada pelo servidor no momento da criação e retornada apenas nessa resposta (`[09:21] Sofia`, `[09:31] Marcos`).
3. **Rotação de secret com grace period de 24 horas:** Disponibilizar endpoint de rotação de secret; ao rotacionar, uma nova secret é gerada e a secret anterior permanece válida em paralelo por **24 horas** para permitir migração sem quebra do lado do cliente. Após 24 horas, a secret antiga expira definitivamente (`[09:21]–[09:22] Sofia`).
4. **TLS obrigatório (`https://`):** Apenas URLs HTTPS são aceitas no cadastro e edição de webhooks (validação via Zod); URLs HTTP são rejeitadas (`[09:23] Sofia`).
5. **Proteção contra vazamento em logs:** Garantir que secrets de webhook e headers de assinatura não sejam expostos nos logs estruturados do Pino (`src/shared/logger/index.ts`).

## Alternativas Consideradas

### 1. Secret global única para toda a plataforma
- **Descrição:** Usar uma única chave HMAC compartilhada entre todos os clientes do OMS.
- **Motivo do descarte:** O vazamento da chave por um único cliente comprometeria a autenticidade dos webhooks de todos os demais clientes (`[09:21] Sofia`).

### 2. Rotação imediata sem período de transição (grace period)
- **Descrição:** Substituir a secret imediatamente no banco, invalidando a anterior no mesmo segundo.
- **Motivo do descarte:** Causaria janela de falha na validação de assinaturas até o cliente atualizar seus sistemas; o grace period de 24h garante migração sem quebra (`[09:21] Sofia`).

## Consequências

### Positivas
- **Autenticidade e integridade:** O cliente valida tanto a origem quanto a integridade do corpo JSON usando bibliotecas padrão de HMAC-SHA256.
- **Raio de impacto reduzido:** Vazamento de uma secret afeta apenas aquele endpoint específico.
- **Rotação sem indisponibilidade:** O grace period de 24h permite atualização coordenada das credenciais pelo cliente.

### Negativas e Trade-offs
- **Gerenciamento de duas secrets durante a janela de 24h:** O modelo de dados precisa armazenar secret atual, secret anterior e timestamp de expiração, e o envio/validação durante o grace period precisa suportar a transição (detalhado no FDD).
- **Responsabilidade de armazenamento seguro:** O servidor precisa armazenar as secrets de forma recuperável para assinar os envios (diferente de senhas com hash irreversível como `bcrypt`), exigindo cuidado estrito com redaction de logs e controle de acesso ao banco.
