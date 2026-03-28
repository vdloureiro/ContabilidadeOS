# Task: Distribuir Cliente ao Agente Especialista

## Metadata
- id: distribuir-cliente
- agent: @case-manager
- type: management
- category: gestao
- priority: alta

## Objetivo
Distribuir o novo cliente ao agente especialista mais adequado conforme regime tributário, atividade econômica, complexidade e carga de trabalho atual do escritório, garantindo atendimento especializado e balanceado.

## Pré-condições
- [ ] Ficha do cliente preenchida (ficha-cliente.md)
- [ ] Regime tributário definido e aprovado
- [ ] Serviços contratados definidos
- [ ] Análise de complexidade realizada
- [ ] Agente @case-manager ativo

## Passos

### 1. Classificar o Cliente
- [ ] Regime tributário: MEI / Simples Nacional / Lucro Presumido / Lucro Real
- [ ] Porte: MEI / ME / EPP / Médio / Grande
- [ ] Complexidade: baixa / média / alta
  - [ ] Baixa: poucas NFs, sem folha ou poucos empregados, regime simples
  - [ ] Média: volume moderado de NFs, folha de pagamento, obrigações acessórias padrão
  - [ ] Alta: muitas NFs, folha grande, SPED completo, operações interestaduais, ST
- [ ] Atividade: comércio / indústria / serviços / mista
- [ ] Especificidades: importação/exportação, construção civil, agronegócio, etc.

### 2. Matriz de Distribuição por Regime
- [ ] **MEI →** @simples (acompanhamento simplificado)
- [ ] **Simples Nacional →** @simples (escrituração e PGDAS-D)
- [ ] **Lucro Presumido →** @lucro-presumido (escrituração, DCTF, EFD, ECF)
- [ ] **Lucro Real →** @lucro-real (escrituração completa, LALUR, todos os SPEDs)

### 3. Distribuir Serviços Complementares
- [ ] Folha de pagamento → @folha (independente do regime)
- [ ] eSocial e DCTFWeb → @folha
- [ ] SPED Contábil e Fiscal → @sped
- [ ] Obrigações acessórias estaduais → @fiscal
- [ ] Planejamento tributário → @strategist/@tributario
- [ ] Consultoria contábil → @escrituracao

### 4. Verificar Capacidade
- [ ] Conferir carga atual do agente designado (número de clientes ativos)
- [ ] Se carga excessiva: redistribuir ou alertar contador para reforço
- [ ] Garantir que nenhum agente ultrapasse a capacidade segura
- [ ] Considerar sazonalidade (janeiro: Simples; maio: ECD; julho: ECF)

### 5. Configurar Calendário do Cliente
- [ ] Registrar todas as obrigações acessórias no calendário
- [ ] Configurar alertas de prazo (controle-prazos.md)
- [ ] Definir datas de entrega de documentos pelo cliente
- [ ] Programar fechamento mensal

### 6. Comunicação
- [ ] Notificar agente designado com a ficha do cliente
- [ ] Notificar cliente sobre o responsável pelo atendimento
- [ ] Enviar cronograma de trabalho ao cliente
- [ ] Agendar primeira reunião de alinhamento (se necessário)
- [ ] Registrar distribuição no histórico do cliente

## Output
- Cliente distribuído ao agente especialista adequado
- Calendário de obrigações configurado
- Cronograma de trabalho definido
- Comunicações enviadas (agente e cliente)
- Registro no sistema de gestão

## Próximo Passo
O agente designado inicia os trabalhos conforme serviços contratados. @case-manager monitora via `controle-prazos.md` e acompanha o andamento.
