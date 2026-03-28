# ContabilidadeOS — Guia do Usuário

> Framework de Orquestração Multi-Agente para Prática Contábil v1.0.0

---

## Início Rápido

### 1. Ative um agente

Cada agente é ativado com o prefixo `@`:

```
@intake          → Triagem e cadastro de novo cliente
@strategist      → Planejamento tributário e análise de regime
@researcher      → Pesquisa de normas e legislação
@escrituracao    → Escrituração contábil
@fiscal          → Escrita fiscal e apuração de impostos
@folha           → Folha de pagamento e DP
@sped            → SPED e obrigações digitais
@simples         → Simples Nacional
@lucro-real      → Lucro Real
@lucro-presumido → Lucro Presumido
@auditoria       → Auditoria interna
@societario      → Abertura, alteração e baixa de empresas
@verificador     → Verificação de conformidade
@reviewer        → Revisão de qualidade
@case-manager    → Gestão de prazos e obrigações
@holding         → Holdings e planejamento patrimonial/sucessório
```

### 2. Use comandos

Cada agente tem comandos prefixados com `*`:

```
@fiscal *apurar-icms           → Apurar ICMS do período
@folha *processar-folha        → Processar folha de pagamento
@sped *gerar-ecd               → Gerar SPED Contábil
@simples *calcular-das         → Calcular DAS do mês
@lucro-real *apurar-irpj       → Apurar IRPJ Lucro Real
@reviewer *revisar             → Revisar documento
@case-manager *prazos          → Ver prazos próximos
```

### 3. Siga o fluxo

O fluxo recomendado para um cliente novo é:

```
@intake *atender
  → @strategist *comparar-regimes
    → [Contador aprova regime]
      → @especialista *executar
        → @verificador *verificar
          → @reviewer *revisar
            → [Contador aprova documento final]
```

---

## Agentes Disponíveis

### Core

| Agente | ID | Papel | Comandos-chave |
|--------|-----|-------|----------------|
| Dra. Acolhida | `@intake` | Triagem | `*atender`, `*ficha`, `*classificar` |
| Dr. Planejador | `@strategist` | Estratégia | `*comparar-regimes`, `*planejamento`, `*parecer` |
| Dra. Norma | `@researcher` | Pesquisa | `*legislacao`, `*nbcs`, `*instrucao-normativa` |
| Dr. Conferente | `@verificador` | Verificação | `*verificar`, `*verificar-calculos`, `*selo` |
| Dr. Revisor | `@reviewer` | Revisão | `*revisar`, `*gate`, `*checklist` |
| Dra. Gestora | `@case-manager` | Gestão | `*prazos`, `*clientes`, `*distribuir` |

### Especialistas

| Agente | ID | Área | Comandos-chave |
|--------|-----|------|----------------|
| Dr. Lançamento | `@escrituracao` | Escrituração | `*escriturar`, `*conciliacao-bancaria`, `*balancete` |
| Dra. Fiscal | `@fiscal` | Fiscal | `*apurar-icms`, `*apurar-pis-cofins`, `*gerar-guia` |
| Dr. Tributo | `@tributario` | Tributário | `*planejar`, `*simular-regime`, `*beneficios-fiscais` |
| Dra. Pessoal | `@folha` | DP/Folha | `*processar-folha`, `*calcular-rescisao`, `*esocial` |
| Dr. Digital | `@sped` | SPED | `*gerar-ecd`, `*gerar-ecf`, `*validar-sped` |
| Dra. Simplifica | `@simples` | Simples | `*calcular-das`, `*pgdas`, `*fator-r` |
| Dr. Apuração | `@lucro-real` | Lucro Real | `*apurar-irpj`, `*lalur`, `*prejuizo-fiscal` |
| Dra. Presunção | `@lucro-presumido` | Lucro Presumido | `*apurar-irpj`, `*calcular-presuncao` |
| Dr. Auditor | `@auditoria` | Auditoria | `*auditar`, `*controles-internos`, `*relatorio-auditoria` |
| Dra. Empresa | `@societario` | Societário | `*abrir-empresa`, `*alterar-contrato`, `*encerrar-empresa` |
| Dr. Global | `@internacional` | Internacional | `*converter-ifrs`, `*consolidacao` |
| Dra. Campo | `@rural` | Rural | `*lcdpr`, `*funrural`, `*ativo-biologico` |
| Dr. Público | `@publica` | Pública | `*orcamento`, `*empenho`, `*lrf` |
| Dra. Social | `@terceiro-setor` | 3° Setor | `*escriturar-ong`, `*cebas`, `*prestacao-contas` |
| Dr. Patrimônio | `@holding` | Holdings | `*estruturar`, `*sucessao`, `*integralizar`, `*simular` |

---

## Equipes (Agent Teams)

| Equipe | Descrição | Uso |
|--------|-----------|-----|
| `team-full` | Escritório completo | Todas as áreas |
| `team-fiscal` | Equipe fiscal | Fechamento mensal/anual |
| `team-folha` | Equipe DP | Folha de pagamento |
| `team-sped` | Equipe SPED | Obrigações digitais |
| `team-auditoria` | Equipe auditoria | Revisão interna |
| `team-consultivo` | Equipe consultiva | Planejamento tributário |
| `team-holding` | Equipe holding | Planejamento patrimonial e sucessório |

---

## Workflows

| Workflow | Descrição |
|----------|-----------|
| `client-intake-cycle` | Cadastro → Análise de Regime → Distribuição |
| `monthly-closing-cycle` | Coleta → Escrituração → Apuração → Revisão → Transmissão |
| `annual-closing-cycle` | Fechamento → Demonstrações → SPED → Revisão → Transmissão |
| `payroll-cycle` | Coleta → Processamento → Encargos → eSocial → Revisão |
| `audit-cycle` | Planejamento → Execução → Relatório → Revisão |
| `holding-structuring-cycle` | Diagnóstico → Simulação → Estruturação → Constituição → Integralização |

---

## Princípios Fundamentais

1. **Ética CFC** — Todo output respeita o Código de Ética do Contador
2. **Sigilo** — Dados de clientes nunca são cruzados
3. **Fundamentação** — Toda orientação tem base normativa
4. **Prazos** — Alertas automáticos sobre obrigações acessórias
5. **Qualidade** — Verificação e revisão obrigatórias
6. **Human-in-the-loop** — Contador humano aprova decisões finais

---

## Configuração

- `project-config.yaml` — Configure seu escritório (nome, CRC, estado, áreas)
- `core-config.yaml` — Configurações do sistema (prazos, alertas, modelo de IA)

---

*"A contabilidade é a linguagem dos negócios." — Warren Buffett*
