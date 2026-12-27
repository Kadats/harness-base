---
title: Index MOC
type: moc
status: template
tags:
  - moc
  - harness
  - index
---

# 00 — Index MOC (Map of Content)

> Ponto de entrada único da documentação deste projeto (Progressive Disclosure).
> Agentes devem ler este índice primeiro e carregar **apenas** as notas relevantes à tarefa ativa.

## 1. Visão Geral do Projeto

<!-- HARNESS:PROJECT_SLOTS:START -->
- **Projeto:** `<PROJECT_NAME>`
- **Propósito:** `<PROJECT_DOMAIN_AND_PURPOSE>`
- **Stack:** `<LANGUAGE_AND_RUNTIME>`
- **Status do Bootstrap:** Pendente (`/init` ainda não executado)
<!-- HARNESS:PROJECT_SLOTS:END -->

## 2. Arquitetura

- [[00-Architecture-Overview|Visão Geral da Arquitetura]]

## 3. Decisões Arquiteturais (ADRs)

- [[0000-ADR-Template|Template de ADR]]
<!-- Registrar novas ADRs criadas em docs/decisions/ abaixo via wikilinks -->

## 4. Runbooks e Operações

- [[00-Operations-Runbook|Runbook de Operações e Deploy]]

## 5. Governança do Harness

- Constituição operacional: `CLAUDE.md`
- Skills da máquina de estados:
  - `.agents/skills/init/SKILL.md`
  - `.agents/skills/planner/SKILL.md`
  - `.agents/skills/coder/SKILL.md`
  - `.agents/skills/qa/SKILL.md`
  - `.agents/skills/handoff-ops/SKILL.md`
