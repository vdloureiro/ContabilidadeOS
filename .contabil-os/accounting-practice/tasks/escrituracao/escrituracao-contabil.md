# Task: Escrituração Contábil Mensal

## Metadata
- id: escrituracao-contabil
- agent: @escrituracao
- type: execution
- category: escrituracao
- priority: critical

## Objetivo
Realizar a escrituração contábil mensal do cliente conforme as Normas Brasileiras de Contabilidade (NBC), registrando todos os fatos contábeis no Livro Diário e Livro Razão, mantendo a integridade e fidedignidade das informações patrimoniais.

## Pré-condições
- [ ] Documentação do mês recebida (NFs, extratos, comprovantes)
- [ ] Plano de contas configurado para o cliente
- [ ] Mês anterior conciliado e fechado
- [ ] Conciliação bancária do mês em andamento ou concluída

## Passos

### 1. Recebimento e Organização dos Documentos
- [ ] Conferir documentos recebidos vs checklist mensal
- [ ] Identificar documentos faltantes e solicitar ao cliente
- [ ] Organizar por tipo: receitas, despesas, folha, impostos, bancário
- [ ] Verificar autenticidade e validade dos documentos

### 2. Classificação Contábil
- [ ] Classificar cada documento conforme plano de contas
- [ ] Aplicar regime de competência (NBC TG Estrutura Conceitual)
- [ ] Identificar fatos contábeis: permutativos, modificativos, mistos
- [ ] Verificar se há lançamentos de ajuste necessários
- [ ] Tratar provisões e apropriações (férias, 13º, depreciação)

### 3. Lançamentos no Livro Diário
- [ ] Registrar lançamentos em ordem cronológica
- [ ] Garantir partida dobrada (Débito = Crédito) em cada lançamento
- [ ] Incluir histórico descritivo em cada lançamento
- [ ] Referenciar documento suporte (NF, recibo, extrato)
- [ ] Lançar depreciação/amortização dos ativos

### 4. Razão Contábil
- [ ] Verificar movimentação de cada conta
- [ ] Conferir saldos (devedores e credores)
- [ ] Identificar contas com saldo invertido (anomalia)
- [ ] Verificar contas transitórias e de compensação

### 5. Balancete de Verificação
- [ ] Gerar balancete do período
- [ ] Conferir: total de débitos = total de créditos
- [ ] Comparar com mês anterior (variações significativas)
- [ ] Verificar consistência dos saldos patrimoniais
- [ ] Identificar distorções ou erros

### 6. Lançamentos de Ajuste
- [ ] Provisão de férias e 13º salário
- [ ] Depreciação mensal do ativo imobilizado
- [ ] Amortização de intangíveis
- [ ] Apropriação de despesas antecipadas
- [ ] Ajuste de estoque (se aplicável)

## Output
- Livro Diário do mês escriturado
- Livro Razão atualizado
- Balancete de Verificação do período
- Relatório de pendências e ajustes realizados
- Mês pronto para apuração fiscal

## Próximo Passo
Encaminhar para @fiscal executar `escrituracao-fiscal.md` e `apuracao-impostos.md`. Após fechamento fiscal, submeter para @verificador via `revisar-calculos.md`.
