# Task: Criar Ficha do Cliente

## Metadata
- id: ficha-cliente
- agent: @intake
- type: execution
- category: intake
- priority: critical

## Objetivo
Consolidar todas as informações coletadas na entrevista e nos documentos em uma ficha padronizada do cliente, que servirá como referência central para todos os agentes do escritório.

## Pré-condições
- [ ] Entrevista inicial concluída (entrevista-cliente.md)
- [ ] Documentação recebida (coleta-documentos.md — ao menos parcialmente)
- [ ] Dados validados e consistentes

## Passos

### 1. Dados Cadastrais
- [ ] Preencher: Razão Social, Nome Fantasia, CNPJ
- [ ] Preencher: Natureza Jurídica, Data de Constituição
- [ ] Preencher: CNAE principal e secundários
- [ ] Preencher: Inscrições (Estadual, Municipal)
- [ ] Preencher: Endereço completo (sede e filiais)
- [ ] Preencher: Contatos (telefone, e-mail, responsável)

### 2. Dados Societários
- [ ] Listar sócios com CPF, participação percentual e tipo (administrador/quotista)
- [ ] Registrar pró-labore de cada sócio
- [ ] Registrar representante legal

### 3. Enquadramento Tributário
- [ ] Regime tributário atual
- [ ] Regime recomendado (se diferente, referenciar análise)
- [ ] Faixa de faturamento anual
- [ ] Anexo do Simples Nacional (se aplicável)
- [ ] Alíquota efetiva estimada

### 4. Perfil Operacional
- [ ] Número de funcionários CLT
- [ ] Número de NFs emitidas/mês (entrada e saída)
- [ ] Número de contas bancárias
- [ ] Volume de lançamentos contábeis estimado/mês
- [ ] Complexidade: baixa / média / alta

### 5. Serviços Contratados
- [ ] Listar todos os serviços contratados
- [ ] Honorários acordados
- [ ] Periodicidade de cada serviço
- [ ] Data de início dos trabalhos
- [ ] Responsável técnico (contador/agente designado)

### 6. Calendário de Obrigações
- [ ] Mapear todas as obrigações acessórias aplicáveis
- [ ] Registrar datas de vencimento recorrentes
- [ ] Configurar alertas de prazo no sistema
- [ ] Incluir obrigações anuais (DEFIS, ECF, ECD, DIRF, RAIS)

### 7. Observações e Pendências
- [ ] Registrar pendências documentais
- [ ] Registrar irregularidades detectadas
- [ ] Registrar notas da entrevista
- [ ] Registrar instruções especiais do cliente

## Output
- Ficha do cliente padronizada (CLIENT-{ANO}-{SEQ})
- Calendário de obrigações configurado
- Cliente distribuído ao agente especialista adequado
- Relatório de boas-vindas enviado ao cliente

## Próximo Passo
Encaminhar ficha ao @case-manager para `distribuir-cliente.md`. O @case-manager designará o agente especialista conforme regime tributário e complexidade.
