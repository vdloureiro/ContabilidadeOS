# Task: Gerar ECF (Escrituração Contábil Fiscal)

## Metadata
- id: gerar-ecf
- agent: @sped
- type: execution
- category: sped
- priority: critical

## Objetivo
Gerar o arquivo da Escrituração Contábil Fiscal (ECF) conforme leiaute da RFB, contemplando LALUR/LACS, apuração de IRPJ e CSLL, e transmitir dentro do prazo legal. A ECF substitui a DIPJ.

## Pré-condições
- [ ] ECD do exercício transmitida e aceita (gerar-ecd.md concluída)
- [ ] Apuração de IRPJ e CSLL do exercício finalizada
- [ ] LALUR (Parte A e Parte B) elaborado
- [ ] PVA da ECF instalado e atualizado
- [ ] Certificado digital válido

## Passos

### 1. Recuperação de Dados da ECD
- [ ] Importar saldos e lançamentos da ECD transmitida
- [ ] Conferir se os saldos foram recuperados corretamente
- [ ] Ajustar mapeamento de contas se necessário

### 2. Blocos Obrigatórios
- [ ] Bloco 0 — Abertura e identificação
  - [ ] 0000: Abertura
  - [ ] 0010: Parâmetros de tributação
  - [ ] 0020: Parâmetros complementares
  - [ ] 0030: Dados cadastrais
- [ ] Bloco C — Informações recuperadas da ECD
- [ ] Bloco E — Informações recuperadas da ECF anterior
- [ ] Bloco J — Plano de contas e mapeamento
- [ ] Bloco K — Saldos das contas contábeis e referenciais
- [ ] Bloco L — Lucro Real (se aplicável)
  - [ ] L100: Balanço patrimonial
  - [ ] L200: Método de avaliação do estoque
  - [ ] L210: Informativo de composição de custos
  - [ ] L300: DRE
- [ ] Bloco M — LALUR / LACS
  - [ ] M010: Identificação da conta LALUR
  - [ ] M300: LALUR Parte A — IRPJ (adições e exclusões)
  - [ ] M350: LACS Parte A — CSLL (adições e exclusões)
  - [ ] M410: LALUR Parte B — Controle de valores
  - [ ] M500: Controle de prejuízos fiscais
- [ ] Bloco N — Cálculo do IRPJ e CSLL
  - [ ] N500: Base de cálculo IRPJ — Lucro Real
  - [ ] N600: Base de cálculo IRPJ — Lucro Presumido
  - [ ] N620: Cálculo IRPJ — Lucro Presumido
  - [ ] N630: Cálculo IRPJ — Lucro Real
  - [ ] N650: Base de cálculo CSLL
  - [ ] N660: Cálculo CSLL — Lucro Presumido
  - [ ] N670: Cálculo CSLL — Lucro Real
- [ ] Bloco P — Lucro Presumido (se aplicável)
- [ ] Bloco T — Lucro Arbitrado (se aplicável)
- [ ] Bloco U — Imunes e Isentas (se aplicável)
- [ ] Bloco Y — Informações gerais
  - [ ] Y520: Pagamentos/recebimentos do exterior
  - [ ] Y540: Discriminação da receita
  - [ ] Y570: Demonstrativo do IRPJ e CSLL retidos na fonte
  - [ ] Y600: Identificação de sócios/titular
  - [ ] Y672: Outras informações

### 3. Validação no PVA
- [ ] Importar arquivo no PVA da ECF
- [ ] Corrigir erros de validação
- [ ] Corrigir advertências críticas
- [ ] Gerar relatório de validação limpo

### 4. Assinatura e Transmissão
- [ ] Assinar com certificado digital do contador
- [ ] Assinar com certificado digital do responsável legal
- [ ] Transmitir ao SPED via PVA
- [ ] Guardar recibo de transmissão

## Output
- Arquivo ECF gerado e validado (.txt)
- LALUR/LACS completo
- Relatório de validação do PVA
- Recibo de transmissão
- Registro no controle de obrigações

## Próximo Passo
Informar @case-manager da conclusão. Arquivar junto com a ECD no dossiê anual do cliente.
