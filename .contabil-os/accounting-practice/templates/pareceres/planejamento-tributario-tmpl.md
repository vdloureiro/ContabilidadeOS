# RELATÓRIO DE PLANEJAMENTO TRIBUTÁRIO

**Cliente:** {{RAZAO_SOCIAL}}
**CNPJ:** {{CNPJ}}
**Data de Elaboração:** {{DATA_ELABORACAO}}
**Exercício de Referência:** {{EXERCICIO_REFERENCIA}}
**Exercício de Projeção:** {{EXERCICIO_PROJECAO}}

---

## 1. Dados do Contribuinte

| Campo | Valor |
|-------|-------|
| Razão Social | {{RAZAO_SOCIAL}} |
| CNPJ | {{CNPJ}} |
| CNAE Principal | {{CNAE}} — {{DESCRICAO_CNAE}} |
| Regime Tributário Atual | {{REGIME_ATUAL}} |
| UF / Município | {{UF}} / {{MUNICIPIO}} |
| N° de Empregados | {{QTD_EMPREGADOS}} |
| Folha de Pagamento Anual | R$ {{FOLHA_ANUAL}} |
| Faturamento Últimos 12 Meses | R$ {{FATURAMENTO_12M}} |
| Faturamento Projetado (próx. exercício) | R$ {{FATURAMENTO_PROJETADO}} |

---

## 2. Simulação — Simples Nacional

### 2.1 Enquadramento

| Campo | Valor |
|-------|-------|
| Anexo | {{ANEXO_SIMPLES}} |
| Faixa (RBT12) | {{FAIXA_SIMPLES}} |
| Alíquota Nominal | {{ALIQ_NOMINAL_SN}}% |
| Parcela a Deduzir | R$ {{PARCELA_DEDUZIR_SN}} |
| Alíquota Efetiva | {{ALIQ_EFETIVA_SN}}% |
| Fator R (Anexos III e V) | {{FATOR_R}} |

### 2.2 Apuração Anual Projetada

| Mês | Receita Bruta (R$) | RBT12 (R$) | Alíq. Efetiva | DAS (R$) |
|-----|-------------------|-----------|---------------|----------|
| {{MES}} | {{RB_MES_SN}} | {{RBT12_MES}} | {{ALIQ_MES_SN}}% | {{DAS_MES}} |
| **Total** | **{{RB_TOTAL_SN}}** | — | — | **{{DAS_TOTAL}}** |

**Carga Tributária Total Simples Nacional:** R$ {{CARGA_SN}} ({{PERC_CARGA_SN}}% sobre faturamento)

### 2.3 Restrições Identificadas
{{RESTRICOES_SIMPLES}}

---

## 3. Simulação — Lucro Presumido

### 3.1 IRPJ

| Trimestre | Receita (R$) | Presunção | Base (R$) | IRPJ 15% | Adicional 10% | Total IRPJ (R$) |
|-----------|-------------|-----------|-----------|----------|---------------|-----------------|
| {{TRIM}} | {{RB_TRIM_LP}} | {{PRESUNCAO_IRPJ}}% | {{BC_IRPJ_TRIM}} | {{IRPJ_15_TRIM}} | {{IRPJ_10_TRIM}} | {{IRPJ_TOTAL_TRIM}} |
| **Anual** | **{{RB_ANUAL_LP}}** | — | — | — | — | **{{IRPJ_ANUAL_LP}}** |

### 3.2 CSLL

| Trimestre | Receita (R$) | Presunção | Base (R$) | CSLL 9% (R$) |
|-----------|-------------|-----------|-----------|-------------|
| {{TRIM}} | {{RB_TRIM_LP}} | {{PRESUNCAO_CSLL}}% | {{BC_CSLL_TRIM}} | {{CSLL_TRIM}} |
| **Anual** | **{{RB_ANUAL_LP}}** | — | — | **{{CSLL_ANUAL_LP}}** |

### 3.3 PIS e COFINS (Cumulativo)

| Tributo | Base Anual (R$) | Alíquota | Valor Anual (R$) |
|---------|----------------|----------|-----------------|
| PIS | {{BASE_PIS_LP}} | 0,65% | {{PIS_ANUAL_LP}} |
| COFINS | {{BASE_COFINS_LP}} | 3,00% | {{COFINS_ANUAL_LP}} |

### 3.4 ISS / ICMS

| Tributo | Base Anual (R$) | Alíquota | Valor Anual (R$) |
|---------|----------------|----------|-----------------|
| ISS | {{BASE_ISS_LP}} | {{ALIQ_ISS}}% | {{ISS_ANUAL_LP}} |
| ICMS | {{BASE_ICMS_LP}} | {{ALIQ_ICMS}}% | {{ICMS_ANUAL_LP}} |

### 3.5 INSS sobre Folha

| Descrição | Valor Anual (R$) |
|-----------|-----------------|
| INSS Patronal (20%) | {{INSS_PAT_LP}} |
| RAT Ajustado | {{RAT_LP}} |
| Terceiros | {{TERCEIROS_LP}} |
| **Total** | **{{INSS_TOTAL_LP}}** |

**Carga Tributária Total Lucro Presumido:** R$ {{CARGA_LP}} ({{PERC_CARGA_LP}}% sobre faturamento)

---

## 4. Simulação — Lucro Real

### 4.1 Apuração do Lucro Real

| Descrição | Valor Anual (R$) |
|-----------|-----------------|
| Receita Bruta | {{RB_LR}} |
| (-) Custos e Despesas Dedutíveis | {{CUSTOS_DESP_LR}} |
| Lucro Contábil | {{LUCRO_CONTABIL_LR}} |
| (+) Adições | {{ADICOES_LR}} |
| (-) Exclusões | {{EXCLUSOES_LR}} |
| (-) Compensação Prejuízo Fiscal (30%) | {{COMP_PREJUIZO_LR}} |
| **Lucro Real** | **{{LUCRO_REAL_LR}}** |

### 4.2 IRPJ e CSLL

| Tributo | Base (R$) | Alíquota | Adicional | Total (R$) |
|---------|-----------|----------|-----------|-----------|
| IRPJ | {{BC_IRPJ_LR}} | 15% | 10% s/ excedente R$ 240.000 | {{IRPJ_TOTAL_LR}} |
| CSLL | {{BC_CSLL_LR}} | 9% | — | {{CSLL_TOTAL_LR}} |

### 4.3 PIS e COFINS (Não Cumulativo)

| Tributo | Débito Anual (R$) | Créditos Anual (R$) | Saldo a Pagar (R$) |
|---------|-------------------|--------------------|--------------------|
| PIS (1,65%) | {{PIS_DEB_LR}} | {{PIS_CRED_LR}} | {{PIS_SALDO_LR}} |
| COFINS (7,6%) | {{COFINS_DEB_LR}} | {{COFINS_CRED_LR}} | {{COFINS_SALDO_LR}} |

### 4.4 ISS / ICMS e INSS
(mesma estrutura do Lucro Presumido — valores mantidos iguais se não houver alteração de operação)

| Tributo | Valor Anual (R$) |
|---------|-----------------|
| ISS | {{ISS_ANUAL_LR}} |
| ICMS (líquido) | {{ICMS_ANUAL_LR}} |
| INSS Total Patronal | {{INSS_TOTAL_LR}} |

**Carga Tributária Total Lucro Real:** R$ {{CARGA_LR}} ({{PERC_CARGA_LR}}% sobre faturamento)

---

## 5. Quadro Comparativo

| Tributo | Simples Nacional (R$) | Lucro Presumido (R$) | Lucro Real (R$) |
|---------|----------------------|---------------------|----------------|
| IRPJ | (incluso no DAS) | {{IRPJ_ANUAL_LP}} | {{IRPJ_TOTAL_LR}} |
| CSLL | (incluso no DAS) | {{CSLL_ANUAL_LP}} | {{CSLL_TOTAL_LR}} |
| PIS | (incluso no DAS) | {{PIS_ANUAL_LP}} | {{PIS_SALDO_LR}} |
| COFINS | (incluso no DAS) | {{COFINS_ANUAL_LP}} | {{COFINS_SALDO_LR}} |
| ISS/ICMS | (incluso no DAS) | {{ISS_ICMS_LP}} | {{ISS_ICMS_LR}} |
| INSS Patronal | (incluso no DAS*) | {{INSS_TOTAL_LP}} | {{INSS_TOTAL_LR}} |
| DAS | {{DAS_TOTAL}} | — | — |
| **TOTAL** | **{{CARGA_SN}}** | **{{CARGA_LP}}** | **{{CARGA_LR}}** |
| **% s/ Faturamento** | **{{PERC_CARGA_SN}}%** | **{{PERC_CARGA_LP}}%** | **{{PERC_CARGA_LR}}%** |

*Nota: No Simples Nacional, a CPP (Contribuição Patronal Previdenciária) está inclusa no DAS para a maioria dos anexos, exceto quando há desoneração.

---

## 6. Recomendação

### Regime Recomendado: **{{REGIME_RECOMENDADO}}**

**Justificativa:**
{{JUSTIFICATIVA_RECOMENDACAO}}

### Economia Projetada

| Comparação | Economia Anual (R$) | Economia (%) |
|-----------|---------------------|-------------|
| vs. {{REGIME_1}} | {{ECONOMIA_VS_1}} | {{PERC_ECONOMIA_1}}% |
| vs. {{REGIME_2}} | {{ECONOMIA_VS_2}} | {{PERC_ECONOMIA_2}}% |

---

## 7. Ressalvas e Premissas

{{RESSALVAS_PREMISSAS}}

---

## 8. Plano de Ação (se mudança de regime)

| Ação | Responsável | Prazo | Status |
|------|-----------|-------|--------|
| {{ACAO}} | {{RESPONSAVEL}} | {{PRAZO}} | {{STATUS}} |

**Prazo para opção:** O pedido de opção pelo regime tributário deve ser feito até o último dia útil de **janeiro** do ano-calendário.

---

**Elaborado por:** {{CONTADOR_NOME}} — CRC {{CRC}}
**Revisado por:** {{REVISOR_NOME}} — CRC {{REVISOR_CRC}}
