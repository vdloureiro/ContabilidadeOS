# Task: Integralização de Bens ao Capital Social

## Metadata
- id: integralizacao-bens
- agent: @holding
- type: execution
- category: holding
- priority: alta

## Objetivo
Planejar e executar a integralização de bens (imóveis, veículos, investimentos, participações societárias) ao capital social da holding, aproveitando a imunidade de ITBI prevista na CF/88 e a possibilidade de transferência pelo valor contábil (Lei 9.249/95).

## Pré-condições
- [ ] Holding constituída ou contrato social aprovado
- [ ] Mapa patrimonial completo com todos os bens a integralizar
- [ ] Declaração de IR dos sócios (para obter valor contábil dos bens)
- [ ] Certidões de matrícula atualizadas (para imóveis)
- [ ] Documentos de propriedade (veículos, investimentos, participações)

## Passos

### 1. Levantamento dos Bens
- [ ] Listar todos os bens a integralizar com:
  - Descrição completa do bem
  - Valor declarado no IR (custo de aquisição)
  - Valor de mercado estimado
  - Situação documental (livre de ônus?)
  - Renda gerada (se houver)
- [ ] Verificar se há ônus sobre os bens (hipoteca, alienação fiduciária, penhora)
- [ ] Verificar se há inquilinos (contratos de locação vigentes)
- [ ] Obter certidões de matrícula atualizadas (imóveis)

### 2. Definição do Valor de Integralização
- [ ] **Opção 1 — Valor contábil (art. 23, Lei 9.249/95):**
  - Transferir pelo valor declarado na DIRPF
  - Não gera IR sobre ganho de capital para o sócio
  - Capital social será igual ao valor contábil total
  - Mais comum e vantajoso tributariamente
- [ ] **Opção 2 — Valor de mercado:**
  - Transferir pelo valor justo de mercado
  - Diferença entre valor IR e valor mercado = ganho de capital (IR 15% a 22,5%)
  - Necessário laudo de avaliação
  - Pode ser vantajoso se o sócio quiser "atualizar" o valor dos bens
- [ ] Recomendar opção mais adequada ao cliente com justificativa

### 3. Análise de ITBI
- [ ] Verificar imunidade constitucional (art. 156, §2°, I, CF/88):
  - **Regra:** ITBI não incide na integralização de bens ao capital social
  - **Exceção:** Se atividade preponderante da empresa for compra/venda/locação de imóveis
- [ ] Analisar atividade preponderante:
  - Verificar receita operacional nos 2 anos antes e 3 anos depois da integralização
  - Se mais de 50% da receita vier de imóveis, perde a imunidade
  - CNAE 6462-0/00 (holding) geralmente mantém a imunidade
- [ ] Verificar Tema 796 do STF:
  - ITBI não incide sobre valor que exceder o capital social integralizado
  - Se o imóvel vale mais que a quota, o excedente NÃO tem ITBI
- [ ] Consultar legislação municipal específica
- [ ] Se imunidade aplicável, preparar declaração de não incidência

### 4. Formalização da Integralização
- [ ] **Para imóveis:**
  - Incluir bens na alteração contratual / contrato social
  - Registrar alteração na Junta Comercial
  - Levar instrumento ao Cartório de Registro de Imóveis (CRI)
  - Solicitar averbação da transferência na matrícula
  - Apresentar declaração de ITBI (imunidade ou pagamento)
  - Prazo: CRI exige apresentação em 30 dias do registro na Junta
- [ ] **Para veículos:**
  - Transferir propriedade no DETRAN
  - Emitir novo CRV em nome da holding
  - Verificar IPVA proporcional
- [ ] **Para participações societárias:**
  - Alterar contrato social da empresa cujas quotas são integralizadas
  - Registrar na Junta Comercial a cessão de quotas
  - Atualizar quadro societário
- [ ] **Para investimentos financeiros:**
  - Transferir titularidade na instituição financeira
  - Observar come-cotas e tributação na transferência
  - Verificar se há IR sobre rendimentos acumulados

### 5. Reflexos Contábeis e Fiscais
- [ ] Contabilizar na holding:
  - D: Imóveis / Veículos / Investimentos (Ativo)
  - C: Capital Social (PL)
- [ ] Atualizar DIRPF do sócio:
  - Baixar bens da declaração de IR pessoa física
  - Incluir quotas da holding na ficha "Bens e Direitos"
- [ ] Se valor de mercado:
  - Apurar ganho de capital do sócio (GCAP)
  - Recolher DARF com código 4600
- [ ] Se valor contábil:
  - Sem IR a pagar
  - Informar na DIRPF a transferência

### 6. Verificação e Aprovação
- [ ] Submeter cálculos ao `@verificador` (ITBI, IR, valores)
- [ ] Submeter parecer ao `@reviewer`
- [ ] Apresentar ao contador para aprovação (checkpoint humano)
- [ ] Acompanhar registros em todos os órgãos

## Output
- Planilha de bens a integralizar (com valores contábil e mercado)
- Parecer sobre ITBI (imunidade ou incidência)
- Cálculo de IR sobre ganho de capital (se valor de mercado)
- Checklist de documentos por tipo de bem
- Cronograma de registro em cada órgão
- Lançamentos contábeis da integralização

## Próximo Passo
Após integralização, configurar escrituração contábil da holding via `@escrituracao`, apuração fiscal via `@fiscal` ou `@lucro-presumido`, e obrigações acessórias via `@sped` e `@case-manager`.
