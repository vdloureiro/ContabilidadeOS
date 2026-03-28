# Task: Entrevista Inicial do Cliente

## Metadata
- id: entrevista-cliente
- agent: @intake
- type: elicitation
- category: intake
- priority: critical

## Objetivo
Conduzir entrevista estruturada com o novo cliente para coletar todas as informações essenciais sobre a empresa, seu regime tributário atual, porte, atividades e necessidades contábeis. Esta é a porta de entrada do cliente no escritório.

## Pré-condições
- [ ] Cliente agendou atendimento ou fez contato inicial
- [ ] Sistema de cadastro disponível
- [ ] Agente @intake ativo

## Passos

### 1. Identificação da Empresa
- [ ] Razão Social e Nome Fantasia
- [ ] CNPJ (validar dígitos verificadores)
- [ ] Data de constituição
- [ ] Natureza jurídica (MEI, ME, EPP, LTDA, S/A, EIRELI, SLU)
- [ ] Inscrição Estadual (se aplicável)
- [ ] Inscrição Municipal

### 2. Atividade Econômica
- [ ] CNAE principal (código e descrição)
- [ ] CNAEs secundários
- [ ] Descrição das atividades exercidas na prática
- [ ] Verificar se há atividades impeditivas ao Simples Nacional

### 3. Regime Tributário Atual
- [ ] Regime vigente: Simples Nacional / Lucro Presumido / Lucro Real / MEI
- [ ] Desde quando está neste regime
- [ ] Se já houve mudança de regime anterior
- [ ] Motivo da escolha do regime atual

### 4. Dados Financeiros
- [ ] Faturamento dos últimos 12 meses (mês a mês)
- [ ] Faturamento acumulado no ano-calendário
- [ ] Projeção de faturamento para os próximos 12 meses
- [ ] Margem de lucro estimada
- [ ] Folha de pagamento mensal estimada

### 5. Quadro de Funcionários
- [ ] Número de funcionários CLT
- [ ] Número de sócios com pró-labore
- [ ] Estagiários e aprendizes
- [ ] Prestadores de serviço PJ recorrentes

### 6. Serviços Necessários
- [ ] Escrituração contábil
- [ ] Escrituração fiscal
- [ ] Folha de pagamento
- [ ] Obrigações acessórias (SPED, eSocial, DCTFWeb)
- [ ] Planejamento tributário
- [ ] Consultoria contábil/fiscal
- [ ] Outros serviços específicos

### 7. Informações Complementares
- [ ] Contador anterior (se houver) — motivo da troca
- [ ] Pendências conhecidas (fiscais, trabalhistas, previdenciárias)
- [ ] Processos administrativos ou judiciais em andamento
- [ ] Contato principal (nome, telefone, e-mail)
- [ ] Endereço completo da empresa

## Output
- Formulário de entrevista preenchido
- Lista de documentos a solicitar (→ coleta-documentos.md)
- Avaliação preliminar de complexidade (baixa/média/alta)
- Identificação do regime tributário sugerido para análise

## Próximo Passo
Encaminhar para `coleta-documentos.md` e, em paralelo, solicitar análise via `analise-regime-tributario.md` ao @strategist.
