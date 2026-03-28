# Task: Gerar EFD-Contribuições

## Metadata
- id: gerar-efd-contribuicoes
- agent: @sped
- type: execution
- category: sped
- priority: critical

## Objetivo
Gerar o arquivo da EFD-Contribuições (SPED PIS/COFINS) mensal conforme leiaute da RFB, contendo a escrituração da apuração de PIS/Pasep e COFINS nos regimes cumulativo e/ou não-cumulativo, e da Contribuição Previdenciária sobre a Receita Bruta (CPRB).

## Pré-condições
- [ ] Escrituração fiscal do mês concluída (escrituracao-fiscal.md)
- [ ] Apuração de PIS e COFINS realizada (apuracao-impostos.md)
- [ ] Notas fiscais de entrada e saída do mês disponíveis
- [ ] Regime de PIS/COFINS definido (cumulativo ou não-cumulativo)
- [ ] PVA da EFD-Contribuições atualizado

## Passos

### 1. Preparação dos Dados
- [ ] Segregar receitas por CST de PIS/COFINS
- [ ] Identificar operações tributadas, não tributadas e isentas
- [ ] Mapear créditos de PIS/COFINS (não-cumulativo)
- [ ] Verificar alíquotas diferenciadas (monofásico, substituição tributária)
- [ ] Identificar receitas sujeitas a alíquota zero

### 2. Geração dos Registros
- [ ] Bloco 0 — Abertura e identificação
  - [ ] 0000: Abertura do arquivo
  - [ ] 0100: Dados do contabilista
  - [ ] 0110: Regimes de apuração
  - [ ] 0140: Tabela de cadastro de estabelecimentos
  - [ ] 0150: Tabela de cadastro do participante
  - [ ] 0200: Tabela de identificação do item
  - [ ] 0400: Tabela de natureza da operação
  - [ ] 0450: Tabela de informação complementar
  - [ ] 0500: Plano de contas contábeis
  - [ ] 0600: Centro de custos
- [ ] Bloco A — Documentos fiscais de serviços (NFS-e)
  - [ ] A010/A100/A170: Documentos de serviços
- [ ] Bloco C — Documentos fiscais de mercadorias (NF-e)
  - [ ] C010/C100/C170: Documentos de mercadorias
- [ ] Bloco D — Documentos fiscais de transporte
- [ ] Bloco F — Demais documentos e operações
  - [ ] F100: Demais créditos
  - [ ] F200: Operações imobiliárias
  - [ ] F500/F510: Consolidação (regime de caixa)
  - [ ] F550/F560: Consolidação (regime de competência)
- [ ] Bloco M — Apuração de PIS e COFINS
  - [ ] M100: Crédito de PIS/Pasep
  - [ ] M200: Consolidação PIS/Pasep
  - [ ] M210: Detalhamento da contribuição PIS
  - [ ] M400: Receitas isentas PIS
  - [ ] M500: Crédito de COFINS
  - [ ] M600: Consolidação COFINS
  - [ ] M610: Detalhamento da contribuição COFINS
  - [ ] M800: Receitas isentas COFINS
- [ ] Bloco P — CPRB (se desoneração da folha)
- [ ] Bloco 1 — Complemento e controle
- [ ] Bloco 9 — Encerramento

### 3. Validação no PVA
- [ ] Importar arquivo gerado no PVA
- [ ] Corrigir erros e advertências
- [ ] Conferir totalizadores (débitos, créditos, saldo)
- [ ] Cruzar valores com guias DARF geradas

### 4. Assinatura e Transmissão
- [ ] Assinar com certificado digital
- [ ] Transmitir ao SPED
- [ ] Guardar recibo de transmissão

## Output
- Arquivo EFD-Contribuições validado (.txt)
- Relatório de validação do PVA
- Recibo de transmissão
- Registro no controle de obrigações

## Próximo Passo
Informar @case-manager da transmissão. Arquivar no dossiê mensal do cliente.
