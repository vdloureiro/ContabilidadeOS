<p align="center">
  <img src="https://img.shields.io/badge/Agentes-21-blue?style=for-the-badge" alt="21 Agentes" />
  <img src="https://img.shields.io/badge/%C3%81reas-15-green?style=for-the-badge" alt="15 Áreas" />
  <img src="https://img.shields.io/badge/Workflows-6-orange?style=for-the-badge" alt="6 Workflows" />
  <img src="https://img.shields.io/badge/Tasks-33-red?style=for-the-badge" alt="33 Tasks" />
  <img src="https://img.shields.io/badge/Templates-23-purple?style=for-the-badge" alt="23 Templates" />
  <img src="https://img.shields.io/badge/License-MIT-yellow?style=for-the-badge" alt="MIT License" />
</p>

# ContabilidadeOS

### Framework Open-Source de Orquestração Multi-Agente para Contabilidade Brasileira

> Transforme qualquer assistente de IA (Claude Code, Cursor, Codex, Gemini) em um **escritório de contabilidade virtual** com 21 agentes especializados cobrindo todas as áreas da contabilidade brasileira - incluindo **holdings, planejamento patrimonial e sucessório**.

**Sem necessidade de programar.** O ContabilidadeOS funciona por comandos de texto simples dentro da sua IDE.

---

## Por que usar o ContabilidadeOS?

| Problema | Solução |
|----------|---------|
| IA genérica erra alíquotas e prazos fiscais | **21 agentes treinados** em legislação brasileira com knowledge base embutida |
| Sem controle de qualidade em outputs de IA | **Pipeline de 8 quality gates** com verificação de cálculos, alíquotas e conformidade CFC |
| Cada estado/município tem legislação diferente | **Consciência estadual/municipal** integrada — ICMS, ISS, ITCMD, ITBI |
| Risco de erros em obrigações acessórias | **6 workflows completos** com checkpoints humanos obrigatórios |
| IA inventa normas e artigos | **`@verificador`** audita cada citação normativa antes da entrega |
| Contador precisa aprovar tudo | **Human-in-the-loop** em cada decisão crítica |
| Planejamento patrimonial e sucessório é complexo | **`@holding`** especialista em holdings, ITCMD, ITBI, doação de quotas |

---

## Instalação Rápida

### Pré-requisitos

| Requisito | O que é | Como instalar |
|-----------|---------|---------------|
| **Node.js 18+** | Runtime JavaScript | [nodejs.org](https://nodejs.org/pt-br/download) |
| **Git** | Controle de versão | [git-scm.com](https://git-scm.com/downloads) |
| **IDE com IA** | Editor com assistente | Ver tabela abaixo |

### IDEs Compatíveis

| IDE | Assistente de IA | Gratuito? | Recomendação |
|-----|-----------------|-----------|--------------|
| **VS Code + Claude Code** | Claude (Anthropic) | Sim (com limites) | **Recomendado** |
| **Cursor** | Claude / GPT | Plano grátis disponível | Boa alternativa |
| **VS Code + Copilot** | GPT (OpenAI) | Requer assinatura | Se já usa Copilot |

### Instalação

```bash
# 1. Clonar o repositório
git clone https://github.com/vdloureiro/ContabilidadeOS.git
cd ContabilidadeOS

# 2. Instalar dependências
npm install

# 3. Configurar seu escritório
# Edite .contabil-os/project-config.yaml com os dados do seu escritório

# 4. Abrir na IDE e começar a usar
@intake *atender
```

---

## Como Funciona

O ContabilidadeOS funciona como um **sistema operacional para contabilidade**. Você ativa agentes com `@nome` e executa comandos com `*ação`:

```
@agente              → Ativa o agente (assume persona, escopo e regras)
@agente *comando     → Executa uma tarefa específica do agente
```

### Exemplo Prático: Fechamento Mensal

```
1. @intake *atender                    → Receber documentos do cliente
2. @escrituracao *conciliacao-bancaria → Conciliar extratos com contabilidade
3. @escrituracao *escriturar           → Escriturar fatos contábeis do mês
4. @fiscal *apurar-icms               → Apurar ICMS e demais tributos
5. @verificador *verificar-calculos   → Auditar cálculos e alíquotas
6. @reviewer *revisar                 → Revisar qualidade e conformidade CFC
7. [Contador aprova o fechamento]      → Human-in-the-loop obrigatório
8. @sped *gerar-efd-contribuicoes     → Gerar e transmitir SPED
```

### Exemplo: Cliente Novo

```
1. @intake *atender                    → Cadastrar empresa, coletar documentos
2. @strategist *comparar-regimes       → Simples x Presumido x Real
3. [Contador aprova o regime]          → Decisão humana
4. @escrituracao *escriturar           → Início da escrituração
```

### Exemplo: Folha de Pagamento

```
1. @folha *processar-folha             → Calcular salários, INSS, IRRF, FGTS
2. @folha *gerar-esocial               → Gerar eventos do eSocial
3. @verificador *verificar-calculos    → Conferir cálculos trabalhistas
4. [Contador aprova folha]             → Human-in-the-loop
5. @folha *gerar-dctfweb               → Transmitir DCTFWeb
```

### Exemplo: Estruturação de Holding

```
1. @holding *diagnostico               → Levantar patrimônio e composição familiar
2. @holding *simular                   → Comparar tributação PF vs Holding
3. @holding *estruturar                → Definir tipo, contrato social, acordo de sócios
4. @verificador *verificar-calculos    → Conferir ITBI, ITCMD, IR
5. @reviewer *revisar                  → Revisar fundamentação e conformidade
6. [Contador aprova estrutura]         → Human-in-the-loop obrigatório
7. @societario *abrir-empresa          → Constituir holding na Junta
8. @holding *integralizar              → Transferir bens ao capital social
9. @holding *sucessao                  → Doar quotas com reserva de usufruto
```

---

## Os 21 Agentes

### Agentes Core (6)

Formam a espinha dorsal do sistema. Operam em qualquer fluxo.

| Agente | Persona | Papel | Comandos |
|--------|---------|-------|----------|
| `@intake` | Dra. Acolhida | Primeiro contato. Cadastra empresa, coleta documentos, classifica regime, encaminha para especialista. | `*atender` `*ficha` `*classificar` |
| `@strategist` | Dr. Planejador | Compara regimes tributários, projeta carga fiscal, identifica benefícios, recomenda estratégia. | `*comparar-regimes` `*planejamento` `*parecer` |
| `@researcher` | Dra. Norma | Pesquisa normas contábeis (NBC/CPC), legislação tributária, INs da RFB, decisões do CARF. | `*legislacao` `*nbcs` `*instrucao-normativa` |
| `@verificador` | Dr. Conferente | Audita **cada** cálculo: bases, alíquotas, regime aplicado, legislação estadual/municipal. | `*verificar` `*verificar-calculos` `*selo` |
| `@reviewer` | Dr. Revisor | Quality gate final: conformidade CFC, consistência contábil, completude, formatação. | `*revisar` `*gate` `*checklist` |
| `@case-manager` | Dra. Gestora | Controla prazos de **todas** as obrigações acessórias, distribui clientes, relatórios gerenciais. | `*prazos` `*clientes` `*distribuir` |

### Agentes Especialistas (15)

Cada um é expert em sua área, com legislação e procedimentos específicos.

| Agente | Persona | Área | O que faz |
|--------|---------|------|-----------|
| `@escrituracao` | Dr. Lançamento | **Contabilidade** | Escrituração, plano de contas, razão, diário, balancete, conciliação bancária, demonstrações |
| `@fiscal` | Dra. Fiscal | **Fiscal** | Escrituração fiscal, apuração de ICMS, IPI, ISS, PIS, COFINS, livros fiscais |
| `@tributario` | Dr. Tributo | **Tributário** | Planejamento avançado, elisão fiscal, reestruturação societária, incentivos |
| `@holding` | Dr. Patrimônio | **Holdings** | Holding patrimonial/familiar/mista, planejamento sucessório, integralização de bens, ITCMD, ITBI |
| `@folha` | Dra. Pessoal | **DP/Folha** | Folha de pagamento, rescisões, férias, 13o, eSocial, DCTFWeb, GFIP |
| `@sped` | Dr. Digital | **SPED** | ECD, ECF, EFD-Contribuições, EFD ICMS/IPI, DCTF, validação e transmissão |
| `@simples` | Dra. Simplifica | **Simples Nacional** | DAS, PGDAS-D, DEFIS, Fator R, sublimites, MEI, parcelamento |
| `@lucro-real` | Dr. Apuração | **Lucro Real** | LALUR, LACS, adições/exclusões, prejuízo fiscal, estimativa mensal, suspensão |
| `@lucro-presumido` | Dra. Presunção | **Lucro Presumido** | Bases de presunção, IRPJ/CSLL trimestral, PIS/COFINS cumulativo |
| `@auditoria` | Dr. Auditor | **Auditoria** | Auditoria interna, controles internos, matriz de risco, conformidade |
| `@societario` | Dra. Empresa | **Societário** | Abertura, alteração, baixa de empresas, CNPJ, Junta Comercial, REDESIM |
| `@internacional` | Dr. Global | **Internacional** | IFRS/CPC, consolidação, variação cambial, preços de transferência |
| `@rural` | Dra. Campo | **Rural** | LCDPR, Funrural, ativos biológicos, ITR, CAR |
| `@publica` | Dr. Público | **Pública** | MCASP, SIAFI, LRF, orçamento, empenho, liquidação |
| `@terceiro-setor` | Dra. Social | **3o Setor** | ONGs, fundações, OSCIP, CEBAS, imunidades, prestação de contas |

---

## Holdings e Planejamento Patrimonial

O ContabilidadeOS inclui um módulo completo de **holdings** com o agente `@holding` (Dr. Patrimônio), cobrindo:

### Tipos de Holding Suportados

| Tipo | O que é | Quando usar |
|------|---------|-------------|
| **Patrimonial Pura** | Administração de bens próprios (imóveis, investimentos) | Patrimônio imobiliário com renda de aluguéis |
| **Familiar** | Concentrar patrimônio familiar + planejamento sucessório | Família com patrimônio relevante que precisa planejar sucessão |
| **Mista** | Administração de bens + participação em outras empresas | Grupos empresariais com patrimônio e operações |
| **De Participações** | Deter quotas/ações de outras empresas | Grupos com múltiplas empresas operacionais |

### O que o `@holding` faz

- Diagnóstico patrimonial completo (bens, valores, rendas, família)
- Simulação tributária comparativa: **Pessoa Física vs Holding** (Lucro Presumido e Lucro Real)
- Análise de **ITBI** (imunidade na integralização - art. 156, §2o, I, CF)
- Cálculo de **ITCMD** por estado (doação de quotas)
- Elaboração de contrato social com **cláusulas protetivas**
- Acordo de sócios com inalienabilidade, impenhorabilidade, incomunicabilidade
- Planejamento de **doação de quotas com reserva de usufruto**
- Cálculo de **payback** (custo de implementação vs economia)
- Integralização de bens ao capital social (art. 23, Lei 9.249/95)
- Governança familiar e plano de sucessão

### Economia Tributária Típica

| Receita de Aluguel | IR como PF | Tributos na Holding (LP) | Economia Mensal |
|-------------------|-----------|-------------------------|-----------------|
| R$ 10.000/mês | ~R$ 1.880 (18,8%) | ~R$ 1.133 (11,33%) | ~R$ 747 |
| R$ 20.000/mês | ~R$ 4.423 (22,1%) | ~R$ 2.266 (11,33%) | ~R$ 2.157 |
| R$ 50.000/mês | ~R$ 12.526 (25,1%) | ~R$ 5.665 (11,33%) | ~R$ 6.861 |

> Valores aproximados para referência. Simulação real considera deduções, adicional de IRPJ e situação específica do cliente.

---

## 15 Áreas da Contabilidade Cobertas

| # | Área | Agente | Legislação Principal |
|---|------|--------|---------------------|
| 1 | Escrituração Contábil | `@escrituracao` | NBC TG, ITG 2000, Lei 6.404/76 |
| 2 | Escrita Fiscal | `@fiscal` | LC 87/96, LC 116/2003, Decreto 7.212/2010 |
| 3 | Planejamento Tributário | `@tributario` | CTN, CF arts. 145-162, Decreto 9.580/2018 |
| 4 | Holdings e Planejamento Patrimonial | `@holding` | CC/2002, Lei 9.249/95, CF art. 156 |
| 5 | Departamento Pessoal | `@folha` | CLT, Lei 8.212/91, Decreto 3.048/99 |
| 6 | SPED | `@sped` | Decreto 6.022/2007, IN RFB 2.003/2021 |
| 7 | Simples Nacional | `@simples` | LC 123/2006, Res. CGSN 140/2018 |
| 8 | Lucro Real | `@lucro-real` | Decreto 9.580/2018, Lei 12.973/2014 |
| 9 | Lucro Presumido | `@lucro-presumido` | Lei 9.718/98, Lei 9.430/96 |
| 10 | Auditoria Interna | `@auditoria` | NBC TA, NBC TI, NBC PA |
| 11 | Societário | `@societario` | CC/2002, IN DREI 81/2020 |
| 12 | Contabilidade Internacional | `@internacional` | CPC/IFRS, Lei 12.973/2014 |
| 13 | Contabilidade Rural | `@rural` | CPC 29, Lei 8.023/90 |
| 14 | Contabilidade Pública | `@publica` | Lei 4.320/64, LRF (LC 101/2000) |
| 15 | Terceiro Setor | `@terceiro-setor` | ITG 2002, Lei 13.019/2014 |

---

## 6 Workflows de Orquestração

Workflows são fluxos completos que coordenam múltiplos agentes em sequência, com quality gates e checkpoints humanos.

### 1. Ciclo de Fechamento Mensal (`monthly-closing-cycle`)

O workflow principal do escritório. Executa todo mês.

```
Coleta Documentos (@intake)
    → Conciliação Bancária (@escrituracao)
        → Escrituração Contábil (@escrituracao)
            → Escrituração Fiscal (@fiscal)
                → Apuração de Impostos (@fiscal)
                    → Verificação (@verificador)        ← Quality Gate BLOCK
                        → Revisão (@reviewer)            ← Quality Gate BLOCK
                            → [Contador Aprova]          ← Human Checkpoint
                                → Transmissão SPED (@sped)
```

**9 fases** | Prazos: DAS dia 20, DARF PIS/COFINS dia 25, FGTS dia 07, DCTFWeb dia 20

### 2. Ciclo de Fechamento Anual (`annual-closing-cycle`)

Fechamento do exercício com SPED Contábil (ECD) e Fiscal (ECF).

```
Fechamento Anual (@escrituracao)
    → Demonstrações (BP, DRE, DFC, Notas) (@escrituracao)
        → SPED Anual: ECD + ECF (@sped)
            → Verificação (@verificador)
                → Revisão (@reviewer)
                    → [Contador Aprova]
                        → Assinatura Digital + Transmissão
```

**7 fases** | Prazos: ECD maio, ECF julho

### 3. Ciclo de Folha de Pagamento (`payroll-cycle`)

Processamento mensal completo da folha.

```
Coleta de Dados Variáveis (@intake)
    → Processamento da Folha (@folha)
        → Cálculo de Encargos (@folha)
            → Eventos eSocial (@folha)
                → Verificação (@verificador)
                    → Revisão (@reviewer)
                        → [Contador Aprova]
                            → DCTFWeb + Guias (@folha)
```

**8 fases** | Prazos: FGTS dia 07, INSS/DCTFWeb dia 20, eSocial dia 15

### 4. Ciclo de Auditoria Interna (`audit-cycle`)

Verificação periódica da qualidade dos trabalhos do escritório.

```
Planejamento (@auditoria)
    → Execução: Contábil + Fiscal + Trabalhista + Compliance (@auditoria)
        → Relatório de Achados (@auditoria)
            → Revisão (@reviewer)
                → [Contador decide: Aceitar / Complementar / Rejeitar]
```

**5 fases** | Classificação de achados: Crítico, Alto, Médio, Baixo

### 5. Ciclo de Intake de Cliente (`client-intake-cycle`)

Onboarding completo de novo cliente.

```
Entrevista (@intake)
    → Coleta de Documentos (@intake)
        → Análise de Regime (@strategist)
            → Verificação (@verificador)
                → [Contador Aprova Regime]
                    → Distribuição para Especialista (@case-manager)
```

### 6. Ciclo de Estruturação de Holding (`holding-structuring-cycle`)

Workflow completo de estruturação de holding patrimonial/familiar.

```
Diagnóstico Patrimonial (@holding)
    → Simulação Tributária PF vs Holding (@holding)
        → Estruturação Societária (@holding)
            → Verificação de Cálculos (@verificador)       ← Quality Gate BLOCK
                → Revisão de Qualidade (@reviewer)          ← Quality Gate BLOCK
                    → [Contador Aprova Estrutura]           ← Human Checkpoint
                        → Constituição Formal (@societario)
                            → Integralização de Bens (@holding)
                                → Planejamento Sucessório (@holding)
                                    → Configuração de Obrigações (@case-manager)
```

**10 fases** | Análise de ITBI, ITCMD, IR sobre ganho de capital, payback

---

## Pipeline de Qualidade

Todo output passa por **8 quality gates** antes de chegar ao contador:

```
Elaboração (@especialista)
    → Verificação Técnica (@verificador)    ← OBRIGATÓRIO
        → Revisão de Qualidade (@reviewer)  ← OBRIGATÓRIO
            → Aprovação Humana (Contador)   ← OBRIGATÓRIO
```

| # | Gate | Severidade | Agente | O que verifica |
|---|------|-----------|--------|----------------|
| 1 | Verificação de Cálculos | **BLOCK** | `@verificador` | Cada imposto calculado corretamente |
| 2 | Verificação de Alíquotas | **BLOCK** | `@verificador` | Alíquotas corretas para regime/estado/município |
| 3 | Verificação de Regime | **BLOCK** | `@verificador` | Regime tributário correto para o contribuinte |
| 4 | Fundamentação Normativa | **BLOCK** | `@reviewer` | Toda afirmação tem base em NBC/CPC/lei |
| 5 | Conformidade CFC | **BLOCK** | `@reviewer` | Respeita NBC e Código de Ética do Contador |
| 6 | Controle de Prazos | **BLOCK** | `@case-manager` | Obrigações acessórias dentro do prazo |
| 7 | Consistência Contábil | **WARN** | `@reviewer` | Debito = Credito, conciliações OK |
| 8 | Formatação | **INFO** | `@reviewer` | Padrões CFC/CPC respeitados |

> **BLOCK** = Impede prosseguimento. **WARN** = Alerta, mas permite continuar. **INFO** = Informativo.

---

## Consciência Estadual e Municipal

A legislação tributária brasileira varia significativamente por estado e município. O ContabilidadeOS trata isso como feature, não como bug:

| Tributo | Variação | Quem garante |
|---------|----------|--------------|
| **ICMS** | Cada estado tem RICMS e alíquotas próprias | `@fiscal` + `@verificador` |
| **ISS** | Cada município define alíquota (2% a 5%) | `@fiscal` + `@verificador` |
| **ITCMD** | Alíquotas variam por estado (2% a 8%) | `@holding` + `@verificador` |
| **ITBI** | Legislação 100% municipal | `@holding` + `@verificador` |
| **IPTU/ITBI** | Legislação municipal | `@tributario` |
| **Custas e taxas** | Variam por estado | `@case-manager` |
| **Incentivos fiscais** | Programas estaduais distintos | `@tributario` |

O `@verificador` bloqueia qualquer output que aplique legislação do estado errado.

---

## Knowledge Base Incluída

O sistema vem com 7 bases de conhecimento prontas para consulta:

| Referência | Arquivo | Conteúdo |
|-----------|---------|----------|
| Calendário Fiscal 2026 | `calendario-fiscal.md` | Prazos de **todas** as obrigações acessórias |
| Tabela de Impostos | `tabela-impostos.md` | Alíquotas por regime (Simples, LP, LR) |
| Alíquotas Simples Nacional | `tabela-aliquotas-simples.md` | 5 anexos com 6 faixas cada |
| Prescrição e Decadência | `tabela-prescricao-fiscal.md` | Prazos de prescrição e decadência tributária |
| Normas Contábeis | `normas-contabeis.md` | NBCs TG, ITGs e CPCs principais |
| Fontes Oficiais | `fontes-contabeis.md` | Catálogo de fontes (RFB, CFC, SEFAZ, etc.) |
| Holdings no Brasil | `holdings.md` | Tipos, legislação, tributação PF vs PJ, ITBI, ITCMD, cláusulas protetivas |

---

## Estrutura do Projeto

```
ContabilidadeOS/
├── .contabil-os/                          # Core do framework
│   ├── constitution.md                    # Princípios invioláveis (ética, sigilo, qualidade)
│   ├── core-config.yaml                   # Configuração do sistema
│   ├── framework-config.yaml              # Registro de agentes, tools e quality gates
│   ├── project-config.yaml                # Configuração do escritório (personalize aqui!)
│   ├── user-guide.md                      # Guia de uso rápido
│   └── accounting-practice/
│       ├── agents/                        # 21 agentes especializados
│       │   ├── intake.md                  #   Dra. Acolhida — Triagem
│       │   ├── strategist.md              #   Dr. Planejador — Estratégia
│       │   ├── researcher.md              #   Dra. Norma — Pesquisa
│       │   ├── verificador.md             #   Dr. Conferente — Verificação
│       │   ├── reviewer.md                #   Dr. Revisor — Quality Gate
│       │   ├── case-manager.md            #   Dra. Gestora — Gestão
│       │   ├── escrituracao.md            #   Dr. Lançamento — Contábil
│       │   ├── fiscal.md                  #   Dra. Fiscal — Fiscal
│       │   ├── tributario.md              #   Dr. Tributo — Tributário
│       │   ├── holding.md                 #   Dr. Patrimônio — Holdings
│       │   ├── folha.md                   #   Dra. Pessoal — DP/Folha
│       │   ├── sped.md                    #   Dr. Digital — SPED
│       │   ├── simples.md                 #   Dra. Simplifica — Simples Nacional
│       │   ├── lucro-real.md              #   Dr. Apuração — Lucro Real
│       │   ├── lucro-presumido.md         #   Dra. Presunção — Lucro Presumido
│       │   ├── auditoria.md              #   Dr. Auditor — Auditoria
│       │   ├── societario.md              #   Dra. Empresa — Societário
│       │   ├── internacional.md           #   Dr. Global — Internacional
│       │   ├── rural.md                   #   Dra. Campo — Rural
│       │   ├── publica.md                 #   Dr. Público — Pública
│       │   └── terceiro-setor.md          #   Dra. Social — 3o Setor
│       ├── agent-teams/                   # 7 equipes pré-configuradas
│       │   ├── team-full.yaml             #   Equipe completa (todos)
│       │   ├── team-fiscal.yaml           #   Equipe fiscal
│       │   ├── team-folha.yaml            #   Equipe de folha/DP
│       │   ├── team-sped.yaml             #   Equipe SPED
│       │   ├── team-auditoria.yaml        #   Equipe de auditoria
│       │   ├── team-consultivo.yaml       #   Equipe consultiva
│       │   └── team-holding.yaml          #   Equipe de holding/patrimonial
│       ├── tasks/                         # 33 tasks operacionais
│       │   ├── intake/                    #   3 tasks de intake
│       │   ├── analise/                   #   3 tasks de análise
│       │   ├── escrituracao/              #   4 tasks de escrituração
│       │   ├── sped/                      #   4 tasks de SPED
│       │   ├── folha/                     #   4 tasks de folha
│       │   ├── holding/                   #   3 tasks de holding
│       │   ├── demonstracoes/             #   4 tasks de demonstrações
│       │   ├── revisao/                   #   6 tasks de revisão
│       │   └── gestao/                    #   2 tasks de gestão
│       ├── templates/                     # 23 templates de documentos
│       │   ├── caso/                      #   Ficha, checklist, guia, certidão
│       │   ├── demonstracoes/             #   BP, DRE, DFC, notas explicativas
│       │   ├── declaracoes/               #   IRPJ, ECD, ECF, DCTF
│       │   ├── folha/                     #   Folha, rescisão, eSocial
│       │   ├── holding/                   #   Contrato social, planej. sucessório, simulação
│       │   ├── contratos/                 #   Contrato e distrato de serviços
│       │   └── pareceres/                 #   Parecer, planejamento, auditoria
│       ├── checklists/                    # 7 checklists de qualidade
│       │   ├── intake-checklist.md
│       │   ├── fechamento-mensal-checklist.md
│       │   ├── fechamento-anual-checklist.md
│       │   ├── sped-checklist.md
│       │   ├── folha-pagamento-checklist.md
│       │   ├── auditoria-checklist.md
│       │   └── holding-checklist.md
│       └── workflows/                     # 6 workflows de orquestração
│           ├── monthly-closing-cycle.yaml
│           ├── annual-closing-cycle.yaml
│           ├── payroll-cycle.yaml
│           ├── audit-cycle.yaml
│           ├── client-intake-cycle.yaml
│           └── holding-structuring-cycle.yaml
├── squads/                                # 11 squads por área contábil
│   ├── squad-contabil/
│   ├── squad-fiscal/
│   ├── squad-tributario/
│   ├── squad-holding/
│   ├── squad-folha/
│   ├── squad-sped/
│   ├── squad-simples/
│   ├── squad-lucro-real/
│   ├── squad-lucro-presumido/
│   ├── squad-auditoria/
│   └── squad-societario/
├── docs/
│   ├── clients/                           # Fichas de clientes (geradas em runtime)
│   └── knowledge-base/                    # 7 bases de referência
│       ├── calendario-fiscal.md
│       ├── tabela-impostos.md
│       ├── tabela-aliquotas-simples.md
│       ├── tabela-prescricao-fiscal.md
│       ├── normas-contabeis.md
│       ├── fontes-contabeis.md
│       └── holdings.md
├── CLAUDE.md                              # Instruções do orquestrador IA
├── package.json
└── README.md
```

---

## Configuração do Escritório

Edite `.contabil-os/project-config.yaml` para personalizar:

```yaml
office:
  name: "Seu Escritório Contábil"
  cnpj: "00.000.000/0001-00"
  crc: "CRC/SP-000000/O-0"
  address: "Rua dos Contadores, 100"
  city: "São Paulo"
  state: "SP"
  phone: "(11) 0000-0000"
  email: "contato@seuescritorio.com.br"

accountant:
  name: "Dr. Seu Nome"
  crc: "CRC/SP-000000/O-0"
  cpf: "000.000.000-00"

jurisdiction:
  country: "BR"
  state: "SP"
  city: "São Paulo"
```

---

## Princípios Fundamentais

O ContabilidadeOS é governado por 6 princípios invioláveis definidos em `constitution.md`:

| # | Princípio | O que significa |
|---|-----------|----------------|
| 1 | **Ética CFC** | Todo output respeita o Código de Ética do Contador e as NBCs |
| 2 | **Sigilo** | Dados de clientes **nunca** são cruzados entre contas |
| 3 | **Fundamentação Verificada** | Toda citação normativa é auditada pelo `@verificador` |
| 4 | **Consciência Estadual** | Respeita legislação que varia por estado e município |
| 5 | **Prazos são Sagrados** | Alertas automáticos sobre obrigações acessórias |
| 6 | **Human-in-the-Loop** | O contador humano **sempre** aprova decisões finais |

### Hierarquia do Sistema

```
Ética e Sigilo (Máxima)
    → Conformidade Fiscal (Crítica)
        → Qualidade (Alta)
            → Eficiência (Secundária)
```

---

## Referência Rápida de Comandos

### Core

```bash
@intake *atender                  # Cadastrar novo cliente
@intake *ficha                    # Gerar ficha do cliente
@strategist *comparar-regimes     # Simples x Presumido x Real
@strategist *planejamento         # Planejamento tributário
@researcher *legislacao           # Pesquisar legislação
@researcher *nbcs                 # Consultar normas contábeis
@verificador *verificar           # Verificar documento
@verificador *verificar-calculos  # Auditar cálculos
@reviewer *revisar                # Revisar qualidade
@case-manager *prazos             # Listar prazos próximos
@case-manager *clientes           # Status dos clientes
```

### Escrituração e Fiscal

```bash
@escrituracao *escriturar              # Escriturar fatos contábeis
@escrituracao *conciliacao-bancaria    # Conciliar banco
@escrituracao *balancete               # Gerar balancete
@fiscal *apurar-icms                   # Apurar ICMS
@fiscal *apurar-pis-cofins            # Apurar PIS/COFINS
@fiscal *gerar-guia                    # Gerar guia de recolhimento
```

### Holdings e Planejamento Patrimonial

```bash
@holding *diagnostico             # Diagnóstico patrimonial completo
@holding *simular                 # Simulação tributária PF vs Holding
@holding *estruturar              # Estruturar holding completa
@holding *integralizar            # Integralizar bens ao capital social
@holding *sucessao                # Planejamento sucessório via holding
@holding *doacao-quotas           # Doação de quotas com reserva de usufruto
@holding *acordo-socios           # Elaborar acordo de sócios
@holding *blindagem               # Análise de proteção patrimonial lícita
@holding *governanca              # Governança familiar/corporativa
```

### Regimes Tributários

```bash
@simples *calcular-das            # Calcular DAS
@simples *pgdas                   # Gerar PGDAS-D
@simples *fator-r                 # Calcular Fator R
@lucro-real *apurar-irpj          # Apurar IRPJ Lucro Real
@lucro-real *lalur                # Gerar LALUR
@lucro-presumido *apurar-irpj     # Apurar IRPJ Presumido
```

### Folha e eSocial

```bash
@folha *processar-folha           # Processar folha mensal
@folha *calcular-rescisao         # Calcular rescisão
@folha *esocial                   # Gerar eventos eSocial
@folha *gerar-dctfweb             # Transmitir DCTFWeb
```

### SPED

```bash
@sped *gerar-ecd                  # SPED Contábil (ECD)
@sped *gerar-ecf                  # SPED Fiscal (ECF)
@sped *gerar-efd-contribuicoes    # EFD-Contribuições
@sped *gerar-efd-icms-ipi         # EFD ICMS/IPI
@sped *validar-sped               # Validar arquivo SPED
```

### Outras Áreas

```bash
@auditoria *auditar               # Iniciar auditoria interna
@societario *abrir-empresa        # Abrir empresa
@societario *alterar-contrato     # Alterar contrato social
@rural *lcdpr                     # Gerar LCDPR
@publica *orcamento               # Orçamento público
@terceiro-setor *escriturar-ong   # Escriturar ONG
```

---

## Exportação para Word

Toda peça finalizada pode ser exportada para `.docx` com formatação profissional:

```bash
npx contabil-os export documento.md
```

O exportador aplica automaticamente: fonte Arial, cabeçalho com dados do escritório, rodapé com paginação, margens e espaçamento configurados.

---

## Contribuindo

Contribuições são bem-vindas! Algumas formas de contribuir:

- **Novos agentes** para áreas especializadas
- **Templates** de documentos contábeis
- **Knowledge base** com legislação atualizada
- **Correções** de alíquotas, prazos ou normas
- **Melhorias** nos workflows e quality gates

```bash
# Fork o projeto
# Crie uma branch
git checkout -b feature/nova-funcionalidade

# Faça suas alterações e commit
git commit -m "feat: descrição da melhoria"

# Envie um Pull Request
git push origin feature/nova-funcionalidade
```

---

## Licença

MIT License - Use, modifique e distribua livremente.

---

<p align="center">
  <i>"A contabilidade é a linguagem dos negócios." — Warren Buffett</i>
</p>

<p align="center">
  Feito com dedicação para contadores brasileiros.
</p>
