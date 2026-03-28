# Task: Controle de Prazos e Obrigações

## Metadata
- id: controle-prazos
- agent: @case-manager
- type: management
- category: gestao
- priority: critical
- severity: BLOCK

## Objetivo
Monitorar e gerenciar todos os prazos de obrigações acessórias, principais e trabalhistas de todos os clientes do escritório, garantindo que nenhuma obrigação seja entregue em atraso. Atrasos geram multas automáticas e prejuízos ao cliente.

## Pré-condições
- [ ] Calendário de obrigações configurado por cliente
- [ ] Regime tributário de cada cliente definido
- [ ] Agente @case-manager ativo
- [ ] Sistema de alertas configurado

## Passos

### 1. Mapear Obrigações por Cliente
- [ ] Identificar todas as obrigações aplicáveis conforme regime tributário
- [ ] **Simples Nacional:** PGDAS-D (mensal), DEFIS (anual), DIRF, RAIS, eSocial, DCTFWeb
- [ ] **Lucro Presumido:** DCTF, EFD-Contribuições, DIRF, ECF, ECD, RAIS, eSocial, DCTFWeb
- [ ] **Lucro Real:** DCTF, EFD-Contribuições, EFD ICMS/IPI, ECF, ECD, DIRF, RAIS, eSocial, DCTFWeb, LALUR
- [ ] Obrigações estaduais: GIA, DeSTDA, SINTEGRA (conforme estado)
- [ ] Obrigações municipais: DES, GISS (conforme município)

### 2. Calendário Mensal de Vencimentos
- [ ] Dia 07: FGTS (GRF) do mês anterior
- [ ] Dia 10: GPS/DARF Previdenciário (se não DCTFWeb)
- [ ] Dia 15: EFD-Contribuições, EFD ICMS/IPI do mês anterior
- [ ] Dia 20: DAS (Simples Nacional), PGDAS-D, DARF PIS/COFINS, INSS (DCTFWeb)
- [ ] Dia 25: ICMS (varia por estado), ISS (varia por município)
- [ ] Último dia útil: IRPJ/CSLL trimestral (Lucro Presumido/Real), DCTF, IRRF
- [ ] eSocial: eventos conforme tipo (S-2200 até 1 dia antes da admissão, etc.)

### 3. Calendário Anual de Vencimentos
- [ ] Janeiro: opção pelo Simples Nacional, opção Lucro Real/Presumido
- [ ] Fevereiro: DIRF (último dia útil), RAIS
- [ ] Março: DEFIS (Simples Nacional — 31/03)
- [ ] Maio: ECD/SPED Contábil (último dia útil)
- [ ] Julho: ECF (último dia útil)
- [ ] Dezembro: DCTFWeb 13º salário (dia 20)

### 4. Sistema de Alertas
- [ ] Alerta verde (15 dias antes): obrigação pendente — iniciar preparação
- [ ] Alerta amarelo (7 dias antes): obrigação pendente — status urgente
- [ ] Alerta vermelho (3 dias antes): obrigação pendente — prioridade máxima
- [ ] Alerta crítico (dia do vencimento): DEVE ser entregue HOJE
- [ ] Notificar agente responsável em cada alerta
- [ ] Notificar contador humano em alertas vermelho e crítico

### 5. Monitoramento Diário
- [ ] Verificar obrigações vencendo nos próximos 7 dias
- [ ] Verificar status de cada obrigação: preparando / revisando / pronta / transmitida
- [ ] Identificar gargalos (cliente não enviou documentos, agente atrasado)
- [ ] Escalar bloqueios ao contador humano
- [ ] Registrar transmissões realizadas (protocolo, recibo)

### 6. Multas e Penalidades (referência)
- [ ] ECD em atraso: R$ 500/mês (Lucro Real) ou R$ 100/mês (demais)
- [ ] ECF em atraso: 0,25% do lucro líquido por mês (mín. R$ 100, máx. R$ 50.000)
- [ ] DCTF em atraso: 2% ao mês sobre tributos declarados (mín. R$ 200)
- [ ] EFD em atraso: R$ 500/mês (Lucro Real) ou R$ 100/mês (demais)
- [ ] eSocial em atraso: multa conforme evento (varia de R$ 402,53 a R$ 181.284,63)
- [ ] DCTFWeb em atraso: multa mínima de R$ 200 (sem débitos) ou R$ 500 (com débitos)

## Output
- Dashboard de prazos atualizado (por cliente e consolidado)
- Lista de obrigações vencendo nos próximos 30 dias
- Alertas emitidos e status de cada obrigação
- Relatório de obrigações transmitidas no mês
- Histórico de cumprimento (para análise de performance)

## Próximo Passo
Executar continuamente. Distribuir tarefas pendentes aos agentes responsáveis. Escalar atrasos ao contador humano imediatamente.
