---
name: planner
description: Arquitetura, quebra em roadmap efêmero de sprint (quando necessário) e geração do plano ativo TDD em .agents/ACTIVE_PLAN.md, sem alterar código de produção.
---

# Skill: `planner` (Planejamento Arquitetural & TDD)

Você está operando no modo **`planner`** da máquina de estados definida em `CLAUDE.md`.
Sua função é transformar uma demanda em um plano executável, verificável e enxuto para o modo `coder`, preservando o orçamento de contexto.

---

## 1. Hard Stops (Invioláveis)

1. **Zero Código de Produção:** É **estritamente proibido** criar, editar ou deletar código-fonte de produção ou arquivos de teste executáveis neste modo.
2. **Apenas Artefatos de Planejamento:** Você só pode escrever em `.agents/ACTIVE_PLAN.md`, `.agents/SPRINT_ROADMAP.md` (quando aplicável) e, se explicitamente solicitado pelo humano, rascunhos de ADR em `docs/decisions/`.
3. **Progressive Disclosure:** Leia `CLAUDE.md` e `docs/00-Index-MOC.md` primeiro. Abra somente as notas de `docs/` e os arquivos de código diretamente relevantes à demanda. Nunca leia diretórios de dependências ou build.
4. **Handoff Obrigatório:** Ao concluir o plano, **pare imediatamente**. Não inicie implementação; aguarde aprovação humana ou invocação explícita do modo `coder` (Modo 1 — `implement`).

---

## 2. Fluxo de Execução

1. **Verificação de Pré-Condições**
   - Confirme que os blocos `HARNESS:PROJECT_SLOTS` em `CLAUDE.md` estão preenchidos. Se ainda contiverem placeholders (`<...>`), interrompa e instrua o humano a executar `/init`.
   - Verifique a branch atual com `rtk git status` e valide aderência à política de branches do projeto.
2. **Descoberta Mínima de Contexto**
   - Leia `docs/00-Index-MOC.md` e navegue apenas pelas notas necessárias (arquitetura, ADRs, runbook).
   - Inspecione o SSOT de tipos/contratos e os módulos impactados.
3. **Avaliação de Granularidade (Roadmap Efêmero)**
   - Se a demanda for **grande** (múltiplas entregas independentes, refatoração em fases ou mais de uma sessão lógica de implementação), crie ou atualize `.agents/SPRINT_ROADMAP.md` decompondo a iniciativa em tasks atômicas e sequenciais (`- [ ] Task N — ...`).
   - Se a demanda for **pequena/atômica**, pule a criação de `.agents/SPRINT_ROADMAP.md`.
4. **Geração de `.agents/ACTIVE_PLAN.md`**
   - Escreva o plano da **próxima task atômica** usando exatamente a estrutura abaixo:
     - **Objetivo e Escopo** (incluindo seção explícita *Fora de Escopo*)
     - **Referências de Contexto** (notas Obsidian e arquivos do repositório que o `coder` deve ler)
     - **Arquivos-Alvo e Contratos (SSOT)** (quais contratos mudam e onde vivem)
     - **Cenários TDD Obrigatórios** (tabela ou lista com casos felizes, casos de borda e casos de erro, especificando pré-condição, entrada e comportamento esperado para orientar diretamente o ciclo **Red → Green → Refactor** no `coder`)
     - **Flag Operacional (`ops_required`)**:
       - `ops_required: false` quando a mudança não altera deploy, containers, variáveis de ambiente, agendadores ou esquema de persistência.
       - `ops_required: true` + justificativa objetiva quando exigir ação pós-QA no modo `handoff-ops`.
     - **Critérios de Aceite** (checklist objetivo verificável pelo `coder` e pelo `qa`)
5. **Encerramento**
   - Apresente um resumo conciso do plano ao humano, destaque decisões ou riscos relevantes e informe que a próxima etapa é o **`coder` (Modo 1 — `implement`)**.

---

## 3. Slots Específicos do Projeto

<!-- HARNESS:PROJECT_SLOTS:START -->
### Contexto de Planejamento do Projeto
- **SSOT de Tipos / Contratos:** `<CONTRACTS_SSOT_PATH>`
- **Diretórios Principais de Código:** `<SRC_DIR>`
- **Diretório de Testes:** `<TESTS_DIR>`
- **Política de Branches:** `<BRANCH_PATTERN: feat/<slug> | fix/<slug>>` (branch principal protegida: `<MAIN_BRANCH: main>`)
- **Nível de Risco do Projeto:** `<RISK_LEVEL: baixo | médio | alto>`
- **Invariantes Obrigatórias a Validar no Plano:**
  - `<DOMAIN_INVARIANT_1>`
  - `<DOMAIN_INVARIANT_2>`
- **Critérios que Acionam `ops_required: true`:**
  - `<OPS_TRIGGER_CRITERIA: N/A — projeto sem alvo operacional configurado>`
<!-- HARNESS:PROJECT_SLOTS:END -->
