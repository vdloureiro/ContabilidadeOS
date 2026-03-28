# DCTF — DECLARAÇÃO DE DÉBITOS E CRÉDITOS TRIBUTÁRIOS FEDERAIS

**Empresa:** {{RAZAO_SOCIAL}}
**CNPJ:** {{CNPJ}}
**Período de Apuração:** {{MES_REFERENCIA}}/{{ANO_REFERENCIA}}
**Prazo de Entrega:** 15° dia útil do 2° mês subsequente ao fato gerador
**Fundamentação:** IN RFB 2.005/2021 (e alterações)

---

## 1. Dados do Contribuinte

| Campo | Valor |
|-------|-------|
| Razão Social | {{RAZAO_SOCIAL}} |
| CNPJ | {{CNPJ}} |
| Regime de Tributação | {{REGIME_TRIBUTARIO}} |
| Situação | {{SITUACAO}} (Normal / Sem Movimento / Extinção / Incorporação) |
| Qualificação do Signatário | {{QUALIFICACAO_SIGNATARIO}} |

---

## 2. Tributos Declarados

### 2.1 IRPJ

| Código DARF | Período | Base de Cálculo (R$) | Alíquota | Valor Devido (R$) | DARF Pago (R$) | Data Pgto | Saldo (R$) |
|-------------|---------|---------------------|----------|-------------------|----------------|-----------|-----------|
| {{COD_DARF_IRPJ}} | {{PERIODO_IRPJ}} | {{BC_IRPJ}} | {{ALIQ_IRPJ}}% | {{IRPJ_DEVIDO}} | {{IRPJ_PAGO}} | {{DATA_PGTO_IRPJ}} | {{SALDO_IRPJ}} |

### 2.2 CSLL

| Código DARF | Período | Base de Cálculo (R$) | Alíquota | Valor Devido (R$) | DARF Pago (R$) | Data Pgto | Saldo (R$) |
|-------------|---------|---------------------|----------|-------------------|----------------|-----------|-----------|
| {{COD_DARF_CSLL}} | {{PERIODO_CSLL}} | {{BC_CSLL}} | {{ALIQ_CSLL}}% | {{CSLL_DEVIDA}} | {{CSLL_PAGA}} | {{DATA_PGTO_CSLL}} | {{SALDO_CSLL}} |

### 2.3 PIS/PASEP

| Código DARF | Período | Base de Cálculo (R$) | Alíquota | Valor Devido (R$) | DARF Pago (R$) | Data Pgto | Saldo (R$) |
|-------------|---------|---------------------|----------|-------------------|----------------|-----------|-----------|
| {{COD_DARF_PIS}} | {{PERIODO_PIS}} | {{BC_PIS}} | {{ALIQ_PIS}}% | {{PIS_DEVIDO}} | {{PIS_PAGO}} | {{DATA_PGTO_PIS}} | {{SALDO_PIS}} |

### 2.4 COFINS

| Código DARF | Período | Base de Cálculo (R$) | Alíquota | Valor Devido (R$) | DARF Pago (R$) | Data Pgto | Saldo (R$) |
|-------------|---------|---------------------|----------|-------------------|----------------|-----------|-----------|
| {{COD_DARF_COFINS}} | {{PERIODO_COFINS}} | {{BC_COFINS}} | {{ALIQ_COFINS}}% | {{COFINS_DEVIDA}} | {{COFINS_PAGA}} | {{DATA_PGTO_COFINS}} | {{SALDO_COFINS}} |

### 2.5 IPI (se aplicável)

| Código DARF | Período | Base de Cálculo (R$) | Alíquota | Valor Devido (R$) | DARF Pago (R$) | Data Pgto | Saldo (R$) |
|-------------|---------|---------------------|----------|-------------------|----------------|-----------|-----------|
| {{COD_DARF_IPI}} | {{PERIODO_IPI}} | {{BC_IPI}} | {{ALIQ_IPI}}% | {{IPI_DEVIDO}} | {{IPI_PAGO}} | {{DATA_PGTO_IPI}} | {{SALDO_IPI}} |

### 2.6 IRRF (Retenções na Fonte)

| Código DARF | Período | Fato Gerador | Valor Devido (R$) | DARF Pago (R$) | Data Pgto | Saldo (R$) |
|-------------|---------|-------------|-------------------|----------------|-----------|-----------|
| {{COD_DARF_IRRF}} | {{PERIODO_IRRF}} | {{FG_IRRF}} | {{IRRF_DEVIDO}} | {{IRRF_PAGO}} | {{DATA_PGTO_IRRF}} | {{SALDO_IRRF}} |

### 2.7 CIDE (se aplicável)

| Código DARF | Período | Valor Devido (R$) | DARF Pago (R$) | Data Pgto | Saldo (R$) |
|-------------|---------|-------------------|----------------|-----------|-----------|
| {{COD_DARF_CIDE}} | {{PERIODO_CIDE}} | {{CIDE_DEVIDA}} | {{CIDE_PAGA}} | {{DATA_PGTO_CIDE}} | {{SALDO_CIDE}} |

---

## 3. Créditos Vinculados

| Tributo | Tipo de Crédito | Valor (R$) | Código |
|---------|----------------|-----------|--------|
| {{TRIBUTO_CRED}} | {{TIPO_CREDITO}} (Pagamento, Compensação, Suspensão, Parcelamento) | {{VALOR_CREDITO}} | {{COD_CREDITO}} |

---

## 4. Resumo Consolidado

| Tributo | Total Devido (R$) | Total Pago (R$) | Total Compensado (R$) | Saldo Devedor (R$) |
|---------|-------------------|-----------------|----------------------|-------------------|
| IRPJ | {{TOTAL_IRPJ_DEV}} | {{TOTAL_IRPJ_PG}} | {{TOTAL_IRPJ_COMP}} | {{SALDO_IRPJ_FIN}} |
| CSLL | {{TOTAL_CSLL_DEV}} | {{TOTAL_CSLL_PG}} | {{TOTAL_CSLL_COMP}} | {{SALDO_CSLL_FIN}} |
| PIS | {{TOTAL_PIS_DEV}} | {{TOTAL_PIS_PG}} | {{TOTAL_PIS_COMP}} | {{SALDO_PIS_FIN}} |
| COFINS | {{TOTAL_COFINS_DEV}} | {{TOTAL_COFINS_PG}} | {{TOTAL_COFINS_COMP}} | {{SALDO_COFINS_FIN}} |
| IPI | {{TOTAL_IPI_DEV}} | {{TOTAL_IPI_PG}} | {{TOTAL_IPI_COMP}} | {{SALDO_IPI_FIN}} |
| IRRF | {{TOTAL_IRRF_DEV}} | {{TOTAL_IRRF_PG}} | {{TOTAL_IRRF_COMP}} | {{SALDO_IRRF_FIN}} |
| **TOTAL GERAL** | **{{TOTAL_GERAL_DEV}}** | **{{TOTAL_GERAL_PG}}** | **{{TOTAL_GERAL_COMP}}** | **{{SALDO_GERAL_FIN}}** |

---

## 5. Observações
{{OBSERVACOES}}

---

### DCTFWeb (complementar)

A partir da competência de outubro/2021, as contribuições previdenciárias (INSS) e as contribuições devidas a terceiros são declaradas via **DCTFWeb**, gerada a partir do eSocial e da EFD-Reinf. A DCTF convencional permanece para os demais tributos federais.

---
**Elaborado por:** {{CONTADOR_NOME}} — CRC {{CRC}}
**Data:** {{DATA_ELABORACAO}}
