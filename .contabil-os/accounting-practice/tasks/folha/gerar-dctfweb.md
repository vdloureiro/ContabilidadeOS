# Task: Gerar DCTFWeb

## Metadata
- id: gerar-dctfweb
- agent: @folha
- type: execution
- category: folha
- priority: critical

## Objetivo
Gerar e transmitir a DCTFWeb (Declaração de Débitos e Créditos Tributários Federais Previdenciários e de Outras Entidades e Fundos) mensal, consolidando as contribuições previdenciárias e de terceiros apuradas no eSocial e EFD-Reinf.

## Pré-condições
- [ ] eSocial do mês fechado (evento S-1299 transmitido e aceito)
- [ ] EFD-Reinf do mês fechada (evento R-2099 transmitido — se aplicável)
- [ ] Totalizadores do eSocial conferidos (S-5011)
- [ ] Certificado digital e-CNPJ válido
- [ ] Acesso ao e-CAC/DCTFWeb

## Passos

### 1. Acesso à DCTFWeb
- [ ] Acessar o sistema DCTFWeb no e-CAC da RFB
- [ ] Selecionar o período de apuração (mês/ano)
- [ ] Verificar se os dados do eSocial e EFD-Reinf foram recepcionados
- [ ] Conferir situação: "em andamento" ou "ativa"

### 2. Conferência dos Débitos Apurados
- [ ] INSS segurados (descontado dos empregados)
- [ ] INSS patronal (20% sobre folha ou CPRB)
- [ ] RAT x FAP
- [ ] Contribuições de terceiros (Sistema S, salário-educação, INCRA, SEBRAE)
- [ ] INSS sobre retenção de cessão de mão-de-obra (se houver, via EFD-Reinf)
- [ ] Conferir totais com a folha de pagamento processada

### 3. Conferência dos Créditos
- [ ] Salário-família pago
- [ ] Salário-maternidade pago
- [ ] Retenções de INSS sofridas (NFs com retenção de 11%)
- [ ] Compensações de pagamentos indevidos/a maior (PER/DCOMP prévio)
- [ ] Deduções legais aplicáveis

### 4. Apuração do Saldo
- [ ] Débitos totais - Créditos totais = Saldo a pagar
- [ ] Conferir se o saldo confere com os cálculos da folha
- [ ] Identificar divergências e corrigir na origem (eSocial/EFD-Reinf)
- [ ] Se saldo credor: verificar se há direito a restituição/compensação

### 5. Transmissão
- [ ] Assinar a DCTFWeb com certificado digital
- [ ] Transmitir a declaração
- [ ] Gerar DARF Previdenciário (código de receita)
- [ ] Conferir dados do DARF: CNPJ, período, valor, vencimento
- [ ] Guardar recibo de transmissão

### 6. DARF e Pagamento
- [ ] Emitir DARF para pagamento
- [ ] Vencimento: dia 20 do mês subsequente (antecipar se não for dia útil)
- [ ] Encaminhar DARF ao cliente para pagamento
- [ ] Registrar no controle de obrigações
- [ ] Após pagamento, confirmar quitação

### 7. Situações Especiais
- [ ] DCTFWeb 13º salário (competência 13 — dezembro)
- [ ] DCTFWeb rescisória (evento S-2299 gera DCTFWeb diária)
  - [ ] Prazo: até 2 dias úteis após o desligamento
  - [ ] Gerar DARF rescisório para pagamento até o prazo do TRCT
- [ ] Retificação: se necessário corrigir, reabrir eSocial e retransmitir

## Output
- DCTFWeb mensal transmitida e aceita
- DARF Previdenciário gerado com dados corretos
- Recibo de transmissão
- Relatório de débitos e créditos consolidados
- Registro no controle de obrigações

## Próximo Passo
Informar @case-manager da transmissão. Encaminhar DARF ao cliente. Verificar pagamento no prazo. Arquivar no dossiê mensal.
