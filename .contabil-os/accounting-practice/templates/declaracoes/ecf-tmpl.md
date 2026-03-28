# ECF — ESCRITURAÇÃO CONTÁBIL FISCAL

**Empresa:** {{RAZAO_SOCIAL}}
**CNPJ:** {{CNPJ}}
**Ano-Calendário:** {{ANO_CALENDARIO}}
**Prazo de Entrega:** último dia útil de julho do ano seguinte
**Fundamentação:** IN RFB 2.004/2021 (e alterações)

---

## 1. Dados de Identificação

| Campo | Valor |
|-------|-------|
| Razão Social | {{RAZAO_SOCIAL}} |
| CNPJ | {{CNPJ}} |
| Regime de Tributação | {{REGIME_TRIBUTARIO}} |
| Qualificação PJ | {{QUALIFICACAO_PJ}} |
| Forma de Apuração | {{FORMA_APURACAO}} (Trimestral / Anual / Estimativa) |
| Período | {{DATA_INICIO}} a {{DATA_FIM}} |
| Situação Especial | {{SITUACAO_ESPECIAL}} |
| Hash da ECD Recuperada | {{HASH_ECD}} |

---

## 2. Checklist por Bloco

### Bloco 0 — Abertura e Identificação
- [ ] Registro 0000 — Dados da empresa preenchidos
- [ ] Registro 0010 — Parâmetros de tributação configurados
- [ ] Registro 0020 — Parâmetros complementares (se Lucro Real)
- [ ] Registro 0030 — Dados cadastrais atualizados
- [ ] Registro 0035 — Identificação das SCP (se houver)

### Bloco C — Informações Recuperadas da ECD
- [ ] ECD do período recuperada com sucesso
- [ ] Saldos contábeis importados e conferidos
- [ ] Plano de contas recuperado
- [ ] Mapeamento plano referencial conferido

### Bloco E — Informações Recuperadas da ECF Anterior
- [ ] ECF do ano anterior recuperada (se houver)
- [ ] Saldos de prejuízo fiscal transportados
- [ ] Base negativa de CSLL transportada
- [ ] Valores de depreciação acelerada/incentivada transportados

### Bloco J — Plano de Contas e Mapeamento
- [ ] Registro J050 — Plano de contas da entidade
- [ ] Registro J051 — Plano referencial mapeado corretamente
- [ ] Registro J100 — Balanço Patrimonial conferido
- [ ] Registro J150 — DRE conferida
- [ ] Valores consistentes com a ECD

### Bloco K — Saldos das Contas Contábeis e Referenciais
- [ ] Registro K155 — Saldos finais mapeados
- [ ] Registro K355 — Saldos finais das contas referenciais
- [ ] Cruzamento com Bloco J sem divergências

### Bloco L — Lucro Líquido (Lucro Real)
- [ ] Registro L100 — Balanço Patrimonial (se Lucro Real)
- [ ] Registro L200 — Método de avaliação do estoque
- [ ] Registro L210 — Informativo da composição de custos
- [ ] Registro L300 — DRE (se Lucro Real)

### Bloco M — LALUR / LACS (Lucro Real)
- [ ] Registro M010 — Identificação da conta (Parte A)
- [ ] Registro M300 — LALUR — adições
- [ ] Registro M300 — LALUR — exclusões
- [ ] Registro M300 — LALUR — compensações de prejuízo fiscal (limite 30%)
- [ ] Registro M350 — LACS — adições
- [ ] Registro M350 — LACS — exclusões
- [ ] Registro M350 — LACS — compensação base negativa CSLL (limite 30%)
- [ ] Registro M410 — Parte B (controle de valores)
- [ ] Saldos da Parte B transportados corretamente

### Bloco N — Cálculo do IRPJ e CSLL (Lucro Real)
- [ ] Registro N500 — Base de cálculo IRPJ (trimestral)
- [ ] Registro N600 — IRPJ — demonstração do imposto devido
- [ ] Registro N610 — IRPJ — deduções e compensações
- [ ] Registro N620 — IRPJ — apuração final
- [ ] Registro N630 — CSLL — base de cálculo
- [ ] Registro N660 — CSLL — apuração final
- [ ] Conferir adicional de 10% sobre excedente

### Bloco P — Lucro Presumido
- [ ] Registro P100 — Balanço Patrimonial (se Presumido com livro contábil)
- [ ] Registro P130 — Demonstração das receitas (por trimestre)
- [ ] Registro P200 — IRPJ Lucro Presumido
- [ ] Registro P300 — CSLL Lucro Presumido
- [ ] Registro P400 — IRPJ — deduções
- [ ] Registro P500 — CSLL — deduções
- [ ] Percentuais de presunção corretos por atividade

### Bloco T — Lucro Arbitrado (se aplicável)
- [ ] Registro T120 — Apuração IRPJ Lucro Arbitrado
- [ ] Registro T150 — Apuração CSLL Lucro Arbitrado

### Bloco U — Imunes e Isentas (se aplicável)
- [ ] Registro U100 — Balanço Patrimonial
- [ ] Registro U150 — DRE
- [ ] Registro U180 — Cálculo do IRPJ
- [ ] Registro U182 — Cálculo da CSLL

### Bloco X — Informações Econômicas
- [ ] Registro X280 — Atividades incentivadas (se houver)
- [ ] Registro X300 — Operações com exterior
- [ ] Registro X320 — Operações com PJ interposta
- [ ] Registro X340 — Participações no exterior
- [ ] Registro X390 — Origem e aplicação de recursos (se obrigatório)

### Bloco Y — Informações Gerais
- [ ] Registro Y520 — Pagamentos/recebimentos do exterior
- [ ] Registro Y540 — Discriminação da receita de vendas (se > R$ 78MM)
- [ ] Registro Y570 — Demonstrativo do imposto de renda retido na fonte
- [ ] Registro Y600 — Identificação de sócios e titular
- [ ] Registro Y612 — Rendimentos de dirigentes e conselheiros
- [ ] Registro Y620 — Participações avaliadas pelo MEP
- [ ] Registro Y630 — Fundos de investimento
- [ ] Registro Y671 — Outras informações (REFIS, PAES, etc.)
- [ ] Registro Y680 — Meses em que a receita superou R$ 20.000

---

## 3. Validação e Transmissão

### Pré-Validação
- [ ] Arquivo gerado no formato TXT conforme leiaute vigente
- [ ] PVA ECF — última versão instalada
- [ ] Importação sem erros
- [ ] Advertências analisadas e tratadas
- [ ] Cruzamento ECD x ECF sem divergências

### Assinatura e Transmissão
- [ ] Certificado digital do contador válido
- [ ] Certificado digital do responsável legal válido
- [ ] Assinatura aplicada
- [ ] Transmissão via ReceitaNet
- [ ] Recibo: {{NUMERO_RECIBO}}
- [ ] Data: {{DATA_TRANSMISSAO}}

---

## 4. Observações
{{OBSERVACOES}}

---
**Responsável Técnico:** {{CONTADOR_NOME}} — CRC {{CRC}}
**Data de Elaboração:** {{DATA_ELABORACAO}}
