# Task: Conciliação Bancária

## Metadata
- id: conciliacao-bancaria
- agent: @escrituracao
- type: execution
- category: escrituracao
- priority: alta

## Objetivo
Realizar a conciliação bancária mensal, confrontando os registros contábeis com os extratos bancários para identificar e resolver divergências, garantindo a fidedignidade dos saldos patrimoniais.

## Pré-condições
- [ ] Extratos bancários do mês de todas as contas disponíveis
- [ ] Escrituração contábil do mês realizada (ou em andamento)
- [ ] Acesso ao razão da conta Bancos (subcontas por banco)
- [ ] Conciliação do mês anterior finalizada

## Passos

### 1. Preparação
- [ ] Listar todas as contas bancárias do cliente
- [ ] Obter extrato bancário completo do mês (com saldo inicial e final)
- [ ] Obter razão contábil da conta Bancos para o mesmo período
- [ ] Conferir saldo inicial: extrato vs contabilidade (deve ser igual)

### 2. Confrontação de Lançamentos
- [ ] Para cada lançamento no extrato, localizar correspondente na contabilidade
- [ ] Para cada lançamento contábil, localizar correspondente no extrato
- [ ] Marcar lançamentos conciliados (match perfeito: data, valor, natureza)
- [ ] Identificar lançamentos com diferença de data (timing)
- [ ] Identificar lançamentos com diferença de valor

### 3. Identificação de Divergências
- [ ] Lançamentos no extrato SEM correspondência contábil:
  - [ ] Débitos automáticos não registrados
  - [ ] Tarifas bancárias
  - [ ] IOF sobre operações
  - [ ] Rendimentos de aplicação
  - [ ] Transferências entre contas
  - [ ] Cheques compensados
- [ ] Lançamentos contábeis SEM correspondência no extrato:
  - [ ] Cheques emitidos não compensados
  - [ ] Depósitos em trânsito
  - [ ] Erros de lançamento contábil
  - [ ] Lançamentos em conta incorreta

### 4. Tratamento das Diferenças
- [ ] Registrar lançamentos contábeis faltantes (tarifas, IOF, rendimentos)
- [ ] Corrigir lançamentos com erro de valor ou classificação
- [ ] Estornar lançamentos indevidos
- [ ] Reclassificar lançamentos em conta errada
- [ ] Manter registro de cheques não compensados e depósitos em trânsito

### 5. Conferência Final
- [ ] Saldo contábil ajustado + pendências = Saldo do extrato
- [ ] Documentar todas as pendências remanescentes com justificativa
- [ ] Gerar relatório de conciliação assinável
- [ ] Comparar saldo final com mês anterior (coerência)

### 6. Comunicação ao Cliente
- [ ] Informar lançamentos não identificados para esclarecimento
- [ ] Solicitar comprovantes de operações sem documentação
- [ ] Alertar sobre tarifas excessivas ou movimentações atípicas

## Output
- Relatório de conciliação bancária por conta
- Lista de ajustes contábeis realizados
- Lista de pendências (cheques não compensados, depósitos em trânsito)
- Saldo conciliado final
- Alertas de movimentações atípicas (se houver)

## Próximo Passo
Informar @escrituracao que a conciliação está concluída para fechamento do balancete. Pendências não resolvidas devem ser escaladas ao contador humano.
