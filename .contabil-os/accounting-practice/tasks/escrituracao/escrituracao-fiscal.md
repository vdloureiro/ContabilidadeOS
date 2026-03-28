# Task: Escrituração Fiscal Mensal

## Metadata
- id: escrituracao-fiscal
- agent: @fiscal
- type: execution
- category: escrituracao
- priority: critical

## Objetivo
Realizar a escrituração fiscal mensal, registrando todas as operações sujeitas a tributação nos livros fiscais obrigatórios, garantindo conformidade com a legislação tributária federal, estadual e municipal.

## Pré-condições
- [ ] Notas fiscais de entrada e saída do mês disponíveis
- [ ] Regime tributário do cliente definido
- [ ] Escrituração contábil do mês em andamento
- [ ] Conhecimento dos benefícios fiscais aplicáveis

## Passos

### 1. Notas Fiscais de Saída (Vendas/Serviços)
- [ ] Importar/registrar todas as NF-e/NFS-e emitidas no mês
- [ ] Conferir CFOP correto para cada operação
- [ ] Verificar CST/CSOSN de ICMS em cada nota
- [ ] Verificar CST de IPI (se indústria)
- [ ] Verificar CST de PIS e COFINS
- [ ] Conferir base de cálculo e alíquotas
- [ ] Identificar operações com substituição tributária (ICMS-ST)
- [ ] Registrar operações isentas, não tributadas e com suspensão

### 2. Notas Fiscais de Entrada (Compras/Insumos)
- [ ] Importar/registrar todas as NF-e de entrada
- [ ] Conferir CFOP de entrada correspondente
- [ ] Verificar direito a crédito de ICMS
- [ ] Verificar direito a crédito de IPI
- [ ] Verificar direito a crédito de PIS/COFINS (não-cumulativo)
- [ ] Calcular créditos aproveitáveis
- [ ] Registrar ICMS-ST retido (se houver)

### 3. Livro Registro de Entradas
- [ ] Escriturar todas as notas de entrada em ordem cronológica
- [ ] Classificar por CFOP
- [ ] Totalizar valores contábeis, base de cálculo e impostos

### 4. Livro Registro de Saídas
- [ ] Escriturar todas as notas de saída em ordem cronológica
- [ ] Classificar por CFOP
- [ ] Totalizar valores contábeis, base de cálculo e impostos

### 5. Livros Específicos
- [ ] Livro de Apuração do ICMS (débitos - créditos = saldo)
- [ ] Livro de Apuração do IPI (se indústria)
- [ ] Livro de Registro de ISS (se prestador de serviços)
- [ ] Livro de Inventário (se encerramento de exercício)

### 6. Apuração de PIS e COFINS
- [ ] Calcular PIS sobre faturamento (0,65% cumulativo ou 1,65% não-cumulativo)
- [ ] Calcular COFINS sobre faturamento (3% cumulativo ou 7,6% não-cumulativo)
- [ ] Abater créditos (se regime não-cumulativo)
- [ ] Apurar saldo a recolher

### 7. Conferência Final
- [ ] Cruzar totais de NFs emitidas vs livros fiscais
- [ ] Cruzar totais de NFs recebidas vs livros fiscais
- [ ] Verificar diferenças e realizar ajustes
- [ ] Validar alíquotas aplicadas por tipo de operação

## Output
- Livros fiscais do mês escriturados (Entradas, Saídas, ICMS, IPI, ISS)
- Apuração de PIS e COFINS
- Relatório de créditos fiscais aproveitados
- Mapa de operações por CFOP
- Base pronta para apuração de impostos

## Próximo Passo
Encaminhar para `apuracao-impostos.md` para cálculo final e geração de guias. Em seguida, submeter ao @verificador.
