# ADR-006: Reuso Integral dos Padrões e Infraestrutura Existentes do Projeto

## Status
Aceito

## Contexto
O repositório base do OMS (`order-management-api`) já possui arquitetura modular bem estabelecida em Node.js >=20 + TypeScript + Express + Prisma + MySQL (`package.json`). Cada domínio segue uma estrutura padronizada em `src/modules/<domínio>/` com `controller`, `service`, `repository`, `routes` e `schemas`, além de infraestrutura transversal já implementada:
- Hierarquia de erros `AppError` e erros HTTP/domínio em `src/shared/errors/app-error.ts` e `src/shared/errors/http-errors.ts`
- Middleware centralizado de erros em `src/middlewares/error.middleware.ts`
- Validação declarativa com Zod em `src/middlewares/validate.middleware.ts`
- Autenticação JWT e autorização por papel (`authenticate`, `requireRole`) em `src/middlewares/auth.middleware.ts`
- Logger estruturado Pino em `src/shared/logger/index.ts` e correlação de requisições (`X-Request-Id`) em `src/middlewares/request-logger.middleware.ts`
- Paginação padronizada em `src/shared/http/response.ts`

Introduzir novos frameworks, bibliotecas de log ou convenções divergentes aumentaria a curva cognitiva e a carga de manutenção de um time pequeno (`[09:27]–[09:30] Bruno`, `[09:30] Larissa`).

## Decisão
Adotar **reuso máximo** dos padrões e componentes existentes para a implementação do sistema de webhooks:
1. **Estrutura modular:** Criar `src/modules/webhooks/` seguindo a convenção do repositório (`webhook.controller.ts`, `webhook.service.ts`, `webhook.repository.ts`, `webhook.routes.ts`, `webhook.schemas.ts`, além de `webhook.publisher.ts` e `webhook.worker.ts`) e registrar as rotas em `src/routes/index.ts` e `src/app.ts` sob o prefixo existente `/api/v1` (`[09:27]–[09:28] Bruno`).
2. **Erros padronizados com prefixo `WEBHOOK_`:** Estender `AppError` (`src/shared/errors/app-error.ts`) para erros de domínio de webhooks utilizando códigos no padrão `WEBHOOK_*` (ex.: `WEBHOOK_NOT_FOUND`, `WEBHOOK_INVALID_URL`, `WEBHOOK_PAYLOAD_TOO_LARGE`, `WEBHOOK_DLQ_NOT_FOUND`), deixando o tratamento HTTP a cargo do `src/middlewares/error.middleware.ts` existente (`[09:28] Bruno`, `[09:29] Larissa`).
3. **Logging com Pino:** Reutilizar `src/shared/logger/index.ts` tanto na API quanto no worker (`src/worker.ts`), estendendo `redactPaths` para mascarar secrets e assinaturas de webhook (`[09:29] Bruno`).
4. **Validação, Autenticação e Autorização:** Reutilizar `validate` (`src/middlewares/validate.middleware.ts`) com schemas Zod (incluindo validação de HTTPS na URL), `authenticate` para o CRUD de webhooks e `requireRole('ADMIN')` (`src/middlewares/auth.middleware.ts`) para o endpoint de replay de DLQ (`[09:23] Sofia`, `[09:36] Larissa`).
5. **IDs em UUID e zero novas dependências obrigatórias:** Manter UUID (`@db.Char(36)`) em todas as novas tabelas Prisma (`[09:51] Larissa`) e usar recursos nativos do Node.js >=20 (`fetch` com `AbortSignal.timeout` e `node:crypto`) para disparos HTTP e assinatura HMAC.

## Alternativas Consideradas

### 1. Introduzir novas bibliotecas ou padrões específicos para o módulo de webhooks
- **Descrição:** Adotar bibliotecas de logging, validação ou tratamento de erros diferentes das já utilizadas nos demais módulos da codebase.
- **Motivo do descarte:** Desnecessário diante da infraestrutura já consolidada no projeto (Pino, Zod, `AppError`, `errorMiddleware`, `requireRole` e estrutura em `src/modules/`) e violaria a diretriz de padronização definida na reunião (`[09:27]–[09:30] Bruno`, `[09:30] Larissa`).

## Consequências

### Positivas
- **Consistência da base de código:** Qualquer desenvolvedor do time consegue navegar, testar e manter o módulo de webhooks com a mesma familiaridade dos módulos `orders`, `customers` e `products`.
- **Menor risco de regressão e entrega mais rápida:** Reaproveita middlewares já testados (`errorMiddleware`, `authenticate`, `requireRole`, `validate`, `paginated`) sem duplicar infraestrutura transversal.
- **Envelope HTTP uniforme:** Erros (`{ error: { code, message, details? } }`) e listagens paginadas (`{ data, pagination }`) mantêm o mesmo contrato da API atual.

### Negativas e Trade-offs
- **Acoplamento ao ciclo de deploy do monólito modular:** Embora o worker rode em processo separado (`src/worker.ts`), compartilha o mesmo repositório, build TypeScript e schema Prisma da API.
- **Dependência das limitações da stack atual:** Evoluções futuras de alta escala (ex.: tracing distribuído completo com OpenTelemetry ou métricas Prometheus) precisarão ser adicionadas transversalmente ao projeto, pois ainda não existem na base atual.
