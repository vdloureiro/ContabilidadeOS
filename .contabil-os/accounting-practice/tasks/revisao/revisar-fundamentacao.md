# Task: Revisar Fundamentação Normativa

## Metadata
- id: revisar-fundamentacao
- agent: @reviewer
- type: review
- category: revisao
- priority: critical
- severity: BLOCK

## Objetivo
Verificar se todas as citações normativas presentes em pareceres, relatórios e demonstrações contábeis são válidas, existentes, vigentes e corretamente aplicadas. Nenhum documento pode ser finalizado com citação incorreta ou desatualizada.

## Pré-condições
- [ ] Documento contábil/fiscal/trabalhista produzido por agente especialista
- [ ] Documento contém referências normativas (leis, NBCs, CPCs, INs, etc.)
- [ ] Agente @reviewer ativo

## Passos

### 1. Inventariar Citações
- [ ] Listar TODAS as normas citadas no documento
- [ ] Classificar por tipo: Lei, Decreto, NBC, CPC, IN RFB, Resolução CFC, etc.
- [ ] Registrar o contexto de cada citação (onde e como foi usada)

### 2. Verificar Existência
- [ ] Cada lei/decreto citado existe com o número correto
- [ ] Cada artigo/inciso/parágrafo citado existe na lei referenciada
- [ ] Cada NBC/CPC citado existe com a numeração correta
- [ ] Cada IN/Resolução citada existe e é da autoridade correta

### 3. Verificar Vigência
- [ ] Norma não foi revogada (total ou parcialmente)
- [ ] Artigo específico não foi alterado ou revogado
- [ ] NBC/CPC está na versão mais recente (verificar revisões: R1, R2, etc.)
- [ ] IN da RFB não foi substituída por outra
- [ ] Resolução do CFC está vigente

### 4. Verificar Aplicação Correta
- [ ] A norma foi citada no contexto correto
- [ ] O artigo referenciado realmente trata do assunto alegado
- [ ] A interpretação da norma está correta
- [ ] Não há conflito com norma hierarquicamente superior
- [ ] Considerar normas estaduais/municipais quando aplicável (ICMS, ISS)

### 5. Verificar Referências Contábeis Específicas
- [ ] Plano de contas segue padrão NBC/CFC
- [ ] Critérios de avaliação conforme CPC específico
- [ ] Taxas de depreciação conforme IN RFB 1.700/2017 (ou vida útil econômica)
- [ ] Alíquotas tributárias conforme legislação vigente
- [ ] Prazos legais corretamente citados

### 6. Relatório de Verificação
- [ ] Para cada citação: CONFIRMADA / INCORRETA / DESATUALIZADA / NÃO ENCONTRADA
- [ ] Para incorretas: indicar a norma/artigo correto
- [ ] Para desatualizadas: indicar a norma vigente que substituiu
- [ ] Classificar impacto: BLOCK (impede aprovação) / WARN (requer atenção)

## Output
- Relatório de verificação de fundamentação normativa
- Status: APROVADO (todas confirmadas) / REPROVADO (há erros BLOCK)
- Lista de correções necessárias (se reprovado)
- Sugestões de fundamentação complementar

## Próximo Passo
Se APROVADO, encaminhar ao @reviewer para `revisar-conformidade-cfc.md`. Se REPROVADO, devolver ao agente de origem para correções e nova submissão.
