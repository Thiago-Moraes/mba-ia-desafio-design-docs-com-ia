# RFC: [Título curto e descritivo da proposta]

- **Autor:** [Seu Nome]
- **Status:** [Draft | Em Revisão | Aprovado | Implementado | Substituído]
- **Data:** [YYYY-MM-DD]
- **Revisores:** [Participantes da reunião — ex: Tech Lead, PM, Engenheiros, Segurança]

> **Diretriz de escopo:** Este RFC é conciso (2 a 4 páginas) e opera em nível de arquitetura ("o que propomos e por quê"). Não duplicar o detalhamento de implementação (endpoints, payloads, schemas detalhados), que pertence ao FDD.

---

## 1. Resumo executivo (TL;DR)

[2 a 4 frases resumindo o problema, a abordagem técnica proposta e o resultado esperado.]

---

## 2. Contexto e problema

- **Estado atual:** [Como o sistema opera hoje e qual lacuna existe.]
- **Problema a resolver:** [Qual necessidade técnica/de negócio motiva esta proposta.]
- **Restrições conhecidas:** [Restrições de infraestrutura, stack, time ou prazo levantadas na reunião.]

---

## 3. Proposta técnica

### Visão geral da solução
[Descrição de alto nível da arquitetura proposta: componentes principais, responsabilidades e como se encaixam no sistema atual, sem descer ao nível de detalhe do FDD.]

### Fluxo macro
- [Passo 1 do fluxo arquitetural]
- [Passo 2 do fluxo arquitetural]
- [Passo 3 do fluxo arquitetural]

### Principais propriedades arquiteturais
- **Confiabilidade / Entrega:** [ex: modelo de garantia de entrega]
- **Segurança:** [ex: mecanismo de autenticação/assinatura]
- **Desacoplamento / Execução:** [ex: processamento assíncrono vs. síncrono]

---

## 4. Alternativas consideradas

> Listar pelo menos 2 alternativas reais discutidas e descartadas na reunião, cada uma com o trade-off que motivou o descarte.

### Alternativa 1: [Nome da alternativa descartada]
- **Descrição:** [Resumo da abordagem considerada.]
- **Motivo do descarte / Trade-off:** [Por que foi rejeitada frente à proposta escolhida.]

### Alternativa 2: [Nome da alternativa descartada]
- **Descrição:** [Resumo da abordagem considerada.]
- **Motivo do descarte / Trade-off:** [Por que foi rejeitada frente à proposta escolhida.]

### Síntese de trade-offs da abordagem escolhida
- **Prós:** [Principais ganhos da solução proposta.]
- **Contras:** [Limitações ou custos aceitos conscientemente.]

---

## 5. Questões em aberto

> Listar pelo menos 2 pontos levantados na reunião que não foram decididos ou foram adiados.

1. **[Questão em aberto 1]:** [Contexto da dúvida ou decisão pendente e quem precisa opinar/decidir.]
2. **[Questão em aberto 2]:** [Contexto da dúvida ou decisão pendente e quem precisa opinar/decidir.]

---

## 6. Impacto e riscos

### Impacto no sistema existente
- **Aplicação / Banco de dados:** [Impacto em módulos existentes, transações, carga no banco.]
- **Operação / Infraestrutura:** [Novos processos, monitoramento ou rotinas operacionais.]

### Riscos e mitigação

| Risco | Impacto | Mitigação |
| --- | --- | --- |
| [Risco 1] | [Alto / Médio / Baixo] | [Como mitigar] |
| [Risco 2] | [Alto / Médio / Baixo] | [Como mitigar] |

---

## 7. Decisões relacionadas

> Referenciar com link pelo menos 2 ADRs do pacote.

- [ADR-001 — Título da decisão](adrs/ADR-001-titulo-em-kebab-case.md): [Resumo de 1 linha da decisão.]
- [ADR-002 — Título da decisão](adrs/ADR-002-titulo-em-kebab-case.md): [Resumo de 1 linha da decisão.]
- [ADR-003 — Título da decisão](adrs/ADR-003-titulo-em-kebab-case.md): [Resumo de 1 linha da decisão.]
