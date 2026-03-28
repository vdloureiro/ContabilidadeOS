# ECD — ESCRITURAÇÃO CONTÁBIL DIGITAL (SPED Contábil)

**Empresa:** {{RAZAO_SOCIAL}}
**CNPJ:** {{CNPJ}}
**Ano-Calendário:** {{ANO_CALENDARIO}}
**Prazo de Entrega:** último dia útil de maio do ano seguinte
**Fundamentação:** IN RFB 2.003/2021 (e alterações)

---

## 1. Dados de Identificação

| Campo | Valor |
|-------|-------|
| Razão Social | {{RAZAO_SOCIAL}} |
| CNPJ | {{CNPJ}} |
| UF | {{UF}} |
| Natureza do Livro | {{NATUREZA_LIVRO}} (G=Diário Geral, R=Resumido, A=Auxiliar, B=Balancetes Diários) |
| Finalidade | {{FINALIDADE}} (0=Original, 1=Substituta) |
| Período | {{DATA_INICIO}} a {{DATA_FIM}} |
| Situação Especial | {{SITUACAO_ESPECIAL}} (0=Normal, 1=Abertura, 2=Cisão, etc.) |
| Norma Contábil | {{NORMA_CONTABIL}} (NBC TG 1000 PME / NBC TG Completas) |

---

## 2. Bloco I — Lançamentos Contábeis

### Checklist de Preparação

- [ ] Plano de contas revisado e atualizado
- [ ] Todos os lançamentos do período escriturados
- [ ] Lançamentos de abertura registrados (se primeiro ano ECD)
- [ ] Lançamentos de encerramento do exercício registrados
- [ ] Conciliação bancária de todas as contas realizada
- [ ] Saldos iniciais conferidos com encerramento do exercício anterior
- [ ] Históricos dos lançamentos claros e informativos
- [ ] Partidas dobradas conferidas (D = C em todos os lançamentos)
- [ ] Lançamentos de depreciação/amortização registrados
- [ ] Provisões (férias, 13°, PCLD) contabilizadas
- [ ] Lançamentos de apuração de resultado efetuados

### Registro I050 — Plano de Contas

| Código | Descrição | Natureza | Tipo | Referencial SPED |
|--------|-----------|----------|------|-----------------|
| {{COD_CONTA}} | {{DESC_CONTA}} | {{NATUREZA}} | {{TIPO}} (S=Sintética, A=Analítica) | {{REF_SPED}} |

### Registro I150 — Saldos Periódicos

| Conta | Saldo Inicial (R$) | Débitos (R$) | Créditos (R$) | Saldo Final (R$) |
|-------|--------------------|--------------|--------------|--------------------|
| {{CONTA}} | {{SALDO_INICIAL}} | {{DEBITOS}} | {{CREDITOS}} | {{SALDO_FINAL}} |

---

## 3. Bloco J — Demonstrações Contábeis

### Checklist de Preparação

- [ ] Balanço Patrimonial elaborado e conferido
- [ ] DRE elaborada e conferida
- [ ] DMPL/DLPA elaborada (se aplicável)
- [ ] Notas Explicativas redigidas
- [ ] Lucro Líquido da DRE = variação do PL (consistência)
- [ ] Ativo = Passivo + PL (equação patrimonial)
- [ ] Saldos do BP conferem com balancete final
- [ ] Termo de abertura preenchido
- [ ] Termo de encerramento preenchido

### Registro J100 — Balanço Patrimonial
Verificar se os saldos do BP conferem com os registros I150.

### Registro J150 — DRE
Verificar se o resultado líquido é consistente com a apuração.

---

## 4. Bloco K — Conglomerados Econômicos (se aplicável)

- [ ] Identificação das empresas do grupo
- [ ] Plano de contas do conglomerado definido
- [ ] Saldos consolidados conferidos
- [ ] Eliminações intercompany realizadas

**Observação:** O Bloco K é obrigatório apenas para empresas obrigadas a apresentar demonstrações consolidadas.

---

## 5. Validação e Transmissão

### Pré-Validação
- [ ] Arquivo gerado no formato TXT conforme leiaute vigente
- [ ] PVA (Programa Validador e Assinador) — última versão instalada
- [ ] Importação no PVA sem erros
- [ ] Advertências analisadas e tratadas
- [ ] Relatório de validação sem pendências BLOCK

### Assinatura Digital
- [ ] Certificado digital A1/A3 do contador válido (CRC {{CRC}})
- [ ] Certificado digital A1/A3 do responsável legal válido
- [ ] Assinatura do contador aplicada
- [ ] Assinatura do responsável legal aplicada
- [ ] Ordem de assinatura correta (contador primeiro, depois responsável)

### Transmissão
- [ ] Transmissão via ReceitaNet
- [ ] Recibo de transmissão gerado e salvo
- [ ] Número do recibo: {{NUMERO_RECIBO}}
- [ ] Data da transmissão: {{DATA_TRANSMISSAO}}
- [ ] Cópia de segurança do arquivo transmitido armazenada

---

## 6. Observações
{{OBSERVACOES}}

---
**Responsável Técnico:** {{CONTADOR_NOME}} — CRC {{CRC}}
**Data de Elaboração:** {{DATA_ELABORACAO}}
