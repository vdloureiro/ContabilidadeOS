# PARECER DE PLANEJAMENTO SUCESSÓRIO VIA HOLDING

**N°:** {{NUMERO_PARECER}}
**Data:** {{DATA_PARECER}}
**Cliente:** {{CLIENTE_NOME}}
**CPF:** {{CLIENTE_CPF}}

---

## 1. INTRODUÇÃO

O presente parecer tem por objetivo apresentar planejamento sucessório para **{{CLIENTE_NOME}}**, utilizando holding como instrumento de transmissão patrimonial em vida, visando organização patrimonial, economia tributária e sucessão eficiente.

---

## 2. COMPOSIÇÃO FAMILIAR

### 2.1 Patriarca / Matriarca

| Nome | CPF | Estado Civil | Regime de Bens | Idade |
|------|-----|-------------|---------------|-------|
| {{PATRIARCA_NOME}} | {{PATRIARCA_CPF}} | {{ESTADO_CIVIL}} | {{REGIME_BENS}} | {{IDADE}} |

### 2.2 Herdeiros Necessários

| Nome | CPF | Parentesco | Idade | Estado Civil | Regime de Bens |
|------|-----|-----------|-------|-------------|---------------|
| {{HERDEIRO_NOME}} | {{HERDEIRO_CPF}} | {{PARENTESCO}} | {{IDADE}} | {{EST_CIVIL}} | {{REG_BENS}} |

### 2.3 Observações Familiares
{{OBSERVACOES_FAMILIARES}}

---

## 3. PATRIMÔNIO TOTAL

### 3.1 Bens Imóveis

| # | Descrição | Matrícula | Localização | Valor IR (R$) | Valor Mercado (R$) | Renda Mensal (R$) |
|---|-----------|-----------|-------------|---------------|--------------------|--------------------|
| {{NUM}} | {{DESCRICAO}} | {{MATRICULA}} | {{LOCAL}} | {{VALOR_IR}} | {{VALOR_MERCADO}} | {{RENDA}} |

### 3.2 Bens Móveis e Investimentos

| # | Descrição | Valor IR (R$) | Valor Mercado (R$) |
|---|-----------|---------------|-------------------|
| {{NUM}} | {{DESCRICAO}} | {{VALOR_IR}} | {{VALOR_MERCADO}} |

### 3.3 Participações Societárias

| Empresa | CNPJ | Participação | Valor (R$) |
|---------|------|-------------|-----------|
| {{EMPRESA}} | {{CNPJ}} | {{PERCENTUAL}}% | {{VALOR}} |

### 3.4 Resumo Patrimonial

| Categoria | Valor IR (R$) | Valor Mercado (R$) | Renda Mensal (R$) |
|-----------|---------------|--------------------|--------------------|
| Imóveis | {{TOTAL_IMOVEIS_IR}} | {{TOTAL_IMOVEIS_MERCADO}} | {{RENDA_IMOVEIS}} |
| Móveis/Investimentos | {{TOTAL_MOVEIS_IR}} | {{TOTAL_MOVEIS_MERCADO}} | — |
| Participações | {{TOTAL_PARTIC_IR}} | {{TOTAL_PARTIC_MERCADO}} | — |
| **TOTAL** | **{{TOTAL_IR}}** | **{{TOTAL_MERCADO}}** | **{{RENDA_TOTAL}}** |

---

## 4. CENÁRIO 1: SEM PLANEJAMENTO (INVENTÁRIO JUDICIAL)

### 4.1 Custos Estimados do Inventário

| Item | Base | Alíquota/Valor | Total (R$) |
|------|------|---------------|-----------|
| ITCMD | Valor venal dos bens | {{ALIQUOTA_ITCMD}}% | {{VALOR_ITCMD_INVENTARIO}} |
| Custas judiciais | {{BASE_CUSTAS}} | {{PERCENTUAL_CUSTAS}}% | {{VALOR_CUSTAS}} |
| Honorários advocatícios | {{BASE_HONORARIOS}} | {{PERCENTUAL_HONORARIOS}}% | {{VALOR_HONORARIOS}} |
| Emolumentos cartorários | — | — | {{VALOR_EMOLUMENTOS}} |
| **TOTAL** | | | **{{TOTAL_INVENTARIO}}** |

### 4.2 Outros Impactos
- **Tempo estimado:** {{TEMPO_INVENTARIO}} (média do estado)
- **Bloqueio de bens:** Sim, durante tramitação
- **Exposição pública:** Sim, inventário é processo público
- **Risco de litígio entre herdeiros:** {{RISCO_LITIGIO}}

---

## 5. CENÁRIO 2: COM HOLDING E DOAÇÃO DE QUOTAS

### 5.1 Estrutura Proposta

```
{{PATRIARCA_NOME}} (Usufrutuário — 100% dos rendimentos + administração)
        │
    {{RAZAO_SOCIAL_HOLDING}} (CNPJ: a constituir)
        │
    ┌───┴───┐
    │       │
  {{HERDEIRO1_NOME}}    {{HERDEIRO2_NOME}}
  ({{PERCENTUAL1}}% nu-proprietário)  ({{PERCENTUAL2}}% nu-proprietário)
```

### 5.2 Custos da Estruturação

| Item | Valor (R$) |
|------|-----------|
| Constituição da holding (Junta, taxas) | {{CUSTO_CONSTITUICAO}} |
| ITBI na integralização | {{VALOR_ITBI}} |
| ITCMD na doação de quotas | {{VALOR_ITCMD_DOACAO}} |
| Registro de imóveis (transferência) | {{CUSTO_REGISTRO}} |
| Honorários contábeis (constituição) | {{HONORARIOS_CONSTITUICAO}} |
| **Total de implementação** | **{{TOTAL_IMPLEMENTACAO}}** |

### 5.3 Custos de Manutenção Anual

| Item | Valor Mensal (R$) | Valor Anual (R$) |
|------|-------------------|-------------------|
| Honorários contábeis | {{HONORARIO_MENSAL}} | {{HONORARIO_ANUAL}} |
| IRPJ/CSLL/PIS/COFINS sobre aluguéis | {{TRIBUTOS_MENSAL}} | {{TRIBUTOS_ANUAL}} |
| Taxas e obrigações acessórias | {{TAXAS_MENSAL}} | {{TAXAS_ANUAL}} |
| **Total** | **{{MANUTENCAO_MENSAL}}** | **{{MANUTENCAO_ANUAL}}** |

---

## 6. ANÁLISE COMPARATIVA

| Critério | Sem Holding | Com Holding | Economia |
|----------|-----------|-----------|----------|
| ITCMD | R$ {{ITCMD_SEM}} | R$ {{ITCMD_COM}} | R$ {{ECONOMIA_ITCMD}} |
| Custas judiciais | R$ {{CUSTAS_SEM}} | R$ 0 | R$ {{ECONOMIA_CUSTAS}} |
| Honorários inventário | R$ {{HONOR_SEM}} | R$ 0 | R$ {{ECONOMIA_HONOR}} |
| IR sobre aluguéis (anual) | R$ {{IR_PF}} | R$ {{IR_HOLDING}} | R$ {{ECONOMIA_IR}} |
| **Total economia na sucessão** | | | **R$ {{ECONOMIA_TOTAL_SUCESSAO}}** |
| **Economia anual (IR aluguéis)** | | | **R$ {{ECONOMIA_ANUAL_IR}}** |
| **Payback da estruturação** | | | **{{PAYBACK}} meses** |

---

## 7. PLANO DE DOAÇÃO DE QUOTAS

### 7.1 Distribuição Proposta

| Beneficiário | Quotas | Valor (R$) | ITCMD (R$) | Cláusulas |
|-------------|--------|-----------|-----------|-----------|
| {{BENEFICIARIO}} | {{QUOTAS}} | {{VALOR}} | {{ITCMD}} | {{CLAUSULAS}} |

### 7.2 Cláusulas Protetivas
- [x] Reserva de usufruto vitalício para {{PATRIARCA_NOME}}
- [x] Inalienabilidade das quotas
- [x] Impenhorabilidade das quotas
- [x] Incomunicabilidade das quotas
- [x] Cláusula de reversão (art. 547, CC)
- {{CLAUSULAS_ADICIONAIS}}

---

## 8. CRONOGRAMA DE IMPLEMENTAÇÃO

| # | Etapa | Responsável | Prazo | Status |
|---|-------|------------|-------|--------|
| 1 | Aprovação do planejamento pelo cliente | Cliente | {{PRAZO1}} | Pendente |
| 2 | Constituição da holding | @societario | {{PRAZO2}} | Pendente |
| 3 | Integralização dos bens | @holding | {{PRAZO3}} | Pendente |
| 4 | Registro de imóveis | CRI competente | {{PRAZO4}} | Pendente |
| 5 | Doação de quotas | @holding | {{PRAZO5}} | Pendente |
| 6 | Registro de alteração na Junta | @societario | {{PRAZO6}} | Pendente |
| 7 | Recolhimento do ITCMD | @fiscal | {{PRAZO7}} | Pendente |
| 8 | Atualização das DIRPFs | @fiscal | {{PRAZO8}} | Pendente |
| 9 | Início da escrituração contábil | @escrituracao | {{PRAZO9}} | Pendente |

---

## 9. RISCOS E RESSALVAS

### 9.1 Riscos Identificados
{{RISCOS}}

### 9.2 Ressalvas
1. Este parecer é de natureza técnico-contábil e não substitui assessoria jurídica especializada em direito de família e sucessões.
2. As simulações baseiam-se na legislação vigente em {{DATA_PARECER}}. Alterações legislativas (especialmente Reforma Tributária) podem impactar as projeções.
3. Os valores de mercado são estimativas e recomenda-se laudo de avaliação formal.
4. A economia tributária não deve ser o único fator na decisão — considerar aspectos familiares, patrimoniais e de governança.

---

## 10. CONCLUSÃO E RECOMENDAÇÃO

{{CONCLUSAO}}

---

Respeitosamente,

___________________________
**{{CONTADOR_NOME}}**
Contador — CRC {{CRC}}
{{ESCRITORIO_RAZAO_SOCIAL}}
{{ESCRITORIO_ENDERECO}}
{{ESCRITORIO_TELEFONE}} | {{ESCRITORIO_EMAIL}}
