# CONTROLE DE CERTIDÕES NEGATIVAS DE DÉBITO

**Empresa:** {{RAZAO_SOCIAL}}
**CNPJ:** {{CNPJ}}
**Data de Verificação:** {{DATA_VERIFICACAO}}
**Responsável:** {{CONTADOR_RESPONSAVEL}}

---

## 1. Certidões Federais

### 1.1 CND/CPEND — Receita Federal e PGFN

| Campo | Detalhe |
|-------|---------|
| Tipo | Certidão Negativa de Débitos Relativos aos Tributos Federais e à Dívida Ativa da União |
| Órgão | RFB / PGFN |
| Portal | [e-CAC](https://cav.receita.fazenda.gov.br) |
| Situação | {{SITUACAO_CND_FEDERAL}} |
| N° da Certidão | {{NUM_CND_FEDERAL}} |
| Data de Emissão | {{EMISSAO_CND_FEDERAL}} |
| Validade | {{VALIDADE_CND_FEDERAL}} (180 dias) |
| Observação | {{OBS_CND_FEDERAL}} |

**Pendências (se houver):**
{{PENDENCIAS_FEDERAL}}

### 1.2 CRF — Certificado de Regularidade do FGTS

| Campo | Detalhe |
|-------|---------|
| Tipo | Certificado de Regularidade do FGTS |
| Órgão | Caixa Econômica Federal |
| Portal | [Conectividade Social / CRF Web](https://consulta-crf.caixa.gov.br) |
| Situação | {{SITUACAO_CRF}} |
| N° do Certificado | {{NUM_CRF}} |
| Data de Emissão | {{EMISSAO_CRF}} |
| Validade | {{VALIDADE_CRF}} (30 dias) |
| Observação | {{OBS_CRF}} |

**Pendências (se houver):**
{{PENDENCIAS_FGTS}}

### 1.3 CNDT — Certidão Negativa de Débitos Trabalhistas

| Campo | Detalhe |
|-------|---------|
| Tipo | Certidão Negativa de Débitos Trabalhistas |
| Órgão | Tribunal Superior do Trabalho (TST) |
| Portal | [CNDT](https://www.tst.jus.br/certidao) |
| Situação | {{SITUACAO_CNDT}} |
| N° da Certidão | {{NUM_CNDT}} |
| Data de Emissão | {{EMISSAO_CNDT}} |
| Validade | {{VALIDADE_CNDT}} (180 dias) |
| Observação | {{OBS_CNDT}} |

---

## 2. Certidões Estaduais

### 2.1 CND Estadual — SEFAZ

| Campo | Detalhe |
|-------|---------|
| Tipo | Certidão Negativa de Débitos Estaduais (ICMS e outros) |
| Órgão | {{SEFAZ_UF}} |
| UF | {{UF}} |
| Portal | {{PORTAL_SEFAZ}} |
| Situação | {{SITUACAO_CND_ESTADUAL}} |
| N° da Certidão | {{NUM_CND_ESTADUAL}} |
| Data de Emissão | {{EMISSAO_CND_ESTADUAL}} |
| Validade | {{VALIDADE_CND_ESTADUAL}} |
| Observação | {{OBS_CND_ESTADUAL}} |

**Pendências (se houver):**
{{PENDENCIAS_ESTADUAL}}

---

## 3. Certidões Municipais

### 3.1 CND Municipal — Prefeitura

| Campo | Detalhe |
|-------|---------|
| Tipo | Certidão Negativa de Débitos Municipais (ISS, IPTU, taxas) |
| Órgão | Prefeitura de {{MUNICIPIO}} |
| Portal | {{PORTAL_PREFEITURA}} |
| Situação | {{SITUACAO_CND_MUNICIPAL}} |
| N° da Certidão | {{NUM_CND_MUNICIPAL}} |
| Data de Emissão | {{EMISSAO_CND_MUNICIPAL}} |
| Validade | {{VALIDADE_CND_MUNICIPAL}} |
| Observação | {{OBS_CND_MUNICIPAL}} |

**Pendências (se houver):**
{{PENDENCIAS_MUNICIPAL}}

---

## 4. Quadro Resumo

| Certidão | Órgão | Situação | Validade | Alerta |
|----------|-------|----------|----------|--------|
| CND Federal (RFB/PGFN) | Receita Federal | {{SITUACAO_CND_FEDERAL}} | {{VALIDADE_CND_FEDERAL}} | {{ALERTA_FEDERAL}} |
| CRF (FGTS) | CEF | {{SITUACAO_CRF}} | {{VALIDADE_CRF}} | {{ALERTA_CRF}} |
| CNDT (Trabalhista) | TST | {{SITUACAO_CNDT}} | {{VALIDADE_CNDT}} | {{ALERTA_CNDT}} |
| CND Estadual | {{SEFAZ_UF}} | {{SITUACAO_CND_ESTADUAL}} | {{VALIDADE_CND_ESTADUAL}} | {{ALERTA_ESTADUAL}} |
| CND Municipal | Prefeitura {{MUNICIPIO}} | {{SITUACAO_CND_MUNICIPAL}} | {{VALIDADE_CND_MUNICIPAL}} | {{ALERTA_MUNICIPAL}} |

### Legendas de Alerta
- **OK** — Certidão válida, sem pendências
- **ATENÇÃO** — Certidão vence nos próximos 30 dias
- **VENCIDA** — Certidão vencida, necessita renovação
- **POSITIVA** — Existem débitos pendentes, necessita regularização
- **POSITIVA COM EFEITO DE NEGATIVA** — Débitos com exigibilidade suspensa

---

## 5. Ações Necessárias

| # | Certidão | Ação | Responsável | Prazo | Status |
|---|----------|------|-----------|-------|--------|
| {{NUM_ACAO}} | {{CERTIDAO_ACAO}} | {{DESCRICAO_ACAO}} | {{RESPONSAVEL_ACAO}} | {{PRAZO_ACAO}} | {{STATUS_ACAO}} |

---

## 6. Histórico de Verificações

| Data | Verificado por | Federal | CRF | CNDT | Estadual | Municipal |
|------|---------------|---------|-----|------|----------|-----------|
| {{DATA_HIST}} | {{VERIFICADOR}} | {{STATUS_FED_HIST}} | {{STATUS_CRF_HIST}} | {{STATUS_CNDT_HIST}} | {{STATUS_EST_HIST}} | {{STATUS_MUN_HIST}} |

---

## Observações
{{OBSERVACOES}}

---
**Elaborado por:** {{CONTADOR_NOME}} — CRC {{CRC}}
**Data:** {{DATA_ELABORACAO}}
