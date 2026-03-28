# SIMULAÇÃO TRIBUTÁRIA: PESSOA FÍSICA vs HOLDING

**Cliente:** {{CLIENTE_NOME}}
**CPF:** {{CLIENTE_CPF}}
**Data da Simulação:** {{DATA_SIMULACAO}}
**Competência Base:** {{COMPETENCIA}}

---

## 1. DADOS BASE DA SIMULAÇÃO

### 1.1 Patrimônio e Renda

| Item | Valor Mensal (R$) | Valor Anual (R$) |
|------|-------------------|-------------------|
| Receita de aluguéis | {{ALUGUEL_MENSAL}} | {{ALUGUEL_ANUAL}} |
| Receita de participações/dividendos | {{DIVIDENDOS_MENSAL}} | {{DIVIDENDOS_ANUAL}} |
| Outras receitas | {{OUTRAS_MENSAL}} | {{OUTRAS_ANUAL}} |
| **Total de receitas** | **{{RECEITA_MENSAL}}** | **{{RECEITA_ANUAL}}** |

### 1.2 Despesas da Atividade (se aplicável)

| Item | Valor Mensal (R$) | Valor Anual (R$) |
|------|-------------------|-------------------|
| IPTU dos imóveis | {{IPTU_MENSAL}} | {{IPTU_ANUAL}} |
| Condomínio (se pago pelo proprietário) | {{CONDOMINIO_MENSAL}} | {{CONDOMINIO_ANUAL}} |
| Manutenção e reparos | {{MANUTENCAO_MENSAL}} | {{MANUTENCAO_ANUAL}} |
| Seguro dos imóveis | {{SEGURO_MENSAL}} | {{SEGURO_ANUAL}} |
| **Total de despesas** | **{{DESPESA_MENSAL}}** | **{{DESPESA_ANUAL}}** |

---

## 2. CENÁRIO A: TRIBUTAÇÃO COMO PESSOA FÍSICA

### 2.1 IR sobre Aluguéis (Carnê-Leão / Tabela Progressiva)

| Base de Cálculo Mensal (R$) | Alíquota | Parcela a Deduzir (R$) | IR Mensal (R$) |
|---------------------------|----------|----------------------|---------------|
| {{BASE_PF}} | {{ALIQUOTA_PF}}% | {{DEDUCAO_PF}} | {{IR_MENSAL_PF}} |

| Item | Mensal (R$) | Anual (R$) |
|------|------------|-----------|
| Receita bruta de aluguéis | {{ALUGUEL_MENSAL}} | {{ALUGUEL_ANUAL}} |
| (-) Deduções permitidas | {{DEDUCOES_PF}} | {{DEDUCOES_PF_ANUAL}} |
| (=) Base de cálculo | {{BASE_PF}} | {{BASE_PF_ANUAL}} |
| IR devido | {{IR_MENSAL_PF}} | {{IR_ANUAL_PF}} |
| **Alíquota efetiva** | **{{ALIQ_EFETIVA_PF}}%** | |

### 2.2 Ganho de Capital (Venda de Imóveis — se aplicável)

| Imóvel | Valor Venda (R$) | Custo Aquisição (R$) | Ganho (R$) | IR (R$) |
|--------|-----------------|---------------------|-----------|---------|
| {{IMOVEL}} | {{VENDA}} | {{CUSTO}} | {{GANHO}} | {{IR_GANHO}} |

**Alíquotas de ganho de capital PF:** 15% (até R$ 5M), 17,5% (R$ 5M-10M), 20% (R$ 10M-30M), 22,5% (acima R$ 30M)

---

## 3. CENÁRIO B: TRIBUTAÇÃO VIA HOLDING — LUCRO PRESUMIDO

### 3.1 Apuração Mensal

| Tributo | Base de Cálculo | Alíquota | Valor Mensal (R$) |
|---------|---------------|----------|-------------------|
| IRPJ | 32% de {{RECEITA_MENSAL}} = {{BASE_IRPJ}} | 15% | {{IRPJ_MENSAL}} |
| IRPJ Adicional | Excedente R$ 20.000/mês | 10% | {{IRPJ_ADIC}} |
| CSLL | 32% de {{RECEITA_MENSAL}} = {{BASE_CSLL}} | 9% | {{CSLL_MENSAL}} |
| PIS | {{RECEITA_MENSAL}} | 0,65% | {{PIS_MENSAL}} |
| COFINS | {{RECEITA_MENSAL}} | 3,00% | {{COFINS_MENSAL}} |
| **Total tributos** | | | **{{TOTAL_TRIBUTOS_MENSAL}}** |

### 3.2 Resumo Anual — Lucro Presumido

| Item | Mensal (R$) | Anual (R$) |
|------|------------|-----------|
| IRPJ (15% s/ 32%) | {{IRPJ_MENSAL}} | {{IRPJ_ANUAL}} |
| IRPJ Adicional (10%) | {{IRPJ_ADIC}} | {{IRPJ_ADIC_ANUAL}} |
| CSLL (9% s/ 32%) | {{CSLL_MENSAL}} | {{CSLL_ANUAL}} |
| PIS (0,65%) | {{PIS_MENSAL}} | {{PIS_ANUAL}} |
| COFINS (3%) | {{COFINS_MENSAL}} | {{COFINS_ANUAL}} |
| **Total tributos** | **{{TOTAL_MENSAL_LP}}** | **{{TOTAL_ANUAL_LP}}** |
| **Alíquota efetiva** | **{{ALIQ_EFETIVA_LP}}%** | |

### 3.3 Custos Adicionais da Holding

| Item | Mensal (R$) | Anual (R$) |
|------|------------|-----------|
| Honorários contábeis | {{HONORARIO_MENSAL}} | {{HONORARIO_ANUAL}} |
| Taxa CRC / Alvará | {{TAXA_MENSAL}} | {{TAXA_ANUAL}} |
| Certificado digital | — | {{CERT_DIGITAL}} |
| **Total custos holding** | **{{CUSTO_HOLDING_MENSAL}}** | **{{CUSTO_HOLDING_ANUAL}}** |

---

## 4. CENÁRIO C: TRIBUTAÇÃO VIA HOLDING — LUCRO REAL (se aplicável)

### 4.1 Apuração

| Item | Mensal (R$) | Anual (R$) |
|------|------------|-----------|
| Receita bruta | {{RECEITA_MENSAL}} | {{RECEITA_ANUAL}} |
| (-) Despesas dedutíveis | {{DESPESAS_LR}} | {{DESPESAS_LR_ANUAL}} |
| (=) Lucro antes dos tributos | {{LUCRO_LR}} | {{LUCRO_LR_ANUAL}} |
| IRPJ (15%) | {{IRPJ_LR}} | {{IRPJ_LR_ANUAL}} |
| IRPJ Adicional (10%) | {{IRPJ_ADIC_LR}} | {{IRPJ_ADIC_LR_ANUAL}} |
| CSLL (9%) | {{CSLL_LR}} | {{CSLL_LR_ANUAL}} |
| PIS (1,65% com créditos) | {{PIS_LR}} | {{PIS_LR_ANUAL}} |
| COFINS (7,6% com créditos) | {{COFINS_LR}} | {{COFINS_LR_ANUAL}} |
| **Total tributos** | **{{TOTAL_LR_MENSAL}}** | **{{TOTAL_LR_ANUAL}}** |
| **Alíquota efetiva** | **{{ALIQ_EFETIVA_LR}}%** | |

---

## 5. QUADRO COMPARATIVO FINAL

| Critério | PF | Holding (LP) | Holding (LR) |
|----------|-----|-------------|-------------|
| Tributação anual s/ aluguéis | R$ {{IR_ANUAL_PF}} | R$ {{TOTAL_ANUAL_LP}} | R$ {{TOTAL_LR_ANUAL}} |
| Alíquota efetiva | {{ALIQ_EFETIVA_PF}}% | {{ALIQ_EFETIVA_LP}}% | {{ALIQ_EFETIVA_LR}}% |
| Custos de manutenção | R$ 0 | R$ {{CUSTO_HOLDING_ANUAL}} | R$ {{CUSTO_HOLDING_ANUAL_LR}} |
| **Custo total anual** | **R$ {{TOTAL_PF}}** | **R$ {{TOTAL_LP}}** | **R$ {{TOTAL_LR}}** |
| **Economia vs PF** | — | **R$ {{ECONOMIA_LP}}** | **R$ {{ECONOMIA_LR}}** |
| **Economia percentual** | — | **{{PERC_ECONOMIA_LP}}%** | **{{PERC_ECONOMIA_LR}}%** |

### Custos Únicos de Implementação

| Item | Valor (R$) |
|------|-----------|
| Constituição da holding | {{CUSTO_CONSTITUICAO}} |
| ITBI (se aplicável) | {{CUSTO_ITBI}} |
| Registro de imóveis | {{CUSTO_REGISTRO}} |
| **Total** | **{{TOTAL_IMPLEMENTACAO}}** |

### Payback

| Regime | Economia Anual (R$) | Custo Implementação (R$) | Payback (meses) |
|--------|--------------------|-----------------------|-----------------|
| Lucro Presumido | {{ECONOMIA_LP}} | {{TOTAL_IMPLEMENTACAO}} | {{PAYBACK_LP}} |
| Lucro Real | {{ECONOMIA_LR}} | {{TOTAL_IMPLEMENTACAO}} | {{PAYBACK_LR}} |

---

## 6. RECOMENDAÇÃO

**Regime recomendado:** {{REGIME_RECOMENDADO}}

**Justificativa:**
{{JUSTIFICATIVA}}

---

## 7. RESSALVAS

1. Simulação baseada na legislação vigente em {{DATA_SIMULACAO}}.
2. A Reforma Tributária (EC 132/2023 e regulamentação) pode alterar a tributação de dividendos e aluguéis em PJ.
3. Valores de mercado dos imóveis são estimativas — recomenda-se laudo formal.
4. A economia real pode variar conforme despesas efetivas e eventos extraordinários.
5. Esta simulação não constitui garantia de resultado — a estruturação deve ser analisada em conjunto com aspectos jurídicos e patrimoniais.

---

**Elaborado por:** {{CONTADOR_NOME}} — CRC {{CRC}}
**Escritório:** {{ESCRITORIO_RAZAO_SOCIAL}}
