# Task: Revisar Consistência Contábil

## Metadata
- id: revisar-consistencia
- agent: @reviewer
- type: review
- category: revisao
- priority: alta
- severity: WARN

## Objetivo
Verificar a consistência geral da escrituração contábil e das demonstrações, garantindo que o princípio da partida dobrada foi observado, que os saldos são coerentes entre períodos e que não há inconsistências lógicas ou matemáticas.

## Pré-condições
- [ ] Escrituração contábil do período concluída
- [ ] Balancete de verificação gerado
- [ ] Demonstrações contábeis em elaboração ou concluídas
- [ ] Agente @reviewer ativo

## Passos

### 1. Partida Dobrada
- [ ] Total de débitos = Total de créditos em TODOS os lançamentos
- [ ] Nenhum lançamento com apenas débito ou apenas crédito
- [ ] Balancete: soma dos saldos devedores = soma dos saldos credores
- [ ] Nenhum lançamento sem contrapartida

### 2. Consistência de Saldos
- [ ] Contas de ativo com saldo devedor (exceto retificadoras)
- [ ] Contas de passivo com saldo credor (exceto retificadoras)
- [ ] Patrimônio Líquido: saldo credor (ou devedor se prejuízo)
- [ ] Receitas: saldo credor
- [ ] Despesas: saldo devedor
- [ ] Nenhuma conta patrimonial com saldo invertido sem justificativa

### 3. Consistência entre Demonstrações
- [ ] Lucro/Prejuízo da DRE = Variação do PL no Balanço (excluindo transações com sócios)
- [ ] Saldo final de caixa na DFC = Caixa e equivalentes no BP
- [ ] Variação das contas do BP confere com movimentação na DFC
- [ ] Notas explicativas conferem com valores das demonstrações

### 4. Consistência Temporal
- [ ] Saldo inicial do período = Saldo final do período anterior
- [ ] Nenhuma descontinuidade entre meses
- [ ] Comparativo com exercício anterior coerente
- [ ] Variações significativas (>20%) identificadas e justificadas

### 5. Conciliações
- [ ] Saldo contábil de bancos = Saldo do extrato (conciliado)
- [ ] Saldo de fornecedores confere com relatório de contas a pagar
- [ ] Saldo de clientes confere com relatório de contas a receber
- [ ] Saldo de impostos a pagar confere com guias geradas
- [ ] Saldo de salários a pagar confere com folha de pagamento

### 6. Integridade dos Dados
- [ ] Lançamentos em ordem cronológica
- [ ] Todos os lançamentos têm histórico descritivo
- [ ] Todos os lançamentos têm documento suporte referenciado
- [ ] Não há lançamentos duplicados
- [ ] Não há lançamentos com data fora do período
- [ ] Plano de contas sem contas órfãs ou obsoletas em uso

### 7. Testes de Razoabilidade
- [ ] Despesa de depreciação proporcional ao imobilizado bruto
- [ ] Provisão de férias proporcional à folha e antiguidade
- [ ] 13º proporcional ao número de meses trabalhados
- [ ] FGTS proporcional à folha de pagamento
- [ ] Impostos proporcionais ao faturamento (margem esperada)

## Output
- Relatório de consistência contábil
- Status: CONSISTENTE / INCONSISTÊNCIAS DETECTADAS
- Lista de inconsistências com severidade (WARN/INFO)
- Recomendações de ajuste

## Próximo Passo
Se CONSISTENTE, trabalho aprovado nesta etapa. Se INCONSISTÊNCIAS DETECTADAS (WARN), alertar o agente responsável e recomendar correções antes da aprovação final do contador humano.
