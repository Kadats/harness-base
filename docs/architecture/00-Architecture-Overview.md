---
title: Architecture Overview
type: architecture
status: template
tags:
  - architecture
  - overview
---

# Visão Geral da Arquitetura

> Retornar ao índice: [[00-Index-MOC]]

## 1. Contexto e Limites do Sistema

<!-- HARNESS:PROJECT_SLOTS:START -->
- **Objetivo do Sistema:** `<PROJECT_DOMAIN_AND_PURPOSE>`
- **Tipo de Aplicativo:** `<APP_TYPE>`
- **Stack e Runtime:** `<LANGUAGE_AND_RUNTIME>` / `<FRAMEWORK_OR_LIBS>`
- **SSOT de Tipos e Contratos:** `<CONTRACTS_SSOT_PATH>`
<!-- HARNESS:PROJECT_SLOTS:END -->

## 2. Módulos Principais e Fronteiras

<!-- Preencher após /init e manter sincronizado a cada mudança estrutural -->

| Módulo / Diretório | Responsabilidade | Dependências Permitidas |
| :--- | :--- | :--- |
| `<SRC_DIR>` | `<RESPONSIBILITY>` | `<ALLOWED_DEPS>` |

## 3. Fluxo de Dados e Contratos

- Descrever entradas, transformações, validações e saídas principais.
- Todo contrato compartilhado deve apontar para o SSOT configurado em `CLAUDE.md`.

## 4. Decisões Relacionadas

- [[0000-ADR-Template|Template de ADR]]
- [[00-Operations-Runbook|Runbook de Operações]]
