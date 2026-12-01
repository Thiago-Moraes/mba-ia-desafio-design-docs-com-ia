# PRD: [produto] — [feature]

- **Versão:** [versao]
- **Data:** [YYYY-MM-DD]
- **Responsável:** [responsavel_prd]

---

## 1. Resumo e contexto da feature

[Resumo executivo da feature, seu papel no produto e o contexto geral de onde será implantada.]

---

## 2. Problema e motivação

### Problemas priorizados
- [Problema 1 — impacto e prioridade]
- [Problema 2 — impacto e prioridade]

### Motivação
- [Por que resolver este problema agora e qual o valor de negócio esperado.]

---

## 3. Público-alvo e cenários de uso

### Público-alvo
- [Público-alvo 1]
- [Público-alvo 2]

### Cenários de uso chave
- [Cenário de uso 1]
- [Cenário de uso 2]

### Onde essa feature será implantada
- [Contexto de implantação no sistema/produto existente]

---

## 4. Objetivos e métricas de sucesso

> Incluir pelo menos 1 objetivo com métrica e meta quantitativa.

| Objetivo | Métrica | Meta |
| --- | --- | --- |
| [Objetivo 1] | [Métrica 1] | [Meta quantitativa 1] |
| [Objetivo 2] | [Métrica 2] | [Meta quantitativa 2] |

---

## 5. Escopo

### Incluso
- [Item incluso 1]
- [Item incluso 2]

### Fora de escopo
> Listar explicitamente pelo menos 2 itens descartados ou adiados durante a reunião, indicando o motivo.

- [Item fora de escopo 1 — descartado/adiado na reunião]
- [Item fora de escopo 2 — descartado/adiado na reunião]

---

## 6. Requisitos funcionais

> Identificar no mínimo 8 requisitos funcionais rastreáveis à transcrição ou ao código (IDs sugeridos: `PRD-FR-01`, `PRD-FR-02`, ...).

### [PRD-FR-01] [Nome do requisito]
[Descrição objetiva do requisito.]

- **Prioridade:** [Alta | Média | Baixa]
- **Origem:** [ex: TRANSCRICAO [hh:mm] Nome ou CODIGO caminho/do/arquivo]

**Fluxo principal**
- [Passo 1]
- [Passo 2]

**Fluxos alternativos e exceções**
- [Variação / exceção 1]

**Erros previstos**
- [Erro previsto 1]

---

### [PRD-FR-02] [Nome do requisito]
[Descrição objetiva do requisito.]

- **Prioridade:** [Alta | Média | Baixa]
- **Origem:** [ex: TRANSCRICAO [hh:mm] Nome]

**Fluxo principal**
- [Passo 1]
- [Passo 2]

**Fluxos alternativos e exceções**
- [Variação / exceção 1]

**Erros previstos**
- [Erro previsto 1]

---

## 7. Requisitos não funcionais

> Utilizar IDs rastreáveis (ex: `PRD-NFR-01`, `PRD-NFR-02`, ...).

- **Performance:** [ex: PRD-NFR-01 — latência ou impacto máximo aceitável]
- **Disponibilidade:** [ex: PRD-NFR-02 — SLA ou tolerância a indisponibilidade de destinos]
- **Segurança e autorização:** [ex: PRD-NFR-03 — autenticação, assinatura, permissões]
- **Observabilidade:** [ex: PRD-NFR-04 — logs, métricas e rastreabilidade]
- **Confiabilidade e integridade de dados:** [ex: PRD-NFR-05 — garantia de entrega, atomicidade]
- **Compatibilidade e portabilidade:** [ex: PRD-NFR-06 — padrões de API e compatibilidade com o sistema atual]
- **Compliance / Auditoria:** [ex: PRD-NFR-07 — histórico e trilha de auditoria]

---

## 8. Decisões e trade-offs principais

> Manter em nível de produto/negócio. Detalhamento arquitetural fica no RFC e nos ADRs.

### Decisão: [Decisão 1]
- **Justificativa:** [Por que essa decisão foi tomada]
- **Trade-off:** [Custo ou limitação associada]
- **Referência:** [Link para ADR correspondente, se aplicável]

### Decisão: [Decisão 2]
- **Justificativa:** [Por que essa decisão foi tomada]
- **Trade-off:** [Custo ou limitação associada]
- **Referência:** [Link para ADR correspondente, se aplicável]

---

## 9. Dependências

### [Tipo da dependência]: [Título 1]
- [Descrição da dependência, incluindo quem/o que precisa entregar e por quê.]

### [Tipo da dependência]: [Título 2]
- [Descrição da dependência.]

---

## 10. Riscos e mitigação

> Incluir pelo menos 2 riscos com probabilidade, impacto e mitigação.

### [Risco 1 resumido em uma frase]
- **Probabilidade:** [Baixa | Média | Alta]
- **Impacto:** [Baixo | Médio | Alto — descrição do impacto esperado]
- **Mitigação:**
  - [Ação de mitigação 1]
  - [Ação de mitigação 2]
- **Plano de contingência:** [Plano B caso ocorra]

### [Risco 2 resumido em uma frase]
- **Probabilidade:** [Baixa | Média | Alta]
- **Impacto:** [Baixo | Médio | Alto — descrição do impacto esperado]
- **Mitigação:**
  - [Ação de mitigação 1]
- **Plano de contingência:** [Plano B caso ocorra]

---

## 11. Critérios de aceitação

Checklist objetivo que define quando a feature está pronta do ponto de vista de produto:

- [ ] [Critério de aceitação 1]
- [ ] [Critério de aceitação 2]
- [ ] [Critério de aceitação 3]

---

## 12. Estratégia de testes e validação

### Tipos de teste obrigatórios
- [Tipo de teste 1 — ex: testes unitários para regras críticas]
- [Tipo de teste 2 — ex: testes de integração para o fluxo principal]
- [Tipo de teste 3 — ex: testes de segurança/autorização]

### Estratégia de validação
- [Como a entrega será validada antes e após o rollout.]
