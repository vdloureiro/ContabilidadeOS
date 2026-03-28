# Task: Gerar EFD ICMS/IPI (SPED Fiscal)

## Metadata
- id: gerar-efd-icms-ipi
- agent: @sped
- type: execution
- category: sped
- priority: critical

## Objetivo
Gerar o arquivo da EFD ICMS/IPI (SPED Fiscal) mensal conforme leiaute da RFB/SEFAZ, contendo a escrituração dos livros fiscais de ICMS e IPI, apuração e inventário. Obrigatório para contribuintes de ICMS e/ou IPI.

## Pré-condições
- [ ] Escrituração fiscal do mês concluída (escrituracao-fiscal.md)
- [ ] Apuração de ICMS e IPI realizada
- [ ] Notas fiscais (entrada e saída) do mês disponíveis
- [ ] Tabela de CFOP e CST atualizada
- [ ] PVA do SPED Fiscal instalado e atualizado

## Passos

### 1. Preparação dos Dados
- [ ] Conferir notas fiscais de entrada e saída do mês
- [ ] Verificar CFOP correto em cada operação
- [ ] Verificar CST de ICMS e IPI em cada item
- [ ] Mapear operações com substituição tributária
- [ ] Identificar operações interestaduais (DIFAL, se aplicável)
- [ ] Verificar benefícios fiscais estaduais utilizados

### 2. Geração dos Registros
- [ ] Bloco 0 — Abertura e identificação
  - [ ] 0000: Abertura do arquivo digital
  - [ ] 0005: Dados complementares da entidade
  - [ ] 0100: Dados do contabilista
  - [ ] 0150: Tabela de cadastro do participante
  - [ ] 0190: Unidade de medida
  - [ ] 0200: Tabela de identificação do item
  - [ ] 0300: Cadastro de bens CIAP (crédito ICMS ativo imobilizado)
  - [ ] 0400: Tabela de natureza da operação
  - [ ] 0460: Tabela de observações do documento fiscal
  - [ ] 0500: Plano de contas contábeis
- [ ] Bloco C — Documentos fiscais de mercadorias
  - [ ] C100: NF-e (modelo 55)
  - [ ] C170: Itens do documento
  - [ ] C190: Registro analítico
  - [ ] C500: Energia elétrica, água, gás (modelos 06, 28, 29)
- [ ] Bloco D — Documentos fiscais de transporte
  - [ ] D100: CT-e (modelo 57)
  - [ ] D190: Registro analítico
- [ ] Bloco E — Apuração do ICMS e do IPI
  - [ ] E100: Período de apuração do ICMS
  - [ ] E110: Apuração do ICMS — operações próprias
  - [ ] E111: Ajuste/benefício da apuração do ICMS
  - [ ] E116: Obrigações do ICMS a recolher
  - [ ] E200: Apuração do ICMS — substituição tributária
  - [ ] E210: Apuração do ICMS-ST
  - [ ] E300: DIFAL/FCP (EC 87/2015)
  - [ ] E500: Apuração do IPI
  - [ ] E510: Consolidação de valores do IPI
  - [ ] E520: Apuração do IPI
- [ ] Bloco G — CIAP (Controle de Crédito de ICMS do Ativo Permanente)
  - [ ] G110: ICMS — Ativo permanente — CIAP
  - [ ] G125: Movimentação de bem
  - [ ] G130: Identificação do documento fiscal
- [ ] Bloco H — Inventário físico (encerramento do exercício)
  - [ ] H005: Totais do inventário
  - [ ] H010: Inventário — itens
  - [ ] H020: Informação complementar do inventário
- [ ] Bloco K — Controle da produção e do estoque (se indústria)
- [ ] Bloco 1 — Outras informações
  - [ ] 1010: Obrigatoriedade de registros
- [ ] Bloco 9 — Encerramento

### 3. Validação no PVA
- [ ] Importar arquivo no PVA do SPED Fiscal
- [ ] Corrigir erros de validação
- [ ] Conferir totais de ICMS (débitos, créditos, saldo devedor/credor)
- [ ] Conferir apuração de IPI (se aplicável)
- [ ] Cruzar com guias de ICMS geradas

### 4. Assinatura e Transmissão
- [ ] Assinar com certificado digital
- [ ] Transmitir ao SPED
- [ ] Guardar recibo de transmissão

## Output
- Arquivo EFD ICMS/IPI validado (.txt)
- Relatório de validação do PVA
- Recibo de transmissão
- Registro no controle de obrigações

## Próximo Passo
Informar @case-manager da transmissão. Arquivar no dossiê fiscal mensal do cliente.
