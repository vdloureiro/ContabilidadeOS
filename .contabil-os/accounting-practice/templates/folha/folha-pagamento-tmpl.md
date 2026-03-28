# FOLHA DE PAGAMENTO — RESUMO MENSAL

**Empresa:** {{RAZAO_SOCIAL}}
**CNPJ:** {{CNPJ}}
**Competência:** {{MES}}/{{ANO}}
**Quantidade de Empregados:** {{QTD_EMPREGADOS}}

---

## 1. Resumo por Empregado

| # | Nome | CPF | Cargo | Admissão | Sal. Bruto (R$) | Horas Extras (R$) | Adicionais (R$) | DSR (R$) | Total Proventos (R$) |
|---|------|-----|-------|----------|-----------------|-------------------|-----------------|----------|---------------------|
| {{NUM}} | {{NOME}} | {{CPF}} | {{CARGO}} | {{DATA_ADMISSAO}} | {{SAL_BRUTO}} | {{HORAS_EXTRAS}} | {{ADICIONAIS}} | {{DSR}} | {{TOTAL_PROVENTOS}} |

### Descontos por Empregado

| # | Nome | INSS (R$) | IRRF (R$) | Vale Transp. (R$) | Vale Refeiç. (R$) | Outros Desc. (R$) | Total Descontos (R$) | Líquido (R$) |
|---|------|-----------|-----------|-------------------|-------------------|-------------------|----------------------|-------------|
| {{NUM}} | {{NOME}} | {{INSS_EMP}} | {{IRRF}} | {{VT}} | {{VR}} | {{OUTROS_DESC}} | {{TOTAL_DESC}} | {{LIQUIDO}} |

---

## 2. Totalizadores

| Descrição | Valor (R$) |
|-----------|-----------|
| **Total Salários Brutos** | {{TOTAL_SAL_BRUTO}} |
| Total Horas Extras | {{TOTAL_HE}} |
| Total Adicionais (noturno, periculosidade, insalubridade) | {{TOTAL_ADICIONAIS}} |
| Total DSR sobre variáveis | {{TOTAL_DSR}} |
| **Total Proventos** | **{{TOTAL_PROVENTOS_GERAL}}** |
| | |
| (-) Total INSS Empregado | {{TOTAL_INSS_EMP}} |
| (-) Total IRRF | {{TOTAL_IRRF}} |
| (-) Total Vale Transporte (6%) | {{TOTAL_VT}} |
| (-) Total Vale Refeição | {{TOTAL_VR}} |
| (-) Total Outros Descontos | {{TOTAL_OUTROS_DESC}} |
| **Total Descontos** | **{{TOTAL_DESCONTOS_GERAL}}** |
| | |
| **TOTAL LÍQUIDO DA FOLHA** | **{{TOTAL_LIQUIDO_GERAL}}** |

---

## 3. Encargos do Empregador

| Descrição | Base de Cálculo (R$) | Alíquota | Valor (R$) |
|-----------|---------------------|----------|-----------|
| INSS Patronal | {{BC_INSS_PAT}} | 20% | {{INSS_PATRONAL}} |
| RAT (Risco Ambiental do Trabalho) | {{BC_RAT}} | {{ALIQ_RAT}}% | {{RAT}} |
| FAP (Fator Acidentário de Prevenção) | — | {{FAP}} | (aplicado sobre RAT) |
| RAT Ajustado (RAT x FAP) | {{BC_RAT}} | {{ALIQ_RAT_AJUST}}% | {{RAT_AJUSTADO}} |
| Terceiros (Sistema S, INCRA, SEBRAE, etc.) | {{BC_TERCEIROS}} | {{ALIQ_TERCEIROS}}% | {{TERCEIROS}} |
| FGTS | {{BC_FGTS}} | 8% | {{FGTS}} |
| **Total Encargos** | — | — | **{{TOTAL_ENCARGOS}}** |

---

## 4. Provisões Mensais

| Descrição | Base | Valor Provisionado (R$) | Encargos s/ Provisão (R$) | Total (R$) |
|-----------|------|------------------------|--------------------------|-----------|
| Férias (1/12 avos) | {{BASE_FERIAS}} | {{PROV_FERIAS}} | {{ENC_FERIAS}} | {{TOTAL_PROV_FERIAS}} |
| 1/3 de Férias | {{BASE_TERCO}} | {{PROV_TERCO}} | {{ENC_TERCO}} | {{TOTAL_PROV_TERCO}} |
| 13° Salário (1/12 avos) | {{BASE_13}} | {{PROV_13}} | {{ENC_13}} | {{TOTAL_PROV_13}} |
| **Total Provisões** | — | **{{TOTAL_PROV}}** | **{{TOTAL_ENC_PROV}}** | **{{TOTAL_PROVISOES}}** |

---

## 5. Custo Total da Folha

| Componente | Valor (R$) |
|-----------|-----------|
| Total Proventos | {{TOTAL_PROVENTOS_GERAL}} |
| (+) Encargos do Empregador | {{TOTAL_ENCARGOS}} |
| (+) Provisões (Férias + 13°) | {{TOTAL_PROVISOES}} |
| **CUSTO TOTAL DA FOLHA** | **{{CUSTO_TOTAL_FOLHA}}** |

---

## 6. Guias a Recolher

| Guia | Competência | Vencimento | Valor (R$) | Código |
|------|------------|-----------|-----------|--------|
| GPS / DARF INSS | {{COMPETENCIA}} | {{VENC_INSS}} | {{VALOR_INSS}} | {{COD_INSS}} |
| DARF IRRF | {{COMPETENCIA}} | {{VENC_IRRF}} | {{VALOR_IRRF}} | {{COD_IRRF}} |
| GRF FGTS | {{COMPETENCIA}} | {{VENC_FGTS}} | {{VALOR_FGTS}} | — |
| DARF PIS s/ Folha (se aplicável) | {{COMPETENCIA}} | {{VENC_PIS}} | {{VALOR_PIS_FOLHA}} | {{COD_PIS}} |

---

## Observações
{{OBSERVACOES}}

---
**Elaborado por:** {{CONTADOR_NOME}} — CRC {{CRC}}
**Data:** {{DATA_ELABORACAO}}
