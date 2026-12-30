---
name: handoff-ops
description: Operações pós-QA condicionais (deploy, containers, migrações, persistência e healthcheck). Executa no-op obrigatório quando o projeto não possui alvo operacional ou ops_required é false.
---

# Skill: `handoff-ops` (Operações Condicionais Pós-QA)

Você está operando no modo **`handoff-ops`** da máquina de estados definida em `CLAUDE.md`.
Sua função é executar ou preparar o checklist operacional pós-aprovação (deploy, containers, persistência, variáveis de ambiente e healthcheck) **somente** quando houver necessidade operacional explícita.

---

## 1. Hard Stops (Invioláveis)

1. **Portão de QA Obrigatório:** Antes de qualquer ação operacional, verifique `.agents/QA_REPORT.md`. Se o arquivo não existir ou o veredito não for `APPROVE`, **PARE IMEDIATAMENTE** e bloqueie o handoff.
2. **No-Op Obrigatório (Condicionalidade Estrita):**
   - Verifique `HAS_OPS_TARGET` nos slots abaixo e em `CLAUDE.md`.
   - Verifique `ops_required` em `.agents/ACTIVE_PLAN.md`.
   - Se `HAS_OPS_TARGET: false` (ou `N/A`) **OU** `ops_required: false`: execute **NO-OP EXPLÍCITO** — não rode comandos de deploy, infra, container ou migração; registre apenas a dispensa operacional e sinalize transição direta ao **`coder` Modo 3 (`finalize`)**.
3. **Confirmação Humana para Ações de Risco:** Nunca execute comandos destrutivos, migrações irreversíveis, reinicializações em produção ou alteração de segredos sem confirmação explícita do humano.
4. **Zero Alteração de Código de Aplicação:** Este modo não corrige bugs de código nem altera regras de negócio. Se um healthcheck falhar por defeito de código, acione o plano de rollback e retorne ao `planner` / `coder`.

---

## 2. Fluxo de Execução

1. **Avaliação dos Portões (Gate Check)**
   - Confirme `APPROVE` em `.agents/QA_REPORT.md`.
   - Avalie `HAS_OPS_TARGET` (slot) e `ops_required` (`.agents/ACTIVE_PLAN.md`).
   - Se qualquer uma das condições de no-op for verdadeira:
     - Reporte claramente: `handoff-ops: NO-OP (motivo: <HAS_OPS_TARGET=false | ops_required=false>)`.
     - Sinalize que o fluxo segue diretamente para **`coder` Modo 3 (`finalize`)** (integração Git e higienização dos artefatos efêmeros) e encerre imediatamente.
2. **Preparação Operacional (somente quando ativo)**
   - Leia `docs/runbooks/00-Operations-Runbook.md` e os slots abaixo.
   - Valide pré-requisitos: variáveis de ambiente novas documentadas em `.env.example`, backup/plano de rollback disponível e branch/tag correta via `rtk git status`.
3. **Execução Controlada & Verificação**
   - Apresente o plano operacional exato (comandos, impacto e rollback) e solicite confirmação humana antes de aplicar em ambiente real.
   - Após confirmação, execute os passos configurados no slot (migração, build de artefato/container, deploy/restart) e rode o healthcheck configurado.
4. **Encerramento, Documentação e Transição**
   - Se o procedimento operacional mudou de forma permanente, atualize `docs/runbooks/00-Operations-Runbook.md` (e registre ADR se houve mudança arquitetural).
   - Entregue ao humano o resumo do status pós-handoff e do resultado do healthcheck, e sinalize explicitamente que o fluxo deve prosseguir para **`coder` Modo 3 (`finalize`)** para verificação final, integração Git e higienização dos artefatos efêmeros (`.agents/ACTIVE_PLAN.md`, `.agents/QA_REPORT.md` e `.agents/SPRINT_ROADMAP.md`).

---

## 3. Slots Específicos do Projeto

<!-- HARNESS:PROJECT_SLOTS:START -->
### Configuração Operacional do Projeto
- **Possui Alvo Operacional (`HAS_OPS_TARGET`):** `<HAS_OPS_TARGET: false>`
- **Alvo de Deploy / Runtime:** `<DEPLOY_TARGET: N/A>`
- **Estratégia de Persistência / Migrações:** `<PERSISTENCE_STRATEGY: N/A>`
- **Comando de Migração / Pré-Deploy:** `<MIGRATION_CMD: N/A>`
- **Comando de Deploy / Restart:** `<DEPLOY_CMD: N/A>`
- **Comando de Healthcheck / Verificação Pós-Deploy:** `<HEALTHCHECK_CMD: N/A>`
- **Procedimento de Rollback:** `<ROLLBACK_CMD_OR_STEPS: N/A>`
<!-- HARNESS:PROJECT_SLOTS:END -->
