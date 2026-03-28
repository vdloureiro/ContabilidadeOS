# eSocial — CHECKLIST DE EVENTOS

**Empresa:** {{RAZAO_SOCIAL}}
**CNPJ:** {{CNPJ}}
**Competência:** {{MES}}/{{ANO}}
**Grupo do eSocial:** {{GRUPO_ESOCIAL}}
**Versão do Leiaute:** {{VERSAO_LEIAUTE}}

---

## 1. Eventos de Tabelas (Grupo S-1xxx)

Eventos de tabelas devem ser enviados **antes** dos eventos não periódicos e periódicos.

| Evento | Código | Status | Protocolo | Observação |
|--------|--------|--------|-----------|------------|
| Informações do Empregador | S-1000 | {{STATUS_S1000}} | {{PROT_S1000}} | {{OBS_S1000}} |
| Estabelecimentos/Obras | S-1005 | {{STATUS_S1005}} | {{PROT_S1005}} | {{OBS_S1005}} |
| Rubricas | S-1010 | {{STATUS_S1010}} | {{PROT_S1010}} | {{OBS_S1010}} |
| Lotações Tributárias | S-1020 | {{STATUS_S1020}} | {{PROT_S1020}} | {{OBS_S1020}} |
| Cargos/Empregos Públicos | S-1030 | {{STATUS_S1030}} | {{PROT_S1030}} | {{OBS_S1030}} |
| Funções/Cargos em Comissão | S-1035 | {{STATUS_S1035}} | {{PROT_S1035}} | {{OBS_S1035}} |
| Horários/Turnos de Trabalho | S-1050 | {{STATUS_S1050}} | {{PROT_S1050}} | {{OBS_S1050}} |
| Ambientes de Trabalho | S-1060 | {{STATUS_S1060}} | {{PROT_S1060}} | {{OBS_S1060}} |
| Processos Administrativos/Judiciais | S-1070 | {{STATUS_S1070}} | {{PROT_S1070}} | {{OBS_S1070}} |
| Operadores Portuários | S-1080 | {{STATUS_S1080}} | {{PROT_S1080}} | {{OBS_S1080}} |

---

## 2. Eventos Não Periódicos (Grupo S-2xxx)

Eventos com prazo de envio vinculado à ocorrência do fato.

### 2.1 Admissões

| Evento | Código | Empregado | Data | Status | Protocolo |
|--------|--------|-----------|------|--------|-----------|
| Admissão | S-2200 | {{NOME_ADM}} | {{DATA_ADM}} | {{STATUS_ADM}} | {{PROT_ADM}} |
| Admissão Preliminar | S-2190 | {{NOME_PRELIM}} | {{DATA_PRELIM}} | {{STATUS_PRELIM}} | {{PROT_PRELIM}} |

**Prazo:** Até o dia anterior ao início da prestação de serviços (S-2190) ou até o dia 15 do mês subsequente (S-2200).

### 2.2 Alterações Contratuais e Cadastrais

| Evento | Código | Empregado | Data | Status | Protocolo |
|--------|--------|-----------|------|--------|-----------|
| Alteração Contratual | S-2206 | {{NOME_ALT_CONTR}} | {{DATA_ALT_CONTR}} | {{STATUS_ALT_CONTR}} | {{PROT_ALT_CONTR}} |
| Alteração Cadastral | S-2205 | {{NOME_ALT_CAD}} | {{DATA_ALT_CAD}} | {{STATUS_ALT_CAD}} | {{PROT_ALT_CAD}} |

### 2.3 Afastamentos

| Evento | Código | Empregado | Início | Término | Motivo | Status | Protocolo |
|--------|--------|-----------|--------|---------|--------|--------|-----------|
| Afastamento Temporário | S-2230 | {{NOME_AFAST}} | {{INICIO_AFAST}} | {{FIM_AFAST}} | {{MOTIVO_AFAST}} | {{STATUS_AFAST}} | {{PROT_AFAST}} |

### 2.4 Desligamentos

| Evento | Código | Empregado | Data | Motivo | Status | Protocolo |
|--------|--------|-----------|------|--------|--------|-----------|
| Desligamento | S-2299 | {{NOME_DESL}} | {{DATA_DESL}} | {{MOTIVO_DESL}} | {{STATUS_DESL}} | {{PROT_DESL}} |
| Término TSVE | S-2399 | {{NOME_TSVE}} | {{DATA_TSVE}} | {{MOTIVO_TSVE}} | {{STATUS_TSVE}} | {{PROT_TSVE}} |

**Prazo Desligamento:** Até 10 dias corridos após a data do desligamento.

### 2.5 Outros Eventos Não Periódicos

| Evento | Código | Status | Protocolo | Observação |
|--------|--------|--------|-----------|------------|
| CAT (Comunicação de Acidente) | S-2210 | {{STATUS_CAT}} | {{PROT_CAT}} | {{OBS_CAT}} |
| Monitoramento de Saúde (ASO) | S-2220 | {{STATUS_ASO}} | {{PROT_ASO}} | {{OBS_ASO}} |
| Condições Ambientais de Trabalho | S-2240 | {{STATUS_COND}} | {{PROT_COND}} | {{OBS_COND}} |
| Reintegração | S-2298 | {{STATUS_REINT}} | {{PROT_REINT}} | {{OBS_REINT}} |

---

## 3. Eventos Periódicos (Grupo S-1200 a S-1299)

Eventos com prazo de envio até o **dia 15 do mês seguinte** à competência.

| Evento | Código | Status | Protocolo | Observação |
|--------|--------|--------|-----------|------------|
| Remuneração do Trabalhador (CLT) | S-1200 | {{STATUS_S1200}} | {{PROT_S1200}} | {{OBS_S1200}} |
| Remuneração RPPS | S-1202 | {{STATUS_S1202}} | {{PROT_S1202}} | {{OBS_S1202}} |
| Pagamentos de Rendimentos | S-1210 | {{STATUS_S1210}} | {{PROT_S1210}} | {{OBS_S1210}} |
| Contribuição Sindical Patronal | S-1260 | {{STATUS_S1260}} | {{PROT_S1260}} | {{OBS_S1260}} |
| Comercialização Produção Rural PF | S-1270 | {{STATUS_S1270}} | {{PROT_S1270}} | {{OBS_S1270}} |
| Aquisição de Produção Rural | S-1280 | {{STATUS_S1280}} | {{PROT_S1280}} | {{OBS_S1280}} |
| Fechamento dos Eventos Periódicos | S-1299 | {{STATUS_S1299}} | {{PROT_S1299}} | {{OBS_S1299}} |

---

## 4. Totalizadores (Retornos do eSocial)

| Evento | Código | Verificação |
|--------|--------|------------|
| Totalizador Contribuinte | S-5001 | {{VERIF_S5001}} |
| Totalizador IRRF | S-5002 | {{VERIF_S5002}} |
| Totalizador FGTS | S-5003 | {{VERIF_S5003}} |
| Totalizador Contribuições Sociais | S-5011 | {{VERIF_S5011}} |
| Totalizador IRRF Consolidado | S-5012 | {{VERIF_S5012}} |
| Totalizador FGTS Consolidado | S-5013 | {{VERIF_S5013}} |

---

## 5. Resumo da Competência

| Item | Quantidade | Status |
|------|-----------|--------|
| Admissões | {{QTD_ADMISSOES}} | {{STATUS_ADMISSOES}} |
| Desligamentos | {{QTD_DESLIGAMENTOS}} | {{STATUS_DESLIGAMENTOS}} |
| Afastamentos | {{QTD_AFASTAMENTOS}} | {{STATUS_AFASTAMENTOS}} |
| Remunerações enviadas | {{QTD_REMUNERACOES}} | {{STATUS_REMUNERACOES}} |
| Inconsistências pendentes | {{QTD_INCONSISTENCIAS}} | {{STATUS_INCONSISTENCIAS}} |
| **Fechamento (S-1299)** | — | **{{STATUS_FECHAMENTO}}** |

---

## Observações
{{OBSERVACOES}}

---
**Elaborado por:** {{CONTADOR_NOME}} — CRC {{CRC}}
**Data:** {{DATA_ELABORACAO}}
