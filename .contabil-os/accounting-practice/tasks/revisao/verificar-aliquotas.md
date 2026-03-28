# Task: Verificar Alíquotas Aplicadas

## Metadata
- id: verificar-aliquotas
- agent: @verificador
- type: review
- category: revisao
- priority: critical
- severity: BLOCK

## Objetivo
Verificar se todas as alíquotas tributárias, previdenciárias e trabalhistas aplicadas nos cálculos estão corretas e atualizadas conforme a legislação vigente na data de referência. Alíquota incorreta invalida toda a apuração.

## Pré-condições
- [ ] Cálculos tributários realizados (apuracao-impostos.md ou processar-folha.md)
- [ ] Regime tributário do cliente definido
- [ ] Estado e município do cliente identificados
- [ ] Tabelas de alíquotas vigentes disponíveis
- [ ] Agente @verificador ativo

## Passos

### 1. Alíquotas Federais — IRPJ e CSLL
- [ ] IRPJ: 15% sobre lucro real/presumido — CONFERIR
- [ ] IRPJ adicional: 10% sobre excedente de R$ 20.000/mês — CONFERIR
- [ ] CSLL: 9% (regra geral) ou 15%/20% (instituições financeiras) — CONFERIR
- [ ] Percentuais de presunção do Lucro Presumido por atividade:
  - [ ] 8% comércio/indústria, 32% serviços, 16% transportes, 1,6% revenda combustível
- [ ] Verificar se percentuais aplicados correspondem à atividade do cliente

### 2. Alíquotas Federais — PIS e COFINS
- [ ] Regime cumulativo: PIS 0,65% e COFINS 3% — CONFERIR
- [ ] Regime não-cumulativo: PIS 1,65% e COFINS 7,6% — CONFERIR
- [ ] Alíquotas diferenciadas (monofásico): verificar por NCM do produto
- [ ] Alíquota zero: verificar se produto/serviço está na lista
- [ ] Retenção na fonte: PIS 0,65% + COFINS 3% + CSLL 1% = 4,65% — CONFERIR

### 3. Alíquotas do Simples Nacional (se aplicável)
- [ ] Anexo correto identificado (I a V)
- [ ] Faixa de faturamento correta na tabela
- [ ] Alíquota nominal da faixa — CONFERIR
- [ ] Parcela a deduzir da faixa — CONFERIR
- [ ] Percentual de repartição por tributo (IRPJ, CSLL, PIS, COFINS, CPP, ICMS/ISS)

### 4. Alíquotas Estaduais — ICMS
- [ ] Alíquota interna do estado do cliente — CONFERIR
- [ ] Alíquota interestadual (7% ou 12%) — CONFERIR conforme origem/destino
- [ ] DIFAL: diferencial de alíquota calculado corretamente
- [ ] MVA (Margem de Valor Agregado) para ST — CONFERIR por produto
- [ ] MVA ajustada para operações interestaduais
- [ ] Redução de base de cálculo (benefício fiscal) — CONFERIR percentual
- [ ] FCP (Fundo de Combate à Pobreza): alíquota do estado — CONFERIR

### 5. Alíquotas Municipais — ISS
- [ ] Alíquota de ISS do município do cliente (2% a 5%) — CONFERIR
- [ ] Subitem da lista de serviços (LC 116/2003) correto
- [ ] Local de incidência correto (sede do prestador vs local da prestação)
- [ ] ISS retido na fonte: alíquota conforme legislação municipal

### 6. Alíquotas Previdenciárias e Trabalhistas
- [ ] INSS empregado — tabela progressiva vigente — CONFERIR cada faixa
- [ ] INSS patronal: 20% — CONFERIR (ou CPRB se desonerada)
- [ ] RAT: 1%, 2% ou 3% conforme CNAE — CONFERIR
- [ ] FAP: fator multiplicador vigente — CONFERIR
- [ ] Terceiros: alíquota total por código FPAS — CONFERIR
- [ ] FGTS: 8% (ou 2% para aprendiz) — CONFERIR
- [ ] Multa FGTS: 40% (sem justa causa) ou 20% (acordo) — CONFERIR
- [ ] IRRF salários — tabela progressiva vigente — CONFERIR faixas e deduções

### 7. Relatório de Verificação
- [ ] Para cada alíquota: CORRETA / INCORRETA / DESATUALIZADA
- [ ] Para incorretas: indicar alíquota correta e fonte normativa
- [ ] Impacto financeiro da diferença
- [ ] Classificar: BLOCK (alíquota errada) / WARN (marginal)

## Output
- Relatório de verificação de alíquotas
- Status: APROVADO / REPROVADO
- Lista de alíquotas incorretas com correção e fonte legal
- Impacto financeiro estimado

## Próximo Passo
Se APROVADO, encaminhar ao @reviewer. Se REPROVADO, devolver ao agente de origem para recálculo com alíquotas corretas.
