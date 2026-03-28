# Task: Análise de Enquadramento Tributário

## Metadata
- id: analise-enquadramento
- agent: @strategist
- type: analysis
- category: analise
- priority: critical

## Objetivo
Verificar se o cliente atende a todos os requisitos legais para enquadramento no regime tributário escolhido, identificando impedimentos, vedações e condições especiais que possam afetar a elegibilidade.

## Pré-condições
- [ ] Análise de regime tributário concluída (analise-regime-tributario.md)
- [ ] Regime recomendado definido
- [ ] Dados cadastrais completos (CNPJ, CNAE, sócios, faturamento)
- [ ] Contrato social disponível

## Passos

### 1. Verificação para Simples Nacional (LC 123/2006)
- [ ] Faturamento anual inferior a R$ 4,8 milhões (art. 3º, II)
- [ ] Verificar se CNAE consta na lista de atividades permitidas
- [ ] Verificar vedações do art. 17 (banco, seguradora, etc.)
- [ ] Sócio não participa com mais de 10% em empresa de Lucro Real/Presumido que ultrapasse limite somado
- [ ] Empresa não possui débitos com INSS ou fazendas (ou possui parcelamento ativo)
- [ ] Não possui sócio domiciliado no exterior
- [ ] Não é filial de empresa com sede no exterior
- [ ] Não possui participação em outra PJ como sócia
- [ ] Capital não é de entidade da administração pública

### 2. Verificação para Lucro Presumido
- [ ] Faturamento anual inferior a R$ 78 milhões (Lei 9.718/98, art. 13)
- [ ] Atividade não é obrigada ao Lucro Real
- [ ] Não é instituição financeira
- [ ] Não possui lucros, rendimentos ou ganhos de capital do exterior
- [ ] Não usufruiu de benefícios fiscais de isenção/redução (Lucro da Exploração)
- [ ] Não é factoring

### 3. Verificação para Lucro Real (obrigatoriedade)
- [ ] Faturamento anual superior a R$ 78 milhões → obrigatório
- [ ] Instituições financeiras → obrigatório
- [ ] Lucros do exterior → obrigatório
- [ ] Benefícios fiscais de isenção/redução → obrigatório
- [ ] Factoring → obrigatório
- [ ] Se optativo: avaliar se há vantagem (prejuízos fiscais a compensar, créditos)

### 4. Verificação de Situação Fiscal
- [ ] Consultar situação fiscal no e-CAC (RFB)
- [ ] Verificar CND federal (certidão negativa de débitos)
- [ ] Verificar CND estadual (ICMS)
- [ ] Verificar CND municipal (ISS, IPTU)
- [ ] Verificar regularidade FGTS (CRF)
- [ ] Identificar pendências que impeçam enquadramento

### 5. Análise de Transição
- [ ] Se mudança de regime: verificar prazo (opção em janeiro)
- [ ] Calcular estoque de créditos tributários a aproveitar/estornar
- [ ] Verificar impacto na escrituração (PIS/COFINS cumulativo vs não-cumulativo)
- [ ] Verificar contratos vigentes e impacto nos preços
- [ ] Planejar comunicação a clientes/fornecedores

## Output
- Parecer de enquadramento: ELEGÍVEL / NÃO ELEGÍVEL / ELEGÍVEL COM RESSALVAS
- Lista de impedimentos encontrados (se houver)
- Recomendações para regularização (se necessário)
- Cronograma de transição (se mudança de regime)

## Próximo Passo
Se elegível, encaminhar para `planejamento-tributario.md`. Se não elegível, retornar ao @strategist para reanálise de regime alternativo.
