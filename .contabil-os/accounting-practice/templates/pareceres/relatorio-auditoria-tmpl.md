# RELATÓRIO DE AUDITORIA INTERNA

**N°:** {{NUMERO_RELATORIO}}
**Cliente:** {{RAZAO_SOCIAL}}
**CNPJ:** {{CNPJ}}
**Período Auditado:** {{PERIODO_INICIO}} a {{PERIODO_FIM}}
**Data do Relatório:** {{DATA_RELATORIO}}

---

## 1. Escopo da Auditoria

### 1.1 Objetivo
{{OBJETIVO_AUDITORIA}}

### 1.2 Áreas Auditadas

| Área | Incluída | Observação |
|------|----------|------------|
| Escrituração Contábil | {{INC_CONTABIL}} | {{OBS_CONTABIL}} |
| Fiscal / Tributária | {{INC_FISCAL}} | {{OBS_FISCAL}} |
| Folha de Pagamento / Trabalhista | {{INC_FOLHA}} | {{OBS_FOLHA}} |
| Controles Internos | {{INC_CONTROLES}} | {{OBS_CONTROLES}} |
| Patrimônio / Imobilizado | {{INC_PATRIMONIO}} | {{OBS_PATRIMONIO}} |
| Estoques | {{INC_ESTOQUES}} | {{OBS_ESTOQUES}} |
| Contas a Receber / Pagar | {{INC_CONTAS}} | {{OBS_CONTAS}} |

### 1.3 Limitações
{{LIMITACOES}}

---

## 2. Metodologia

### 2.1 Normas Aplicáveis
- NBC TA (Normas de Auditoria) — quando aplicável
- NBC TI 01 — Auditoria Interna
- NBC PI 01 — Normas Profissionais do Auditor Interno
- {{NORMAS_ADICIONAIS}}

### 2.2 Procedimentos Realizados

| Procedimento | Área | Amostra | Observação |
|-------------|------|---------|------------|
| Conferência de lançamentos contábeis | Contábil | {{AMOSTRA_LANC}} | {{OBS_LANC}} |
| Conciliação bancária | Contábil | {{AMOSTRA_CONC}} | {{OBS_CONC}} |
| Teste de compliance tributário | Fiscal | {{AMOSTRA_FISC}} | {{OBS_FISC}} |
| Conferência de cálculos da folha | Trabalhista | {{AMOSTRA_FOLHA}} | {{OBS_FOLHA_AUD}} |
| Teste de controles internos | Controles | {{AMOSTRA_CTRL}} | {{OBS_CTRL}} |
| Inventário físico (amostragem) | Patrimônio | {{AMOSTRA_INV}} | {{OBS_INV}} |
| Circularização de saldos | Contas | {{AMOSTRA_CIRC}} | {{OBS_CIRC}} |

### 2.3 Materialidade

| Parâmetro | Valor |
|-----------|-------|
| Materialidade Global | R$ {{MATERIALIDADE_GLOBAL}} |
| Materialidade de Execução | R$ {{MATERIALIDADE_EXECUCAO}} |
| Critério Utilizado | {{CRITERIO_MATERIALIDADE}} |

---

## 3. Achados da Auditoria

### Classificação de Risco

| Nível | Cor | Descrição |
|-------|-----|-----------|
| CRÍTICO | Vermelho | Impacto financeiro/legal significativo — ação imediata |
| ALTO | Laranja | Risco relevante — ação em até 30 dias |
| MÉDIO | Amarelo | Risco moderado — ação em até 90 dias |
| BAIXO | Verde | Melhoria recomendada — ação planejada |

---

### 3.1 Área Contábil

#### Achado C-{{NUM_ACHADO}}: {{TITULO_ACHADO_CONTABIL}}

| Campo | Detalhe |
|-------|---------|
| **Risco** | {{RISCO_CONTABIL}} |
| **Descrição** | {{DESC_ACHADO_CONTABIL}} |
| **Evidência** | {{EVIDENCIA_CONTABIL}} |
| **Impacto** | {{IMPACTO_CONTABIL}} |
| **Norma Violada** | {{NORMA_VIOLADA_CONTABIL}} |
| **Recomendação** | {{RECOMENDACAO_CONTABIL}} |
| **Resposta da Gestão** | {{RESPOSTA_GESTAO_CONTABIL}} |

---

### 3.2 Área Fiscal / Tributária

#### Achado F-{{NUM_ACHADO}}: {{TITULO_ACHADO_FISCAL}}

| Campo | Detalhe |
|-------|---------|
| **Risco** | {{RISCO_FISCAL}} |
| **Descrição** | {{DESC_ACHADO_FISCAL}} |
| **Evidência** | {{EVIDENCIA_FISCAL}} |
| **Impacto Financeiro** | R$ {{IMPACTO_FINANCEIRO_FISCAL}} |
| **Norma/Legislação** | {{NORMA_VIOLADA_FISCAL}} |
| **Recomendação** | {{RECOMENDACAO_FISCAL}} |
| **Resposta da Gestão** | {{RESPOSTA_GESTAO_FISCAL}} |

---

### 3.3 Área Trabalhista / Folha

#### Achado T-{{NUM_ACHADO}}: {{TITULO_ACHADO_TRAB}}

| Campo | Detalhe |
|-------|---------|
| **Risco** | {{RISCO_TRAB}} |
| **Descrição** | {{DESC_ACHADO_TRAB}} |
| **Evidência** | {{EVIDENCIA_TRAB}} |
| **Impacto** | {{IMPACTO_TRAB}} |
| **Norma/Legislação** | {{NORMA_VIOLADA_TRAB}} |
| **Recomendação** | {{RECOMENDACAO_TRAB}} |
| **Resposta da Gestão** | {{RESPOSTA_GESTAO_TRAB}} |

---

### 3.4 Controles Internos

#### Achado I-{{NUM_ACHADO}}: {{TITULO_ACHADO_CTRL}}

| Campo | Detalhe |
|-------|---------|
| **Risco** | {{RISCO_CTRL}} |
| **Descrição** | {{DESC_ACHADO_CTRL}} |
| **Evidência** | {{EVIDENCIA_CTRL}} |
| **Impacto** | {{IMPACTO_CTRL}} |
| **Recomendação** | {{RECOMENDACAO_CTRL}} |
| **Resposta da Gestão** | {{RESPOSTA_GESTAO_CTRL}} |

---

## 4. Resumo dos Achados

| # | Achado | Área | Risco | Impacto Estimado (R$) | Prazo |
|---|--------|------|-------|----------------------|-------|
| {{NUM}} | {{TITULO}} | {{AREA}} | {{RISCO}} | {{IMPACTO_RS}} | {{PRAZO}} |

### Estatísticas

| Nível de Risco | Quantidade |
|----------------|-----------|
| Crítico | {{QTD_CRITICO}} |
| Alto | {{QTD_ALTO}} |
| Médio | {{QTD_MEDIO}} |
| Baixo | {{QTD_BAIXO}} |
| **Total** | **{{QTD_TOTAL}}** |

---

## 5. Recomendações Prioritárias

{{RECOMENDACOES_PRIORITARIAS}}

---

## 6. Plano de Ação

| # | Ação | Responsável | Prazo | Prioridade | Status |
|---|------|-----------|-------|-----------|--------|
| {{NUM_ACAO}} | {{DESCRICAO_ACAO}} | {{RESPONSAVEL_ACAO}} | {{PRAZO_ACAO}} | {{PRIORIDADE_ACAO}} | {{STATUS_ACAO}} |

---

## 7. Conclusão

{{CONCLUSAO_AUDITORIA}}

---

## 8. Acompanhamento

Próxima auditoria programada: **{{DATA_PROXIMA_AUDITORIA}}**
Follow-up dos achados: **{{DATA_FOLLOWUP}}**

---

___________________________
**{{AUDITOR_NOME}}**
Auditor Responsável — CRC {{AUDITOR_CRC}}
{{ESCRITORIO_RAZAO_SOCIAL}}

___________________________
**{{REVISOR_NOME}}**
Revisor — CRC {{REVISOR_CRC}}
