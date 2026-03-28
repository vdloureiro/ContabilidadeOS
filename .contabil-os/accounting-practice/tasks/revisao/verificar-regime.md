# Task: Verificar Regime Tributário Aplicado

## Metadata
- id: verificar-regime
- agent: @verificador
- type: review
- category: revisao
- priority: critical
- severity: BLOCK

## Objetivo
Verificar se o regime tributário utilizado na apuração de impostos é efetivamente o regime correto do cliente, validando elegibilidade e opção vigente. Apurar impostos no regime errado gera recolhimento indevido ou a menor, com risco de autuação.

## Pré-condições
- [ ] Apuração de impostos realizada (apuracao-impostos.md)
- [ ] Ficha do cliente com regime tributário registrado
- [ ] Dados de faturamento atualizados
- [ ] Agente @verificador ativo

## Passos

### 1. Confirmar Regime Vigente
- [ ] Verificar opção registrada na RFB (e-CAC ou PGDAS-D)
- [ ] Conferir se a opção foi feita dentro do prazo legal (janeiro)
- [ ] Para Simples Nacional: consultar se empresa consta como optante no site
- [ ] Para Lucro Presumido/Real: verificar DCTF com código de receita correto
- [ ] Conferir se houve mudança de regime no exercício

### 2. Validar Elegibilidade Atual
- [ ] Simples Nacional:
  - [ ] RBT12 atual ainda abaixo de R$ 4,8 milhões
  - [ ] Nenhuma atividade impeditiva adicionada (novo CNAE)
  - [ ] Nenhum novo impedimento societário (sócio PJ, participação, etc.)
  - [ ] Sem exclusão de ofício comunicada pela RFB
- [ ] Lucro Presumido:
  - [ ] Faturamento acumulado abaixo de R$ 78 milhões
  - [ ] Nenhuma atividade obrigatória ao Lucro Real iniciada
- [ ] Lucro Real:
  - [ ] Verificar se é obrigatório ou optativo
  - [ ] Se optativo: confirmar que a opção foi mantida

### 3. Verificar Consistência na Apuração
- [ ] Os impostos foram calculados conforme o regime correto
- [ ] Códigos de receita dos DARFs correspondem ao regime
- [ ] PIS/COFINS: cumulativo (presumido) ou não-cumulativo (real) — CONFERIR
- [ ] IRPJ/CSLL: presunção ou lucro real — CONFERIR metodologia
- [ ] Simples: DAS gerado no PGDAS-D com dados corretos

### 4. Verificar Sublimites e Situações Especiais
- [ ] Simples Nacional: sublimite estadual para ICMS/ISS (R$ 3,6 milhões)
  - [ ] Se RBT12 > sublimite: ICMS/ISS deve ser recolhido fora do DAS
- [ ] Lucro Real: trimestral ou anual (estimativa mensal) — CONFERIR opção
- [ ] Empresa com atividades mistas: segregação correta por regime
- [ ] MEI: faturamento dentro do limite (R$ 81.000/ano)

### 5. Verificar Transição de Regime (se aplicável)
- [ ] Estoque de créditos tratado corretamente na mudança
- [ ] PIS/COFINS: créditos estornados ou aproveitados conforme regime
- [ ] ICMS: créditos transferidos ou estornados
- [ ] Saldos de prejuízos fiscais preservados (se saindo do Lucro Real)

### 6. Relatório de Verificação
- [ ] Regime registrado vs regime efetivamente aplicado: CONFERE / NÃO CONFERE
- [ ] Elegibilidade atual: ELEGÍVEL / NÃO ELEGÍVEL
- [ ] Consistência da apuração: CONSISTENTE / INCONSISTENTE
- [ ] Alertas de risco (proximidade de limites, exclusão iminente)

## Output
- Relatório de verificação de regime tributário
- Status: APROVADO / REPROVADO
- Alertas de risco (se próximo de limites ou com impedimentos)
- Recomendação de reanálise de regime (se necessário)

## Próximo Passo
Se APROVADO, encaminhar ao @reviewer para revisão de conformidade. Se REPROVADO, BLOQUEAR a apuração e escalar imediatamente ao contador humano — apuração no regime errado é erro grave.
