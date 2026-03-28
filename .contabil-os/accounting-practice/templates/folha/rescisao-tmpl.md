# CÁLCULO DE RESCISÃO CONTRATUAL

**Empresa:** {{RAZAO_SOCIAL}}
**CNPJ:** {{CNPJ}}

---

## 1. Dados do Empregado

| Campo | Valor |
|-------|-------|
| Nome | {{NOME_EMPREGADO}} |
| CPF | {{CPF_EMPREGADO}} |
| PIS/PASEP | {{PIS_EMPREGADO}} |
| CTPS | {{CTPS}} — Série {{SERIE}} |
| Cargo/Função | {{CARGO}} |
| Data de Admissão | {{DATA_ADMISSAO}} |
| Data de Aviso Prévio | {{DATA_AVISO}} |
| Data de Desligamento | {{DATA_DESLIGAMENTO}} |
| Tempo de Serviço | {{TEMPO_SERVICO}} (anos, meses e dias) |
| Último Salário | R$ {{ULTIMO_SALARIO}} |
| Média de Remuneração Variável | R$ {{MEDIA_VARIAVEL}} |
| Remuneração para Cálculo | R$ {{REMUNERACAO_CALCULO}} |

## 2. Tipo de Rescisão

- [ ] Dispensa sem Justa Causa (art. 477, CLT)
- [ ] Dispensa com Justa Causa (art. 482, CLT)
- [ ] Pedido de Demissão
- [ ] Rescisão por Acordo Mútuo (art. 484-A, CLT — Reforma Trabalhista)
- [ ] Término de Contrato por Prazo Determinado
- [ ] Rescisão Indireta (art. 483, CLT)
- [ ] Falecimento do Empregado
- [ ] Aposentadoria

**Tipo selecionado:** {{TIPO_RESCISAO}}

---

## 3. Verbas Rescisórias — Proventos

| Verba | Dias/Avos | Base (R$) | Valor (R$) |
|-------|-----------|-----------|-----------|
| Saldo de Salário | {{DIAS_TRABALHADOS}} dias | {{BASE_SALDO}} | {{SALDO_SALARIO}} |
| Aviso Prévio (trabalhado/indenizado) | {{DIAS_AVISO}} dias | {{BASE_AVISO}} | {{AVISO_PREVIO}} |
| Aviso Prévio Proporcional (art. 1°, Lei 12.506/11) | {{DIAS_PROPORCIONAL}} dias | {{BASE_AVISO}} | {{AVISO_PROPORCIONAL}} |
| 13° Salário Proporcional | {{AVOS_13}}/12 avos | {{BASE_13}} | {{DECIMO_TERCEIRO}} |
| 13° Salário — Diferença (se houver) | — | — | {{DIF_13}} |
| Férias Vencidas | {{PERIODOS_VENCIDOS}} período(s) | {{BASE_FERIAS}} | {{FERIAS_VENCIDAS}} |
| 1/3 Constitucional s/ Férias Vencidas | — | {{FERIAS_VENCIDAS}} | {{TERCO_VENCIDAS}} |
| Férias Proporcionais | {{AVOS_FERIAS}}/12 avos | {{BASE_FERIAS}} | {{FERIAS_PROPORCIONAIS}} |
| 1/3 Constitucional s/ Férias Proporcionais | — | {{FERIAS_PROPORCIONAIS}} | {{TERCO_PROPORCIONAIS}} |
| Horas Extras não Pagas | {{QTD_HE}} horas | {{VALOR_HORA_HE}} | {{TOTAL_HE}} |
| Comissões / Variáveis Pendentes | — | — | {{COMISSOES}} |
| **TOTAL PROVENTOS** | — | — | **{{TOTAL_PROVENTOS}}** |

---

## 4. Verbas Rescisórias — Descontos

| Verba | Base (R$) | Valor (R$) |
|-------|-----------|-----------|
| INSS Empregado | {{BASE_INSS}} | {{INSS_EMPREGADO}} |
| IRRF | {{BASE_IRRF}} | {{IRRF_RESCISAO}} |
| Aviso Prévio (não cumprido pelo empregado) | {{BASE_AVISO}} | {{DESC_AVISO}} |
| Adiantamento de 13° (se houver) | — | {{DESC_ADTO_13}} |
| Adiantamento Salarial | — | {{DESC_ADTO_SAL}} |
| Vale Transporte (proporcional) | — | {{DESC_VT}} |
| Outros Descontos Autorizados | — | {{OUTROS_DESCONTOS}} |
| **TOTAL DESCONTOS** | — | **{{TOTAL_DESCONTOS}}** |

---

## 5. Valor Líquido da Rescisão

| Descrição | Valor (R$) |
|-----------|-----------|
| Total Proventos | {{TOTAL_PROVENTOS}} |
| (-) Total Descontos | {{TOTAL_DESCONTOS}} |
| **VALOR LÍQUIDO A PAGAR** | **{{VALOR_LIQUIDO}}** |

---

## 6. FGTS Rescisório

| Descrição | Valor (R$) |
|-----------|-----------|
| Saldo FGTS na Conta Vinculada | {{SALDO_FGTS}} |
| FGTS sobre Verbas Rescisórias (8%) | {{FGTS_RESCISORIO}} |
| FGTS sobre 13° Proporcional (8%) | {{FGTS_13}} |
| **Multa FGTS (40% ou 20%)** | **{{MULTA_FGTS}}** |
| **Total FGTS a Depositar** | **{{TOTAL_FGTS_DEPOSITAR}}** |

**Observação sobre Acordo Mútuo (art. 484-A, CLT):**
- Aviso prévio: 50% (se indenizado)
- Multa FGTS: 20% (em vez de 40%)
- Movimentação FGTS: até 80% do saldo
- Sem direito a seguro-desemprego

---

## 7. Seguro-Desemprego

| Campo | Valor |
|-------|-------|
| Tem direito | {{DIREITO_SEGURO}} |
| Quantidade de parcelas | {{PARCELAS_SEGURO}} |
| Valor estimado da parcela | R$ {{VALOR_PARCELA_SEGURO}} |

---

## 8. Prazo para Pagamento

Conforme art. 477, § 6°, CLT: até **10 dias corridos** contados a partir do término do contrato.

| Data limite | {{DATA_LIMITE_PAGAMENTO}} |
|-------------|--------------------------|

---

## 9. Documentos para Entrega

- [ ] TRCT — Termo de Rescisão do Contrato de Trabalho
- [ ] Guia de Recolhimento Rescisório do FGTS (GRRF)
- [ ] Chave de Conectividade Social (para saque FGTS)
- [ ] Requerimento do Seguro-Desemprego (se aplicável)
- [ ] CTPS atualizada (baixa)
- [ ] Extrato analítico do FGTS
- [ ] Comprovante de pagamento das verbas rescisórias
- [ ] PPP — Perfil Profissiográfico Previdenciário (se exposição a agentes nocivos)
- [ ] ASO Demissional
- [ ] Informe de Rendimentos (para IRPF, se solicitado)

---

## Observações
{{OBSERVACOES}}

---
**Elaborado por:** {{CONTADOR_NOME}} — CRC {{CRC}}
**Data:** {{DATA_ELABORACAO}}
