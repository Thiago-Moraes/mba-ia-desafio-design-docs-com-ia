# FDD: [Nome da feature]

- **Versão:** [versão]
- **Data:** [YYYY-MM-DD]
- **Responsável:** [responsável técnico]
- **Documentos relacionados:** [PRD](PRD.md) | [RFC](RFC.md) | [ADRs](adrs/)

---

## 1. Contexto e motivação técnica

[Explicar o problema técnico, o encaixe na arquitetura atual, atores envolvidos e fronteiras do módulo.]

---

## 2. Objetivos técnicos

- [Objetivo técnico 1 com medida ou invariante verificável]
- [Objetivo técnico 2 com medida ou invariante verificável]

---

## 3. Escopo e exclusões

### Incluído
- [Item incluído 1]
- [Item incluído 2]

### Excluído
- [Item excluído 1]
- [Item excluído 2]

---

## 4. Fluxos detalhados e diagramas

> Detalhar todos os fluxos críticos da feature: criação do evento na outbox, processamento pelo worker, retry e DLQ.

### Fluxo 1: Criação do evento na outbox
- [Passo 1]
- [Passo 2]

### Fluxo 2: Processamento pelo worker
- [Passo 1]
- [Passo 2]

### Fluxo 3: Retry com backoff
- [Passo 1]
- [Passo 2]

### Fluxo 4: Encaminhamento e tratamento em DLQ
- [Passo 1]
- [Passo 2]

### Fluxos alternativos e exceções
- [Variação / exceção 1]
- [Variação / exceção 2]

### Diagramas (opcional)
```mermaid
sequenceDiagram
    participant A as Componente A
    participant B as Componente B
    A->>B: Ação
```

---

## 5. Contratos públicos

> Incluir pelo menos 4 endpoints HTTP com payload de exemplo (request e response), headers, status codes e semântica.

### [Endpoint 1 — Nome]
- **Método e Rota:** `[POST|GET|PATCH|DELETE] /caminho/do/endpoint`
- **Autenticação / Permissão:** [ex: JWT Bearer, role]
- **Headers:**
  - `Header-Exemplo`: [significado]
- **Status codes e semântica:**
  - `200` / `201`: [significado]
  - `400`: [significado]
  - `401` / `403`: [significado]
  - `404` / `409`: [significado]

**Exemplo de requisição**
```json
{}
```

**Exemplo de resposta (sucesso)**
```json
{}
```

**Exemplo de resposta (erro)**
```json
{
  "code": "WEBHOOK_EXEMPLO",
  "message": "Descrição do erro"
}
```

---

### [Endpoint 2 — Nome]
- **Método e Rota:** `[MÉTODO] /caminho/do/endpoint`
- **Autenticação / Permissão:** [regra]
- **Headers:**
  - `Header-Exemplo`: [significado]
- **Status codes e semântica:**
  - `200`: [significado]

**Exemplo de requisição**
```json
{}
```

**Exemplo de resposta**
```json
{}
```

---

*(Repetir para os demais endpoints — mínimo de 4 endpoints HTTP + formato do payload/headers enviados no disparo de webhook, se aplicável.)*

---

## 6. Matriz de erros previstos

> Utilizar códigos no padrão `WEBHOOK_*`.

| Código | HTTP Status | Cenário / Causa | Comportamento / Mensagem |
| --- | --- | --- | --- |
| `WEBHOOK_EXEMPLO_1` | `400` | [Causa do erro] | [Ação ou mensagem retornada] |
| `WEBHOOK_EXEMPLO_2` | `404` | [Causa do erro] | [Ação ou mensagem retornada] |
| `WEBHOOK_EXEMPLO_3` | `409` | [Causa do erro] | [Ação ou mensagem retornada] |

---

## 7. Estratégias de resiliência

- **Timeouts:** [Timeout de conexão/leitura por requisição externa e comportamento ao estourar.]
- **Retries:** [Número máximo de tentativas e quais status/erros são elegíveis ou não para retry.]
- **Backoff:** [Estratégia de intervalo entre tentativas — ex: exponencial, valores exatos.]
- **Fallback / DLQ:** [Destino de eventos após esgotamento de tentativas e como reprocessar/inspecionar.]
- **Idempotência:** [Como duplicatas são tratadas pelo emissor e sinalizadas ao consumidor.]

---

## 8. Observabilidade

> Citar explicitamente métricas, logs e tracing.

### Métricas
- [Métrica 1 — nome, tipo (counter/histogram/gauge) e labels]
- [Métrica 2 — nome, tipo e labels]

### Logs
- [Formato estruturado, níveis de log e campos obrigatórios — ex: `eventId`, `orderId`, `endpointId`, `attempt`, `statusCode`, sem expor secrets.]

### Tracing
- [Propagação de contexto/correlation ID entre API, registro na outbox, worker e chamada HTTP externa.]

---

## 9. Dependências e compatibilidade

- **Dependências técnicas:** [Bibliotecas nativas/existentes, banco de dados, variáveis de ambiente.]
- **Alterações de schema / migrações:** [Novas tabelas, índices e estratégia de migração sem downtime.]
- **Compatibilidade:** [Garantia de retrocompatibilidade com fluxos e contratos existentes do OMS.]

---

## 10. Integração com o sistema existente

> **Seção obrigatória do desafio:** nomear pelo menos 4 caminhos de arquivo reais do código base e descrever exatamente como o módulo de webhooks se integrará com cada um.

| Arquivo existente no código base | Papel atual | Como o módulo de webhooks se integra |
| --- | --- | --- |
| `src/.../arquivo-1.ts` | [O que faz hoje] | [Ponto exato de extensão/reuso] |
| `src/.../arquivo-2.ts` | [O que faz hoje] | [Ponto exato de extensão/reuso] |
| `src/.../arquivo-3.ts` | [O que faz hoje] | [Ponto exato de extensão/reuso] |
| `src/.../arquivo-4.ts` | [O que faz hoje] | [Ponto exato de extensão/reuso] |

---

## 11. Critérios de aceite técnicos

- [ ] [Critério técnico verificável 1]
- [ ] [Critério técnico verificável 2]
- [ ] [Critério técnico verificável 3]

---

## 12. Riscos e mitigação

| Risco técnico | Probabilidade | Impacto | Mitigação |
| --- | --- | --- | --- |
| [Risco 1] | [Baixa / Média / Alta] | [Baixo / Médio / Alto] | [Ação de mitigação] |
| [Risco 2] | [Baixa / Média / Alta] | [Baixo / Médio / Alto] | [Ação de mitigação] |
