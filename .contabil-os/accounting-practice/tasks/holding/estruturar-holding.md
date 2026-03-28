# Task: Estruturar Holding

## Metadata
- id: estruturar-holding
- agent: @holding
- type: execution
- category: holding
- priority: alta

## Objetivo
Estruturar holding completa (patrimonial, familiar ou mista) desde o diagnóstico patrimonial até a constituição formal, incluindo análise tributária comparativa, definição do tipo societário, elaboração do contrato social e acordo de sócios.

## Pré-condições
- [ ] Ficha do cliente preenchida (entrevista-cliente.md)
- [ ] Levantamento patrimonial completo (bens, valores, rendas)
- [ ] Informações familiares (cônjuges, filhos, regime de bens)
- [ ] Declaração de IR dos últimos 3 anos dos sócios
- [ ] Objetivo do cliente definido (proteção, sucessão, tributário, ou combinação)

## Passos

### 1. Diagnóstico Patrimonial
- [ ] Levantar todos os bens imóveis (matrícula, valor IR, valor mercado, renda)
- [ ] Levantar bens móveis relevantes (veículos, investimentos, participações)
- [ ] Identificar passivos e ônus sobre bens (hipotecas, penhoras, gravames)
- [ ] Calcular renda mensal total dos bens (aluguéis, dividendos, juros)
- [ ] Mapear a tributação atual como pessoa física
- [ ] Verificar regime de bens do casamento de cada sócio
- [ ] Identificar herdeiros necessários e situação familiar

### 2. Definição do Tipo de Holding
- [ ] Avaliar se holding patrimonial pura, familiar, mista ou de participações
- [ ] Definir CNAE adequado (6462-0/00 para holdings não-financeiras)
- [ ] Avaliar tipo societário: LTDA (mais comum) ou S/A (para estruturas maiores)
- [ ] Definir regime tributário: Lucro Presumido (mais comum para aluguéis) ou Lucro Real
- [ ] Analisar se atividade preponderante compromete imunidade de ITBI (art. 37, CTN)
- [ ] Verificar se o faturamento previsto permite Lucro Presumido (limite R$ 78 milhões)

### 3. Simulação Tributária Comparativa
- [ ] Calcular tributação anual como PF (IR sobre aluguéis pela tabela progressiva)
- [ ] Calcular tributação anual via holding Lucro Presumido (IRPJ 4,8% + CSLL 2,88% + PIS 0,65% + COFINS 3% = ~11,33% sobre aluguel)
- [ ] Calcular tributação anual via holding Lucro Real (se aplicável)
- [ ] Calcular economia mensal e anual
- [ ] Calcular ITCMD na doação de quotas (alíquota do estado)
- [ ] Calcular economia de ITBI na integralização (imunidade constitucional)
- [ ] Estimar custo de inventário judicial evitado
- [ ] Calcular custos de constituição (taxas, honorários, registros)
- [ ] Calcular custos de manutenção mensal (contabilidade, DCTF, ECF, etc.)
- [ ] Calcular payback: investimento / economia mensal

### 4. Estruturação Societária
- [ ] Definir composição societária (quem serão os sócios/quotistas)
- [ ] Definir participação de cada sócio no capital social
- [ ] Definir quem será o administrador (e suplente)
- [ ] Estabelecer capital social (valor dos bens a integralizar)
- [ ] Elaborar contrato social com cláusulas protetivas:
  - Objeto social amplo mas coerente
  - Prazo de duração indeterminado
  - Cláusula de administração (poderes e limites)
  - Quórum para deliberações ordinárias e extraordinárias
  - Regras para cessão de quotas
  - Cláusula de dissolução e liquidação
- [ ] Elaborar acordo de sócios/quotistas com:
  - Cláusula de inalienabilidade
  - Cláusula de impenhorabilidade
  - Cláusula de incomunicabilidade
  - Reserva de usufruto (se doação de quotas)
  - Cláusula de reversão
  - Tag along / drag along
  - Mecanismo de resolução de conflitos
  - Plano de sucessão na administração

### 5. Planejamento da Integralização
- [ ] Listar bens a integralizar ao capital social
- [ ] Definir valor de integralização (valor contábil na DIRPF — art. 23, Lei 9.249/95)
- [ ] Verificar necessidade de laudo de avaliação
- [ ] Preparar documentos para transferência (escrituras, CRIs)
- [ ] Verificar imunidade de ITBI (art. 156, §2°, I, CF/88)
- [ ] Analisar exceção da atividade preponderante (3 anos antes/depois)
- [ ] Planejar cronograma de integralização

### 6. Aprovação e Formalização
- [ ] Submeter simulação e estrutura ao `@verificador` para conferência
- [ ] Submeter ao `@reviewer` para revisão de qualidade
- [ ] Apresentar ao contador/cliente para aprovação (checkpoint humano)
- [ ] Após aprovação, encaminhar constituição ao `@societario`
- [ ] Acompanhar registro na Junta Comercial
- [ ] Acompanhar integralização dos bens (registro de imóveis, DETRAN, etc.)

## Output
- Diagnóstico patrimonial completo
- Simulação tributária comparativa (PF vs Holding)
- Parecer de recomendação com prós, contras e riscos
- Minuta de contrato social
- Minuta de acordo de sócios
- Cronograma de implementação
- Planilha de custos (constituição + manutenção)

## Próximo Passo
Se aprovado pelo contador: encaminhar ao `@societario` para abertura formal. Paralelamente, iniciar `planejamento-sucessorio.md` se o objetivo incluir sucessão, e `integralizacao-bens.md` para a transferência dos bens.
