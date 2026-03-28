# GUIA DE RECOLHIMENTO — CONTROLE DE TRIBUTOS

**Empresa:** {{RAZAO_SOCIAL}}
**CNPJ:** {{CNPJ}}
**Competência:** {{MES}}/{{ANO}}
**Regime Tributário:** {{REGIME_TRIBUTARIO}}

---

## 1. DARF — Documento de Arrecadação de Receitas Federais

| # | Código Receita | Descrição | Período Apuração | Vencimento | Valor Principal (R$) | Multa (R$) | Juros (R$) | Total (R$) | Status |
|---|---------------|-----------|------------------|-----------|---------------------|-----------|-----------|-----------|--------|
| 1 | {{COD_DARF_1}} | {{DESC_DARF_1}} | {{PA_DARF_1}} | {{VENC_DARF_1}} | {{VP_DARF_1}} | {{MULTA_DARF_1}} | {{JUROS_DARF_1}} | {{TOTAL_DARF_1}} | {{STATUS_DARF_1}} |
| 2 | {{COD_DARF_2}} | {{DESC_DARF_2}} | {{PA_DARF_2}} | {{VENC_DARF_2}} | {{VP_DARF_2}} | {{MULTA_DARF_2}} | {{JUROS_DARF_2}} | {{TOTAL_DARF_2}} | {{STATUS_DARF_2}} |
| 3 | {{COD_DARF_3}} | {{DESC_DARF_3}} | {{PA_DARF_3}} | {{VENC_DARF_3}} | {{VP_DARF_3}} | {{MULTA_DARF_3}} | {{JUROS_DARF_3}} | {{TOTAL_DARF_3}} | {{STATUS_DARF_3}} |

### Códigos de Receita Frequentes (referência)

| Código | Descrição |
|--------|-----------|
| 0220 | IRPJ — Lucro Real — Estimativa Mensal |
| 0561 | IRRF — Rendimentos do Trabalho Assalariado |
| 1708 | IRRF — Remuneração de Serviços Prestados por PJ |
| 2089 | IRPJ — Lucro Presumido |
| 2372 | CSLL — Lucro Presumido |
| 2484 | COFINS — Não Cumulativo |
| 5856 | COFINS — Cumulativo |
| 6912 | PIS — Não Cumulativo |
| 8109 | PIS — Cumulativo |
| 5952 | PIS — Folha de Pagamento |

---

## 2. DAS — Documento de Arrecadação do Simples Nacional

| Competência | Receita Bruta Mês (R$) | RBT12 (R$) | Alíq. Efetiva | Valor DAS (R$) | Vencimento | Status |
|------------|----------------------|-----------|---------------|---------------|-----------|--------|
| {{COMP_DAS}} | {{RB_DAS}} | {{RBT12_DAS}} | {{ALIQ_DAS}}% | {{VALOR_DAS}} | {{VENC_DAS}} | {{STATUS_DAS}} |

**Vencimento padrão:** dia 20 do mês subsequente à competência.

---

## 3. GPS / DARF Previdenciário — INSS

| # | Código Pagamento | Descrição | Competência | Vencimento | Valor (R$) | Status |
|---|-----------------|-----------|------------|-----------|-----------|--------|
| 1 | {{COD_GPS_1}} | INSS Empregados + Patronal | {{COMP_GPS_1}} | {{VENC_GPS_1}} | {{VALOR_GPS_1}} | {{STATUS_GPS_1}} |
| 2 | {{COD_GPS_2}} | INSS Contribuinte Individual | {{COMP_GPS_2}} | {{VENC_GPS_2}} | {{VALOR_GPS_2}} | {{STATUS_GPS_2}} |
| 3 | {{COD_GPS_3}} | INSS Pró-Labore | {{COMP_GPS_3}} | {{VENC_GPS_3}} | {{VALOR_GPS_3}} | {{STATUS_GPS_3}} |

**Nota:** A partir da DCTFWeb, o recolhimento previdenciário passou a ser via DARF numerado (código de barras gerado pela DCTFWeb). A GPS permanece para casos específicos.

**Vencimento padrão:** dia 20 do mês subsequente à competência.

---

## 4. GRF — Guia de Recolhimento do FGTS

| Competência | Base de Cálculo (R$) | Alíquota | Valor FGTS (R$) | Vencimento | Status |
|------------|---------------------|----------|----------------|-----------|--------|
| {{COMP_FGTS}} | {{BC_FGTS}} | 8% | {{VALOR_FGTS}} | {{VENC_FGTS}} | {{STATUS_FGTS}} |

**Vencimento padrão:** dia 7 do mês subsequente (ou dia útil anterior se não for dia útil).

---

## 5. DARE / GNRE — Tributos Estaduais

| # | Tributo | Código | Competência | Vencimento | Valor (R$) | UF | Status |
|---|---------|--------|------------|-----------|-----------|-----|--------|
| 1 | ICMS | {{COD_ICMS}} | {{COMP_ICMS}} | {{VENC_ICMS}} | {{VALOR_ICMS}} | {{UF_ICMS}} | {{STATUS_ICMS}} |
| 2 | ICMS ST | {{COD_ICMS_ST}} | {{COMP_ICMS_ST}} | {{VENC_ICMS_ST}} | {{VALOR_ICMS_ST}} | {{UF_ICMS_ST}} | {{STATUS_ICMS_ST}} |
| 3 | ICMS DIFAL | {{COD_DIFAL}} | {{COMP_DIFAL}} | {{VENC_DIFAL}} | {{VALOR_DIFAL}} | {{UF_DIFAL}} | {{STATUS_DIFAL}} |

---

## 6. Guia Municipal — ISS

| Competência | Base de Cálculo (R$) | Alíquota | Valor ISS (R$) | Vencimento | Município | Status |
|------------|---------------------|----------|---------------|-----------|-----------|--------|
| {{COMP_ISS}} | {{BC_ISS}} | {{ALIQ_ISS}}% | {{VALOR_ISS}} | {{VENC_ISS}} | {{MUNICIPIO_ISS}} | {{STATUS_ISS}} |

---

## 7. Outras Guias

| Tributo/Contribuição | Código | Competência | Vencimento | Valor (R$) | Status |
|---------------------|--------|------------|-----------|-----------|--------|
| Contribuição Sindical | {{COD_SIND}} | {{COMP_SIND}} | {{VENC_SIND}} | {{VALOR_SIND}} | {{STATUS_SIND}} |
| Taxa de Licença | {{COD_TAXA}} | {{COMP_TAXA}} | {{VENC_TAXA}} | {{VALOR_TAXA}} | {{STATUS_TAXA}} |
| {{OUTRA_GUIA}} | {{COD_OUTRA}} | {{COMP_OUTRA}} | {{VENC_OUTRA}} | {{VALOR_OUTRA}} | {{STATUS_OUTRA}} |

---

## 8. Resumo Mensal

| Esfera | Total Devido (R$) | Total Pago (R$) | Pendente (R$) |
|--------|-------------------|-----------------|---------------|
| Federal (DARF) | {{TOTAL_DARF_DEV}} | {{TOTAL_DARF_PG}} | {{TOTAL_DARF_PEND}} |
| Simples Nacional (DAS) | {{TOTAL_DAS_DEV}} | {{TOTAL_DAS_PG}} | {{TOTAL_DAS_PEND}} |
| Previdenciário (INSS) | {{TOTAL_INSS_DEV}} | {{TOTAL_INSS_PG}} | {{TOTAL_INSS_PEND}} |
| FGTS | {{TOTAL_FGTS_DEV}} | {{TOTAL_FGTS_PG}} | {{TOTAL_FGTS_PEND}} |
| Estadual (ICMS) | {{TOTAL_EST_DEV}} | {{TOTAL_EST_PG}} | {{TOTAL_EST_PEND}} |
| Municipal (ISS) | {{TOTAL_MUN_DEV}} | {{TOTAL_MUN_PG}} | {{TOTAL_MUN_PEND}} |
| **TOTAL GERAL** | **{{TOTAL_GERAL_DEV}}** | **{{TOTAL_GERAL_PG}}** | **{{TOTAL_GERAL_PEND}}** |

---

## Observações
{{OBSERVACOES}}

---
**Elaborado por:** {{CONTADOR_NOME}} — CRC {{CRC}}
**Data:** {{DATA_ELABORACAO}}
