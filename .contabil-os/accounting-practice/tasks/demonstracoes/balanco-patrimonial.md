# Task: Gerar Balanço Patrimonial

## Metadata
- id: balanco-patrimonial
- agent: @escrituracao
- type: execution
- category: demonstracoes
- priority: critical

## Objetivo
Elaborar o Balanço Patrimonial da empresa conforme NBC TG 26 (R5) — Apresentação das Demonstrações Contábeis, CPC 26, e a estrutura definida pela Lei 6.404/76, apresentando a posição patrimonial e financeira na data de encerramento do exercício.

## Pré-condições
- [ ] Escrituração contábil do exercício completa e conciliada
- [ ] Todos os lançamentos de ajuste realizados (depreciação, provisões, etc.)
- [ ] Conciliações bancárias de todos os meses finalizadas
- [ ] Balancete de verificação de dezembro conferido
- [ ] Inventário físico realizado (se aplicável)

## Passos

### 1. Verificação Pré-Elaboração
- [ ] Conferir saldo de todas as contas patrimoniais
- [ ] Verificar se não há contas com saldo invertido
- [ ] Confirmar que todos os lançamentos de ajuste foram feitos
- [ ] Confrontar saldos bancários com extratos de 31/12
- [ ] Verificar provisões (férias, 13º, contingências)
- [ ] Verificar depreciação acumulada do ativo imobilizado

### 2. Ativo Circulante
- [ ] Caixa e equivalentes de caixa
- [ ] Aplicações financeiras de curto prazo
- [ ] Contas a receber de clientes (deduzido PCLD)
- [ ] Estoques (avaliados pelo custo ou valor realizável líquido, dos dois o menor)
- [ ] Tributos a recuperar (IRPJ, CSLL, PIS, COFINS, ICMS)
- [ ] Adiantamentos a fornecedores e empregados
- [ ] Despesas antecipadas (seguros, aluguéis)
- [ ] Outros créditos de curto prazo

### 3. Ativo Não Circulante
- [ ] Realizável a longo prazo (créditos > 12 meses, depósitos judiciais)
- [ ] Investimentos (participações societárias, propriedades para investimento)
- [ ] Imobilizado (custo - depreciação acumulada)
- [ ] Intangível (softwares, marcas, patentes - amortização)
- [ ] Diferido (saldo remanescente, se houver — não mais permitido criar)

### 4. Passivo Circulante
- [ ] Fornecedores (contas a pagar)
- [ ] Empréstimos e financiamentos de curto prazo
- [ ] Obrigações trabalhistas (salários, férias, 13º a pagar)
- [ ] Obrigações tributárias (impostos a recolher)
- [ ] Obrigações previdenciárias (INSS, FGTS a recolher)
- [ ] Adiantamentos de clientes
- [ ] Outras obrigações de curto prazo

### 5. Passivo Não Circulante
- [ ] Empréstimos e financiamentos de longo prazo
- [ ] Provisões para contingências (trabalhistas, tributárias, cíveis)
- [ ] Tributos diferidos
- [ ] Outras obrigações de longo prazo

### 6. Patrimônio Líquido
- [ ] Capital social (subscrito e integralizado)
- [ ] Reservas de capital
- [ ] Reservas de lucros (legal, estatutária, para contingências)
- [ ] Ações em tesouraria (dedução)
- [ ] Lucros ou prejuízos acumulados
- [ ] Resultado do exercício

### 7. Conferência e Validação
- [ ] Ativo Total = Passivo Total + Patrimônio Líquido
- [ ] Comparar com exercício anterior (análise horizontal)
- [ ] Verificar índices de liquidez (corrente, seca, geral)
- [ ] Verificar grau de endividamento
- [ ] Notas explicativas necessárias identificadas

## Output
- Balanço Patrimonial formatado conforme NBC TG 26
- Balanço comparativo (exercício atual vs anterior)
- Análise de indicadores patrimoniais
- Lista de notas explicativas a elaborar

## Próximo Passo
Encaminhar para elaboração da DRE (`dre.md`) e demais demonstrações. Após todas prontas, submeter ao @verificador e @reviewer.
