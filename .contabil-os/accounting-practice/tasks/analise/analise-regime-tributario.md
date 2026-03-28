# Task: Análise Comparativa de Regime Tributário

## Metadata
- id: analise-regime-tributario
- agent: @strategist
- type: analysis
- category: analise
- priority: critical

## Objetivo
Realizar análise comparativa completa entre os regimes tributários disponíveis (Simples Nacional, Lucro Presumido e Lucro Real) para determinar o regime mais vantajoso para o cliente, considerando carga tributária total, custos de compliance e projeções futuras.

## Pré-condições
- [ ] Ficha do cliente preenchida (ficha-cliente.md)
- [ ] Faturamento dos últimos 12 meses disponível
- [ ] CNAE principal e secundários identificados
- [ ] Folha de pagamento mensal conhecida
- [ ] Projeção de faturamento para próximos 12 meses

## Passos

### 1. Coleta de Dados Base
- [ ] Faturamento bruto mensal (últimos 12 meses)
- [ ] Faturamento acumulado nos últimos 12 meses (RBT12)
- [ ] Folha de pagamento mensal (incluindo encargos)
- [ ] Despesas operacionais mensais
- [ ] Custos de mercadorias/serviços
- [ ] Receitas por tipo (comércio, indústria, serviços)
- [ ] Margem de lucro efetiva

### 2. Simulação — Simples Nacional
- [ ] Verificar elegibilidade (limite R$ 4,8 milhões RBT12)
- [ ] Verificar se CNAE não é impeditivo (LC 123/2006, art. 17)
- [ ] Identificar Anexo correto (I a V)
- [ ] Calcular fator R (folha/RBT12) para Anexo V → possível Anexo III
- [ ] Aplicar tabela progressiva com dedução
- [ ] Calcular alíquota efetiva mensal
- [ ] Totalizar carga tributária anual
- [ ] Considerar sublimite estadual para ICMS/ISS (R$ 3,6 milhões)

### 3. Simulação — Lucro Presumido
- [ ] Aplicar percentuais de presunção por atividade (8%, 16%, 32%)
- [ ] Calcular IRPJ: base presumida x 15% + adicional 10% (excedente R$ 20k/mês)
- [ ] Calcular CSLL: base presumida x 9%
- [ ] Calcular PIS: 0,65% sobre faturamento (cumulativo)
- [ ] Calcular COFINS: 3% sobre faturamento (cumulativo)
- [ ] Calcular ISS ou ICMS conforme atividade
- [ ] Calcular INSS patronal (20% + RAT + terceiros)
- [ ] Totalizar carga tributária anual

### 4. Simulação — Lucro Real
- [ ] Apurar lucro contábil (receitas - custos - despesas)
- [ ] Aplicar adições e exclusões do LALUR
- [ ] Calcular IRPJ: 15% + adicional 10% sobre lucro real
- [ ] Calcular CSLL: 9% sobre base de cálculo
- [ ] Calcular PIS: 1,65% (não-cumulativo, com créditos)
- [ ] Calcular COFINS: 7,6% (não-cumulativo, com créditos)
- [ ] Estimar créditos de PIS/COFINS sobre insumos
- [ ] Calcular INSS patronal (20% + RAT + terceiros)
- [ ] Totalizar carga tributária anual

### 5. Análise Comparativa
- [ ] Montar quadro comparativo dos três regimes
- [ ] Comparar carga tributária total (valor e percentual sobre faturamento)
- [ ] Comparar custo de compliance (obrigações acessórias, honorários)
- [ ] Avaliar complexidade operacional de cada regime
- [ ] Considerar benefícios não tributários (licitações, créditos de ICMS)
- [ ] Projetar cenários: pessimista, realista e otimista

### 6. Recomendação
- [ ] Indicar regime recomendado com justificativa
- [ ] Quantificar economia estimada vs regime atual
- [ ] Listar riscos e ressalvas
- [ ] Definir timeline para migração (se aplicável)
- [ ] Sinalizar prazo para opção (janeiro de cada ano, ou início de atividade)

## Output
- Relatório comparativo de regimes tributários
- Planilha de simulação com memória de cálculo
- Recomendação fundamentada com economia estimada
- Timeline de implementação

## Próximo Passo
Submeter ao checkpoint do contador humano. Se aprovado, encaminhar para `analise-enquadramento.md` e `planejamento-tributario.md`.
