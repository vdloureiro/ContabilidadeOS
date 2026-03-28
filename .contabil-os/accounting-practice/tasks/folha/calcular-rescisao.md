# Task: Calcular Rescisão de Contrato de Trabalho

## Metadata
- id: calcular-rescisao
- agent: @folha
- type: execution
- category: folha
- priority: critical

## Objetivo
Calcular todas as verbas rescisórias devidas ao empregado conforme o tipo de rescisão, respeitando a CLT, jurisprudência e convenção coletiva aplicável, dentro do prazo legal de 10 dias corridos (art. 477, par. 6º, CLT).

## Pré-condições
- [ ] Tipo de rescisão definido (comunicação do cliente)
- [ ] Ficha cadastral do empregado atualizada
- [ ] Histórico salarial completo
- [ ] Registro de férias gozadas e períodos aquisitivos
- [ ] Convenção/acordo coletivo vigente
- [ ] Data do aviso prévio (se aplicável)

## Passos

### 1. Identificar Tipo de Rescisão
- [ ] Sem justa causa (iniciativa do empregador)
- [ ] Por justa causa (art. 482, CLT)
- [ ] Pedido de demissão (iniciativa do empregado)
- [ ] Rescisão por acordo mútuo (art. 484-A, CLT — Reforma Trabalhista)
- [ ] Término de contrato por prazo determinado
- [ ] Rescisão indireta (art. 483, CLT)
- [ ] Falecimento do empregado
- [ ] Aposentadoria

### 2. Calcular Saldo de Salário
- [ ] Dias trabalhados no mês da rescisão
- [ ] Saldo = (salário ÷ 30) x dias trabalhados
- [ ] Incluir horas extras, comissões e adicionais proporcionais

### 3. Calcular Aviso Prévio
- [ ] Aviso prévio trabalhado ou indenizado
- [ ] Dias de aviso: 30 dias + 3 dias por ano de serviço (máximo 90 dias)
- [ ] Se indenizado: integra para cálculo de férias, 13º e FGTS
- [ ] Se trabalhado: redução de 2 horas/dia ou 7 dias corridos (escolha do empregado)
- [ ] Pedido de demissão: empregado que não cumpre → desconto do aviso

### 4. Calcular 13º Salário Proporcional
- [ ] Meses trabalhados no ano (≥15 dias no mês = mês inteiro)
- [ ] 13º proporcional = (salário ÷ 12) x meses trabalhados
- [ ] Incluir média de variáveis (horas extras, comissões)

### 5. Calcular Férias
- [ ] Férias vencidas (se houver período aquisitivo completo não gozado)
  - [ ] Férias vencidas = salário + 1/3 constitucional
  - [ ] Se vencidas há mais de 12 meses: pagamento em dobro (art. 137, CLT)
- [ ] Férias proporcionais (período aquisitivo incompleto)
  - [ ] Proporcionais = (salário ÷ 12) x meses do período + 1/3
  - [ ] Na justa causa: NÃO há férias proporcionais (Súmula 171, TST)

### 6. Calcular FGTS Rescisório
- [ ] FGTS do mês da rescisão: 8% sobre verbas salariais
- [ ] FGTS sobre 13º proporcional
- [ ] FGTS sobre aviso prévio indenizado
- [ ] Multa do FGTS:
  - [ ] Sem justa causa: 40% sobre saldo total do FGTS
  - [ ] Acordo mútuo (484-A): 20% sobre saldo do FGTS
  - [ ] Justa causa/pedido de demissão: sem multa

### 7. Calcular Descontos
- [ ] INSS sobre verbas rescisórias (tabela vigente)
- [ ] IRRF sobre verbas tributáveis (usar tabela progressiva)
- [ ] Aviso prévio não cumprido (pedido de demissão)
- [ ] Adiantamentos e empréstimos pendentes
- [ ] Vale-transporte e refeição proporcionais

### 8. Consolidar TRCT
- [ ] Preencher Termo de Rescisão do Contrato de Trabalho
- [ ] Totalizar proventos e descontos
- [ ] Calcular valor líquido a pagar
- [ ] Verificar prazo de pagamento (10 dias corridos — art. 477, par. 6º)
- [ ] Multa por atraso: salário do empregado (art. 477, par. 8º)

## Output
- TRCT completo com memória de cálculo
- Guia de recolhimento rescisório do FGTS (GRRF)
- Chave de conectividade social (saque FGTS)
- Comunicação de dispensa (CD) para seguro-desemprego (se aplicável)
- Evento S-2299 ou S-2299 para eSocial

## Próximo Passo
Submeter cálculos ao @verificador via `revisar-calculos.md`. Após aprovação, gerar evento eSocial S-2299 e transmitir GRRF. Entregar TRCT ao empregado.
