# Task: Gerar ECD (SPED Contábil)

## Metadata
- id: gerar-ecd
- agent: @sped
- type: execution
- category: sped
- priority: critical

## Objetivo
Gerar o arquivo da Escrituração Contábil Digital (ECD / SPED Contábil) conforme leiaute da RFB, validar no PVA e transmitir dentro do prazo legal. A ECD substitui o Livro Diário e o Livro Razão em papel.

## Pré-condições
- [ ] Escrituração contábil do exercício completa e conciliada
- [ ] Balanço Patrimonial e DRE do exercício finalizados
- [ ] Plano de contas mapeado para o plano referencial da RFB
- [ ] Certificado digital e-CNPJ ou e-CPF do responsável válido
- [ ] PVA (Programa Validador e Assinador) da ECD instalado e atualizado

## Passos

### 1. Preparação dos Dados
- [ ] Conferir se todos os meses do exercício estão escriturados
- [ ] Verificar se balancete de dezembro fecha com balanço patrimonial
- [ ] Validar plano de contas: todas as contas com código e descrição
- [ ] Mapear plano de contas para plano referencial da RFB (registro I051)
- [ ] Identificar sócios/titulares para registro dos centros de custo

### 2. Geração dos Registros
- [ ] Bloco 0 — Abertura e identificação (0000, 0001, 0007, 0020, 0150, 0180)
- [ ] Bloco I — Lançamentos contábeis
  - [ ] I010: Identificação da escrituração
  - [ ] I012: Livros auxiliares ao diário
  - [ ] I015: Identificação das contas
  - [ ] I050: Plano de contas
  - [ ] I051: Plano de contas referencial
  - [ ] I150: Saldos periódicos (mensal)
  - [ ] I155: Detalhes dos saldos
  - [ ] I200: Lançamentos contábeis
  - [ ] I250: Partidas dos lançamentos
- [ ] Bloco J — Demonstrações contábeis
  - [ ] J005: Demonstrações contábeis
  - [ ] J100: Balanço Patrimonial
  - [ ] J150: DRE
  - [ ] J800: Outras informações (DFC, DMPL em RTF)
  - [ ] J900: Termo de encerramento
  - [ ] J930: Signatários
- [ ] Bloco 9 — Controle e encerramento

### 3. Validação no PVA
- [ ] Importar arquivo no PVA da ECD
- [ ] Corrigir erros de validação (se houver)
- [ ] Corrigir advertências relevantes
- [ ] Gerar relatório de validação limpo

### 4. Assinatura e Transmissão
- [ ] Assinar com certificado digital do contador (CRC)
- [ ] Assinar com certificado digital do responsável legal da empresa
- [ ] Transmitir ao SPED via PVA
- [ ] Guardar recibo de transmissão
- [ ] Arquivar cópia do arquivo e recibo

### 5. Conferência Pós-Transmissão
- [ ] Verificar se a transmissão foi aceita (consultar situação no e-CAC)
- [ ] Registrar protocolo de entrega
- [ ] Atualizar controle de obrigações do cliente

## Output
- Arquivo ECD gerado e validado (.txt)
- Relatório de validação do PVA (sem erros)
- Recibo de transmissão ao SPED
- Registro no controle de obrigações acessórias

## Próximo Passo
Após transmissão da ECD, iniciar `gerar-ecf.md` (a ECF recupera dados da ECD). Informar @case-manager da conclusão.
