# Task: Apuração de Impostos

## Metadata
- id: apuracao-impostos
- agent: @fiscal
- type: execution
- category: escrituracao
- priority: critical

## Objetivo
Calcular todos os tributos devidos pelo cliente no período, gerar guias de recolhimento e garantir o cumprimento das obrigações principais dentro dos prazos legais.

## Pré-condições
- [ ] Escrituração fiscal do mês concluída (escrituracao-fiscal.md)
- [ ] Escrituração contábil do mês concluída (escrituracao-contabil.md)
- [ ] Regime tributário do cliente definido
- [ ] Faturamento e movimentação do período apurados

## Passos

### 1. Apuração — Simples Nacional (se aplicável)
- [ ] Calcular RBT12 (Receita Bruta dos últimos 12 meses)
- [ ] Identificar faixa e alíquota efetiva na tabela do Anexo
- [ ] Calcular fator R se Anexo V (folha ÷ RBT12)
- [ ] Se fator R >= 28%, reclassificar para Anexo III
- [ ] Aplicar: Receita mensal x alíquota efetiva
- [ ] Segregar receitas por atividade (se múltiplos anexos)
- [ ] Gerar DAS via PGDAS-D
- [ ] Verificar sublimite estadual para ICMS/ISS

### 2. Apuração — Lucro Presumido (se aplicável)
- [ ] IRPJ trimestral: faturamento x presunção x 15% (+ adicional 10%)
- [ ] CSLL trimestral: faturamento x presunção x 9%
- [ ] PIS mensal: faturamento x 0,65% (cumulativo)
- [ ] COFINS mensal: faturamento x 3% (cumulativo)
- [ ] ISS mensal: base de cálculo x alíquota municipal (2% a 5%)
- [ ] ICMS mensal: débitos - créditos (se comércio/indústria)
- [ ] Gerar DARFs com códigos corretos

### 3. Apuração — Lucro Real (se aplicável)
- [ ] Apurar lucro contábil do período
- [ ] Elaborar Parte A do LALUR (adições e exclusões)
- [ ] Elaborar Parte B do LALUR (controle de prejuízos e valores diferidos)
- [ ] Calcular IRPJ: lucro real x 15% + adicional 10%
- [ ] Calcular CSLL: base x 9%
- [ ] PIS mensal: 1,65% - créditos (não-cumulativo)
- [ ] COFINS mensal: 7,6% - créditos (não-cumulativo)
- [ ] Compensar prejuízos fiscais (limite 30% do lucro)
- [ ] Gerar DARFs com códigos corretos

### 4. Apuração — Encargos Trabalhistas
- [ ] INSS patronal: 20% sobre folha (ou desoneração, se aplicável)
- [ ] RAT ajustado pelo FAP
- [ ] Terceiros (Sistema S, INCRA, SEBRAE, salário-educação)
- [ ] FGTS: 8% sobre remuneração de cada empregado
- [ ] IRRF sobre salários (tabela progressiva)
- [ ] Gerar GPS/DARF Previdenciário e GRF/FGTS

### 5. Apuração — Retenções
- [ ] IRRF sobre serviços tomados (1%, 1,5%, etc.)
- [ ] PIS/COFINS/CSLL retidos (4,65% — Lei 10.833/2003)
- [ ] ISS retido na fonte
- [ ] INSS retido (11% sobre serviços de cessão de mão-de-obra)
- [ ] Abater retenções sofridas dos impostos a pagar

### 6. Geração de Guias
- [ ] Gerar DAS (Simples Nacional)
- [ ] Gerar DARFs (IRPJ, CSLL, PIS, COFINS, IRRF)
- [ ] Gerar GARE/GNRE (ICMS)
- [ ] Gerar guia ISS municipal
- [ ] Gerar GPS/DARF Previdenciário
- [ ] Gerar GRF (FGTS)
- [ ] Conferir datas de vencimento de cada guia

## Output
- Mapa de apuração de impostos do período
- Guias de recolhimento geradas (DAS, DARF, GARE, GPS, GRF)
- Memória de cálculo de cada tributo
- Relatório de retenções sofridas e efetuadas
- Calendário de vencimentos do mês

## Próximo Passo
Encaminhar para @verificador executar `revisar-calculos.md` e `verificar-aliquotas.md`. Após verificação, submeter ao @reviewer e checkpoint do contador humano.
