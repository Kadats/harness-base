---
title: Operations Runbook
type: runbook
status: template
tags:
  - runbook
  - operations
---

# Runbook de Operações e Deploy

> Retornar ao índice: [[00-Index-MOC]] | Arquitetura: [[00-Architecture-Overview]]

> **Nota:** Se o projeto não possuir deploy, containers, agendadores ou persistência externa (`HAS_OPS_TARGET: false` em `CLAUDE.md`), este documento permanece como `N/A` e a skill `handoff-ops` executa em modo *no-op*.

## 1. Topologia e Alvo Operacional

<!-- HARNESS:PROJECT_SLOTS:START -->
- **Possui Alvo Operacional?** `<HAS_OPS_TARGET: false>`
- **Alvo de Deploy / Runtime:** `<DEPLOY_TARGET: N/A>`
- **Estratégia de Persistência / Migrações:** `<PERSISTENCE_STRATEGY: N/A>`
- **Comando de Healthcheck / Verificação:** `<HEALTHCHECK_CMD: N/A>`
<!-- HARNESS:PROJECT_SLOTS:END -->

## 2. Procedimento de Release / Deploy

1. Confirmar aprovação estática em `.agents/QA_REPORT.md` (`APPROVE`).
2. Executar o checklist operacional configurado em `.agents/skills/handoff-ops/SKILL.md`.
3. Validar healthcheck / observabilidade pós-mudança.

## 3. Rollback e Recuperação

- Documentar passos reversíveis de rollback, backup de estado e mitigação de incidentes após o `/init`.
