# Task: Processar Folha de Pagamento Mensal

## Metadata
- id: processar-folha
- agent: @folha
- type: execution
- category: folha
- priority: critical

## Objetivo
Processar a folha de pagamento mensal de todos os empregados do cliente, calculando salários brutos, descontos legais e benefícios, gerando holerites e guias de encargos conforme CLT e legislação previdenciária.

## Pré-condições
- [ ] Cadastro de empregados atualizado (admissões, demissões, alterações)
- [ ] Informações variáveis do mês recebidas (horas extras, faltas, comissões)
- [ ] Convenção/acordo coletivo da categoria vigente
- [ ] Tabelas de INSS e IRRF do exercício atualizadas
- [ ] Eventos do eSocial em dia

## Passos

### 1. Coleta de Dados Variáveis
- [ ] Horas extras (50%, 100%, noturnas)
- [ ] Adicional noturno
- [ ] Faltas e atrasos (justificados e injustificados)
- [ ] Comissões e DSR sobre comissões
- [ ] Adicional de insalubridade/periculosidade (se aplicável)
- [ ] Afastamentos (atestados médicos, licenças)
- [ ] Admissões e demissões do mês
- [ ] Alterações salariais (reajustes, promoções)
- [ ] Vale-transporte e vale-refeição/alimentação fornecidos

### 2. Cálculo do Salário Bruto
- [ ] Salário base (proporcional se admissão/demissão no mês)
- [ ] (+) Horas extras e reflexos
- [ ] (+) Adicional noturno e reflexos
- [ ] (+) Comissões e DSR sobre comissões
- [ ] (+) Adicional de insalubridade/periculosidade
- [ ] (+) Gratificações e prêmios
- [ ] (+) Salário-família (se elegível — tabela INSS)
- [ ] (=) Total de proventos (remuneração bruta)

### 3. Cálculo dos Descontos
- [ ] INSS empregado (tabela progressiva — faixas de 7,5% a 14%)
- [ ] IRRF (tabela progressiva — com deduções: dependentes, INSS, pensão)
- [ ] Vale-transporte (até 6% do salário base)
- [ ] Vale-refeição/alimentação (conforme política da empresa)
- [ ] Faltas e atrasos injustificados (+ DSR)
- [ ] Adiantamento salarial
- [ ] Pensão alimentícia (se houver determinação judicial)
- [ ] Empréstimo consignado (se houver)
- [ ] Contribuição sindical (se autorizada pelo empregado)
- [ ] (=) Total de descontos

### 4. Cálculo do Salário Líquido
- [ ] Salário líquido = Total de proventos - Total de descontos
- [ ] Verificar se líquido respeita o mínimo legal
- [ ] Gerar holerite/contracheque de cada empregado

### 5. Cálculo dos Encargos Patronais
- [ ] INSS patronal: 20% sobre folha total (ou CPRB se desonerada)
- [ ] RAT x FAP (0,5% a 6% ajustado)
- [ ] Terceiros: 5,8% (Sistema S, salário-educação, INCRA, SEBRAE)
- [ ] FGTS: 8% sobre remuneração bruta de cada empregado
- [ ] Provisão de férias: 1/12 + 1/3 + encargos
- [ ] Provisão de 13º salário: 1/12 + encargos

### 6. Resumo e Conferência
- [ ] Resumo da folha: total bruto, total descontos, total líquido
- [ ] Resumo de encargos: INSS patronal, FGTS, terceiros
- [ ] Comparar com mês anterior (variações significativas)
- [ ] Verificar se nenhum empregado tem desconto superior ao permitido

## Output
- Folha de pagamento completa do mês
- Holerites individuais
- Resumo de encargos patronais
- Guias: GPS/DARF Previdenciário, GRF/FGTS, DARF IRRF
- Provisões de férias e 13º atualizadas
- Dados prontos para eSocial e DCTFWeb

## Próximo Passo
Encaminhar para `gerar-esocial.md` (eventos S-1200) e `gerar-dctfweb.md`. Submeter ao @verificador para `revisar-calculos.md`.
