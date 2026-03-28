# Task: Revisar Cálculos Tributários e Contábeis

## Metadata
- id: revisar-calculos
- agent: @verificador
- type: review
- category: revisao
- priority: critical
- severity: BLOCK

## Objetivo
Verificar a exatidão de TODOS os cálculos tributários e contábeis presentes no trabalho, conferindo bases de cálculo, alíquotas e resultados. Erros de cálculo podem gerar autuações fiscais, multas e prejuízos ao cliente.

## Pré-condições
- [ ] Apuração de impostos realizada (apuracao-impostos.md) ou folha processada (processar-folha.md)
- [ ] Memória de cálculo disponível
- [ ] Tabelas de alíquotas atualizadas
- [ ] Agente @verificador ativo

## Passos

### 1. Inventariar Cálculos
- [ ] Listar TODOS os cálculos presentes no trabalho
- [ ] Classificar por tipo: tributário, trabalhista, contábil, previdenciário
- [ ] Identificar a base legal de cada cálculo

### 2. Verificar Bases de Cálculo
- [ ] Base de cálculo do IRPJ está correta (presunção ou lucro real)
- [ ] Base de cálculo da CSLL está correta
- [ ] Base de cálculo do PIS/COFINS correta (exclusões aplicadas)
- [ ] Base de cálculo do ICMS correta (incluindo ICMS-ST se aplicável)
- [ ] Base de cálculo do ISS correta
- [ ] Base de cálculo do INSS correta (remuneração total)
- [ ] Base de cálculo do FGTS correta (8% sobre remuneração)
- [ ] Base de cálculo do IRRF sobre salários correta (deduções aplicadas)

### 3. Verificar Operações Aritméticas
- [ ] Refazer cada cálculo independentemente
- [ ] Conferir multiplicação: base x alíquota = resultado
- [ ] Conferir somas e subtotais
- [ ] Conferir totalizadores (soma de parcelas = total declarado)
- [ ] Conferir proporções (admissão/demissão no mês, férias proporcionais)

### 4. Verificar Cálculos Trabalhistas (se aplicável)
- [ ] INSS empregado: faixas progressivas aplicadas corretamente
- [ ] IRRF: deduções corretas (dependentes, INSS, pensão alimentícia)
- [ ] Horas extras: base correta x percentual correto (50%, 100%)
- [ ] Férias: salário + 1/3 constitucional calculado corretamente
- [ ] 13º salário: proporcional calculado corretamente
- [ ] Rescisão: todas as verbas calculadas conforme tipo de desligamento

### 5. Verificar Cálculos do Simples Nacional (se aplicável)
- [ ] RBT12 calculada corretamente (soma dos 12 meses anteriores)
- [ ] Faixa e alíquota nominal identificadas corretamente
- [ ] Parcela a deduzir aplicada
- [ ] Alíquota efetiva = (RBT12 x Alíq. Nominal - Parcela Deduzir) / RBT12
- [ ] Fator R calculado corretamente (se Anexo V → possível III)

### 6. Cruzamento de Valores
- [ ] Total de impostos apurados = Soma das guias geradas
- [ ] Total da folha (sistema) = Soma dos holerites individuais
- [ ] Total FGTS = 8% x Total de remunerações
- [ ] INSS patronal = 20% x Total de remunerações (ou CPRB)
- [ ] Saldo da DCTFWeb = Débitos - Créditos apurados

### 7. Relatório de Verificação
- [ ] Para cada cálculo: CORRETO / INCORRETO
- [ ] Para incorretos: indicar valor correto e diferença
- [ ] Quantificar impacto financeiro dos erros encontrados
- [ ] Classificar: BLOCK (erro material) / WARN (diferença irrelevante)

## Output
- Relatório de verificação de cálculos
- Status: APROVADO / REPROVADO
- Lista de erros com valores corretos e diferenças
- Impacto financeiro total dos erros (se houver)

## Próximo Passo
Se APROVADO, encaminhar ao @reviewer para revisão de conformidade. Se REPROVADO, devolver ao agente de origem para correção e reprocessamento.
