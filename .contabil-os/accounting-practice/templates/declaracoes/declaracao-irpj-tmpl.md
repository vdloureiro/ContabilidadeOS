# DECLARAÇÃO DE IRPJ — RESUMO DE APURAÇÃO

**Empresa:** {{RAZAO_SOCIAL}}
**CNPJ:** {{CNPJ}}
**Ano-Calendário:** {{ANO_CALENDARIO}}
**Período de Apuração:** {{PERIODO_APURACAO}}
**Regime de Tributação:** {{REGIME_TRIBUTARIO}}

---

## 1. Dados do Contribuinte

| Campo | Valor |
|-------|-------|
| Razão Social | {{RAZAO_SOCIAL}} |
| CNPJ | {{CNPJ}} |
| CNAE Principal | {{CNAE}} |
| Natureza Jurídica | {{NATUREZA_JURIDICA}} |
| Regime | {{REGIME_TRIBUTARIO}} |
| Qualificação do Responsável | {{QUALIFICACAO_RESPONSAVEL}} |

---

## 2. Apuração — Simples Nacional (se aplicável)

| Mês | Receita Bruta (R$) | Alíquota Efetiva | DAS Devido (R$) | DAS Pago (R$) | Diferença (R$) |
|-----|-------------------|-------------------|-----------------|---------------|----------------|
| {{MES}} | {{RB_MES}} | {{ALIQ_EFETIVA}}% | {{DAS_DEVIDO}} | {{DAS_PAGO}} | {{DAS_DIFERENCA}} |
| **Total** | **{{RB_TOTAL}}** | — | **{{DAS_TOTAL_DEVIDO}}** | **{{DAS_TOTAL_PAGO}}** | **{{DAS_TOTAL_DIF}}** |

**RBT12 (Receita Bruta últimos 12 meses):** R$ {{RBT12}}
**Anexo Simples Nacional:** {{ANEXO_SIMPLES}}
**Faixa:** {{FAIXA_SIMPLES}}

---

## 3. Apuração — Lucro Presumido (se aplicável)

### 3.1 IRPJ

| Trimestre | Receita Bruta (R$) | Presunção (%) | Base de Cálculo (R$) | IRPJ 15% (R$) | Adicional 10% (R$) | Total IRPJ (R$) |
|-----------|-------------------|---------------|----------------------|----------------|--------------------|--------------------|
| 1° Trim | {{RB_T1}} | {{PRESUNCAO_T1}} | {{BC_IRPJ_T1}} | {{IRPJ_15_T1}} | {{IRPJ_10_T1}} | {{IRPJ_TOTAL_T1}} |
| 2° Trim | {{RB_T2}} | {{PRESUNCAO_T2}} | {{BC_IRPJ_T2}} | {{IRPJ_15_T2}} | {{IRPJ_10_T2}} | {{IRPJ_TOTAL_T2}} |
| 3° Trim | {{RB_T3}} | {{PRESUNCAO_T3}} | {{BC_IRPJ_T3}} | {{IRPJ_15_T3}} | {{IRPJ_10_T3}} | {{IRPJ_TOTAL_T3}} |
| 4° Trim | {{RB_T4}} | {{PRESUNCAO_T4}} | {{BC_IRPJ_T4}} | {{IRPJ_15_T4}} | {{IRPJ_10_T4}} | {{IRPJ_TOTAL_T4}} |
| **Anual** | **{{RB_ANUAL}}** | — | **{{BC_IRPJ_ANUAL}}** | **{{IRPJ_15_ANUAL}}** | **{{IRPJ_10_ANUAL}}** | **{{IRPJ_TOTAL_ANUAL}}** |

### 3.2 CSLL

| Trimestre | Receita Bruta (R$) | Presunção (%) | Base de Cálculo (R$) | CSLL 9% (R$) |
|-----------|-------------------|---------------|----------------------|--------------|
| 1° Trim | {{RB_T1}} | {{PRESUNCAO_CSLL_T1}} | {{BC_CSLL_T1}} | {{CSLL_T1}} |
| 2° Trim | {{RB_T2}} | {{PRESUNCAO_CSLL_T2}} | {{BC_CSLL_T2}} | {{CSLL_T2}} |
| 3° Trim | {{RB_T3}} | {{PRESUNCAO_CSLL_T3}} | {{BC_CSLL_T3}} | {{CSLL_T3}} |
| 4° Trim | {{RB_T4}} | {{PRESUNCAO_CSLL_T4}} | {{BC_CSLL_T4}} | {{CSLL_T4}} |
| **Anual** | **{{RB_ANUAL}}** | — | **{{BC_CSLL_ANUAL}}** | **{{CSLL_TOTAL_ANUAL}}** |

### 3.3 PIS/COFINS (Regime Cumulativo)

| Mês | Receita (R$) | PIS 0,65% (R$) | COFINS 3% (R$) |
|-----|-------------|----------------|----------------|
| {{MES}} | {{RECEITA_MES}} | {{PIS_MES}} | {{COFINS_MES}} |
| **Total** | **{{RECEITA_TOTAL}}** | **{{PIS_TOTAL}}** | **{{COFINS_TOTAL}}** |

---

## 4. Apuração — Lucro Real (se aplicável)

### 4.1 LALUR — Parte A

| Descrição | Valor (R$) |
|-----------|-----------|
| Lucro Líquido Contábil antes do IRPJ | {{LUCRO_CONTABIL}} |
| **(+) Adições** | **{{TOTAL_ADICOES}}** |
| {{DESCRICAO_ADICAO}} | {{VALOR_ADICAO}} |
| **(-) Exclusões** | **{{TOTAL_EXCLUSOES}}** |
| {{DESCRICAO_EXCLUSAO}} | {{VALOR_EXCLUSAO}} |
| **Lucro Real antes da Compensação** | **{{LR_ANTES_COMP}}** |
| (-) Compensação de Prejuízos Fiscais (30%) | {{COMP_PREJUIZO}} |
| **Lucro Real (Base de Cálculo IRPJ)** | **{{LUCRO_REAL}}** |

### 4.2 IRPJ — Lucro Real

| Descrição | Valor (R$) |
|-----------|-----------|
| Lucro Real | {{LUCRO_REAL}} |
| IRPJ 15% | {{IRPJ_15_LR}} |
| Adicional 10% (sobre excedente R$ 60.000/trim) | {{IRPJ_10_LR}} |
| (-) Deduções (PAT, incentivos) | {{DEDUCOES_IRPJ}} |
| **IRPJ Devido** | **{{IRPJ_DEVIDO_LR}}** |

### 4.3 CSLL — Lucro Real

| Descrição | Valor (R$) |
|-----------|-----------|
| Lucro Líquido Ajustado | {{LUCRO_AJUSTADO_CSLL}} |
| CSLL 9% | {{CSLL_LR}} |
| **CSLL Devida** | **{{CSLL_DEVIDA_LR}}** |

### 4.4 PIS/COFINS (Regime Não Cumulativo)

| Mês | Receita (R$) | Créditos (R$) | PIS 1,65% (R$) | COFINS 7,6% (R$) |
|-----|-------------|--------------|----------------|-------------------|
| {{MES}} | {{RECEITA_NC_MES}} | {{CREDITOS_MES}} | {{PIS_NC_MES}} | {{COFINS_NC_MES}} |

---

## 5. Resumo de Tributos

| Tributo | Valor Devido (R$) | Valor Pago (R$) | Saldo (R$) |
|---------|-------------------|-----------------|-----------|
| IRPJ | {{IRPJ_DEVIDO}} | {{IRPJ_PAGO}} | {{IRPJ_SALDO}} |
| CSLL | {{CSLL_DEVIDA}} | {{CSLL_PAGA}} | {{CSLL_SALDO}} |
| PIS | {{PIS_DEVIDO}} | {{PIS_PAGO}} | {{PIS_SALDO}} |
| COFINS | {{COFINS_DEVIDA}} | {{COFINS_PAGA}} | {{COFINS_SALDO}} |
| **Total** | **{{TOTAL_DEVIDO}}** | **{{TOTAL_PAGO}}** | **{{TOTAL_SALDO}}** |

---

## Observações
{{OBSERVACOES}}

---
**Elaborado por:** {{CONTADOR_NOME}} — CRC {{CRC}}
**Data:** {{DATA_ELABORACAO}}
