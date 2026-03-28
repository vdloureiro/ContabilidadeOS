# Task: Gerar Eventos do eSocial

## Metadata
- id: gerar-esocial
- agent: @folha
- type: execution
- category: folha
- priority: critical

## Objetivo
Gerar e transmitir os eventos do eSocial conforme leiaute vigente, garantindo a correta prestação de informações trabalhistas, previdenciárias e fiscais ao governo federal em tempo hábil.

## Pré-condições
- [ ] Cadastro do empregador no eSocial ativo
- [ ] Certificado digital e-CNPJ válido
- [ ] Folha de pagamento processada (processar-folha.md)
- [ ] Tabelas do eSocial atualizadas (rubricas, lotações, cargos, horários)
- [ ] Ambiente de produção do eSocial acessível

## Passos

### 1. Eventos de Tabelas (Grupo 1) — quando houver alteração
- [ ] S-1000: Informações do empregador (cadastro inicial ou alteração)
- [ ] S-1005: Tabela de estabelecimentos
- [ ] S-1010: Tabela de rubricas (verbas da folha)
- [ ] S-1020: Tabela de lotações tributárias
- [ ] S-1070: Tabela de processos administrativos/judiciais

### 2. Eventos Não Periódicos (Grupo 2) — conforme ocorrência
- [ ] S-2190: Registro preliminar de trabalhador (até 1 dia antes da admissão)
- [ ] S-2200: Cadastramento inicial / Admissão de trabalhador
- [ ] S-2205: Alteração de dados cadastrais
- [ ] S-2206: Alteração de contrato de trabalho
- [ ] S-2230: Afastamento temporário (doença, acidente, licenças)
- [ ] S-2250: Aviso prévio
- [ ] S-2299: Desligamento (rescisão)
- [ ] S-2300: Trabalhador sem vínculo empregatício (início)
- [ ] S-2399: Trabalhador sem vínculo — término
- [ ] S-2400: Cadastro de beneficiário (previdência complementar)
- [ ] S-3000: Exclusão de eventos (quando necessário retificar)

### 3. Eventos Periódicos (Grupo 3) — mensal
- [ ] S-1200: Remuneração de trabalhador vinculado
  - [ ] Rubricas: salário, horas extras, adicionais, descontos
  - [ ] Informar todos os empregados com remuneração no mês
- [ ] S-1202: Remuneração de servidor público (se aplicável)
- [ ] S-1207: Benefícios previdenciários (se RPPS)
- [ ] S-1210: Pagamentos de rendimentos do trabalho
  - [ ] Data efetiva do pagamento
  - [ ] Descontos de IRRF
- [ ] S-1260: Comercialização da produção rural (se aplicável)
- [ ] S-1270: Contratação de avulsos não portuários (se aplicável)
- [ ] S-1280: Informações complementares aos eventos periódicos
  - [ ] Desoneração da folha (CPRB)
  - [ ] Indicativo de substituição

### 4. Evento de Fechamento
- [ ] S-1299: Fechamento dos eventos periódicos
  - [ ] Indica que todos os eventos do mês foram transmitidos
  - [ ] Gera os totalizadores automáticos do eSocial
  - [ ] Verificar retorno dos totalizadores (S-5001, S-5002, S-5003, S-5011, S-5012, S-5013)
- [ ] Conferir totalizadores:
  - [ ] S-5001: Totalizador por trabalhador (contribuições previdenciárias)
  - [ ] S-5002: Totalizador IRRF por trabalhador
  - [ ] S-5003: Totalizador FGTS por trabalhador
  - [ ] S-5011: Totalizador de contribuições previdenciárias patronais
  - [ ] S-5013: Totalizador FGTS consolidado

### 5. Validação e Conferência
- [ ] Conferir protocolo de recebimento de cada evento
- [ ] Verificar se há eventos com status "rejeitado"
- [ ] Corrigir e retransmitir eventos rejeitados
- [ ] Conferir totalizadores vs folha de pagamento processada
- [ ] Garantir consistência entre S-1200, S-1210 e totalizadores

## Output
- Todos os eventos do mês transmitidos e aceitos
- Protocolos de recebimento de cada evento
- Totalizadores conferidos (S-5001 a S-5013)
- Relatório de eventos transmitidos no mês
- Base pronta para DCTFWeb

## Próximo Passo
Encaminhar para `gerar-dctfweb.md` (a DCTFWeb usa os totalizadores do eSocial). Informar @case-manager da transmissão.
