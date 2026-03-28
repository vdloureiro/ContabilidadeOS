# Task: Revisar Conformidade CFC e NBC

## Metadata
- id: revisar-conformidade-cfc
- agent: @reviewer
- type: review
- category: revisao
- priority: critical
- severity: BLOCK

## Objetivo
Verificar se o trabalho contábil produzido está em conformidade com o Código de Ética do Profissional Contábil (CEPC — NBC PG 01), as Normas Brasileiras de Contabilidade (NBC) aplicáveis e as resoluções do CFC, garantindo a qualidade técnica e ética da entrega.

## Pré-condições
- [ ] Documento/trabalho contábil produzido por agente especialista
- [ ] Fundamentação normativa verificada (revisar-fundamentacao.md — APROVADO)
- [ ] Agente @reviewer ativo

## Passos

### 1. Conformidade Ética (NBC PG 01 / CEPC)
- [ ] Independência e objetividade mantidas
- [ ] Sigilo profissional preservado (dados do cliente protegidos)
- [ ] Competência profissional demonstrada
- [ ] Linguagem técnica e respeitosa
- [ ] Sem conflito de interesses declarado ou implícito
- [ ] Sem publicidade irregular ou captação indevida

### 2. Conformidade com NBC TG (Normas Técnicas Gerais)
- [ ] Reconhecimento de receita conforme NBC TG 47 (CPC 47)
- [ ] Ativo imobilizado conforme NBC TG 27 (CPC 27)
- [ ] Estoques conforme NBC TG 16 (CPC 16)
- [ ] Provisões e contingências conforme NBC TG 25 (CPC 25)
- [ ] Demonstrações conforme NBC TG 26 (CPC 26)
- [ ] Fluxo de caixa conforme NBC TG 03 (CPC 03)
- [ ] PMEs: ITG 1000 ou NBC TG 1000 aplicada corretamente
- [ ] Regime de competência observado (NBC TG Estrutura Conceitual)

### 3. Conformidade com NBC TP (Normas de Perícia) — se aplicável
- [ ] Laudo pericial conforme NBC TP 01
- [ ] Termos técnicos corretos
- [ ] Metodologia de cálculo fundamentada

### 4. Conformidade com NBC TA (Normas de Auditoria) — se aplicável
- [ ] Procedimentos de auditoria conforme NBC TA 200-810
- [ ] Papéis de trabalho adequados
- [ ] Relatório de auditoria no formato correto

### 5. Qualidade Técnica do Trabalho
- [ ] Cálculos verificados e corretos
- [ ] Classificação contábil adequada
- [ ] Demonstrações balanceiam (Ativo = Passivo + PL)
- [ ] Notas explicativas completas e coerentes
- [ ] Comparabilidade com exercício anterior mantida
- [ ] Materialidade e relevância observadas

### 6. Conformidade com Obrigações Legais
- [ ] Lei 6.404/76 (S/A) ou Código Civil (LTDA) observados
- [ ] Legislação tributária corretamente aplicada
- [ ] Prazos legais respeitados
- [ ] Assinaturas necessárias identificadas (contador CRC + representante legal)

### 7. Relatório de Conformidade
- [ ] Para cada item: CONFORME / NÃO CONFORME / NÃO APLICÁVEL
- [ ] Para não conformes: descrever a irregularidade e a norma violada
- [ ] Classificar: BLOCK (impede aprovação) / WARN (recomendação)
- [ ] Parecer final: APROVADO / APROVADO COM RESSALVAS / REPROVADO

## Output
- Relatório de conformidade CFC/NBC
- Status: APROVADO / APROVADO COM RESSALVAS / REPROVADO
- Lista de não conformidades (se houver)
- Recomendações de melhoria

## Próximo Passo
Se APROVADO, encaminhar ao checkpoint do contador humano para decisão final. Se REPROVADO, devolver ao agente de origem com lista de correções.
