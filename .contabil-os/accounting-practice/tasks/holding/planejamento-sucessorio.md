# Task: Planejamento Sucessório via Holding

## Metadata
- id: planejamento-sucessorio
- agent: @holding
- type: execution
- category: holding
- priority: alta

## Objetivo
Elaborar planejamento sucessório completo utilizando holding como instrumento de transmissão patrimonial em vida, com doação de quotas, reserva de usufruto, cláusulas protetivas e governança familiar, evitando inventário judicial e reduzindo custos tributários.

## Pré-condições
- [ ] Holding estruturada ou em processo de estruturação (estruturar-holding.md)
- [ ] Mapa patrimonial completo e atualizado
- [ ] Informações familiares detalhadas:
  - Cônjuge(s) e regime de bens
  - Filhos (maiores, menores, incapazes)
  - Netos (se aplicável)
  - Outros herdeiros ou beneficiários
- [ ] Declaração de IR atualizada do patriarca/matriarca
- [ ] Legislação de ITCMD do estado do doador conhecida

## Passos

### 1. Mapeamento Familiar e Patrimonial
- [ ] Elaborar árvore genealógica com todos os potenciais herdeiros
- [ ] Identificar herdeiros necessários (descendentes, ascendentes, cônjuge — art. 1.845, CC)
- [ ] Verificar regime de bens de cada membro casado
- [ ] Identificar menores de idade e incapazes (necessidade de autorização judicial)
- [ ] Levantar patrimônio total (bens na holding + bens fora da holding)
- [ ] Calcular legítima (50% do patrimônio — art. 1.846, CC) e parte disponível
- [ ] Identificar conflitos familiares potenciais

### 2. Estratégia de Doação de Quotas
- [ ] Definir percentual de quotas a doar para cada herdeiro
- [ ] Respeitar a legítima (não pode doar mais de 50% a herdeiro em detrimento dos demais)
- [ ] Calcular ITCMD sobre doação (alíquota do estado do doador)
- [ ] Verificar se estado aplica alíquota progressiva ou fixa
- [ ] Avaliar doação parcelada ao longo de anos (diluir ITCMD onde há faixa de isenção)
- [ ] Preparar instrumento de doação com as cláusulas:
  - **Reserva de usufruto vitalício** — Doador mantém administração e recebimento de lucros
  - **Inalienabilidade** — Donatário não pode vender sem autorização
  - **Impenhorabilidade** — Protege de dívidas do donatário
  - **Incomunicabilidade** — Não se comunica com cônjuge do donatário
  - **Reversão** — Se donatário falecer antes, quotas voltam ao doador (art. 547, CC)

### 3. Governança Familiar
- [ ] Elaborar acordo de sócios/quotistas com regras claras:
  - Quem administra a holding (e quem sucede)
  - Como decisões são tomadas (quórum ordinário e qualificado)
  - Política de distribuição de lucros
  - Regras para admissão de novos sócios
  - Restrições à cessão de quotas
  - Mecanismo de avaliação de quotas (em caso de saída)
  - Mediação/arbitragem para conflitos
- [ ] Definir conselho familiar ou de administração (se aplicável)
- [ ] Estabelecer regras para próximas gerações
- [ ] Documentar tudo formalmente (não apenas verbal)

### 4. Análise de Economia na Sucessão
- [ ] Calcular custo de inventário judicial sem holding:
  - ITCMD sobre valor venal dos bens
  - Custas judiciais (variam por estado)
  - Honorários advocatícios (geralmente 6-10% do espólio)
  - Tempo médio do processo (2-5 anos)
  - Bloqueio de bens durante o processo
- [ ] Calcular custo com holding:
  - ITCMD sobre doação de quotas (base: valor das quotas, não dos imóveis)
  - Custos de constituição e manutenção da holding
  - Sem inventário necessário (quotas já estão em nome dos herdeiros)
  - Transição imediata da gestão (usufruto se encerra, administrador sucessor assume)
- [ ] Demonstrar economia total e timeline

### 5. Simulação de Cenários
- [ ] Cenário 1: Patriarca(s) falecem — o que acontece com a holding
- [ ] Cenário 2: Herdeiro se divorcia — como as cláusulas protegem
- [ ] Cenário 3: Herdeiro contrai dívidas — impenhorabilidade
- [ ] Cenário 4: Conflito entre herdeiros — mecanismo de resolução
- [ ] Cenário 5: Venda de patrimônio — como funciona a decisão
- [ ] Cenário 6: Novo casamento do patriarca — impacto nas quotas

### 6. Formalização
- [ ] Elaborar parecer de planejamento sucessório
- [ ] Submeter cálculos ao `@verificador`
- [ ] Submeter parecer ao `@reviewer`
- [ ] Apresentar ao contador/cliente (checkpoint humano)
- [ ] Após aprovação, formalizar doações
- [ ] Registrar alteração contratual na Junta Comercial
- [ ] Declarar doações na DIRPF (doador e donatários)
- [ ] Recolher ITCMD no estado competente
- [ ] Atualizar contrato social com nova composição societária

## Output
- Parecer de planejamento sucessório
- Simulação comparativa: inventário judicial vs holding
- Minuta de instrumento de doação de quotas
- Acordo de sócios atualizado
- Cronograma de implementação
- Guia ITCMD com valores calculados
- Mapa de quotas antes e depois da doação

## Próximo Passo
Formalizar doações, registrar na Junta Comercial via `@societario`, declarar na DIRPF via `@fiscal`, e configurar obrigações acessórias da holding via `@case-manager`.
