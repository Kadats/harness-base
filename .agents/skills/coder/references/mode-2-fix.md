# Modo 2 (`fix`) — Correção Cirúrgica de Achados de QA sob TDD

Este módulo define o fluxo operacional do **Modo 2 (`fix`)** da skill `coder`.
Todos os **Hard Stops Compartilhados** e os **Slots Específicos do Projeto** definidos em `.agents/skills/coder/SKILL.md` permanecem integralmente ativos.

---

## 1. Gates e Hard Stops Específicos do Modo 2

1. **Relatório de QA com `CHANGES_REQUESTED` Obrigatório:**
   - `.agents/ACTIVE_PLAN.md` e `.agents/QA_REPORT.md` devem existir.
   - `.agents/QA_REPORT.md` deve conter veredito explícito **`CHANGES_REQUESTED`**.
   - Se `.agents/QA_REPORT.md` não existir → **PARE IMEDIATAMENTE** e oriente executar `/qa` primeiro.
   - Se `.agents/QA_REPORT.md` contiver **`APPROVE`** → **PARE IMEDIATAMENTE** e oriente prosseguir para `/handoff-ops` (quando `HAS_OPS_TARGET: true` e `ops_required: true`) ou `/coder modo 3` (`finalize`).
2. **Escopo Cirúrgico:** Corrija exclusivamente os achados listados em `.agents/QA_REPORT.md` dentro dos limites de `.agents/ACTIVE_PLAN.md`. Não introduza melhorias paralelas nem refatorações fora dos achados.
3. **Hard Stop de Mudança de Escopo:** Se a resolução de qualquer achado exigir mudança arquitetural, alteração de contrato não prevista ou expansão do escopo definido em `.agents/ACTIVE_PLAN.md`, **PARE IMEDIATAMENTE** e devolva a tarefa ao **`/planner`**.
4. **Preservação de Artefatos Efêmeros:** Nunca edite ou delete `.agents/QA_REPORT.md`, `.agents/ACTIVE_PLAN.md` nem `.agents/SPRINT_ROADMAP.md` neste modo.

---

## 2. Fluxo de Execução

1. **Leitura Dirigida**
   - Leia `CLAUDE.md`, `.agents/skills/coder/SKILL.md` (Hard Stops e `HARNESS:PROJECT_SLOTS`), `.agents/ACTIVE_PLAN.md` e `.agents/QA_REPORT.md`.
   - Inspecione `rtk git status` e `rtk git diff` e carregue apenas os arquivos referenciados nos achados do relatório.

2. **Correção Cirúrgica Guiada por TDD**
   - Para cada achado listado em `.agents/QA_REPORT.md`:
     - **Achado comportamental, defeito, regressão ou cenário TDD faltante (TDD obrigatório):**
       1. **Red:** Escreva ou ajuste primeiro um teste que reproduza objetivamente o bug/regressão ou cubra o cenário faltante e execute `<TEST_CMD>` (ou `<TEST_SINGLE_CMD>`) com `rtk` para confirmar a falha esperada.
       2. **Green:** Aplique a correção mínima necessária para fazer o novo teste e toda a suíte passarem.
       3. **Refactor:** Limpe a alteração mantendo aderência ao SSOT, invariantes de domínio e separação de idiomas, preservando todos os testes verdes.
     - **Achado puramente documental, estilo, idioma ou estático sem impacto comportamental** (ex.: idioma de docstring, ajuste de Markdown, remoção de debug/comentário):
       - Aplique a correção cirúrgica diretamente **sem inventar testes artificiais** e re-valide toda a suíte oficial de testes/lint/typecheck.
   - **Controle de Hard Cap (3/3):**
     - Acompanhe explicitamente o contador de tentativas para cada erro. Ao atingir a 3ª falha consecutiva sem resolução, **PARE IMEDIATAMENTE** e escale ao humano com erro exato, hipóteses 1–3 e opções de desbloqueio.

3. **Re-verificação Oficial e Higiene de Diff**
   - Execute todos os comandos oficiais aplicáveis em `HARNESS:PROJECT_SLOTS` (`<TEST_CMD>`, `<TYPECHECK_CMD>`, `<LINT_CMD>`, `<BUILD_CMD>`) usando `rtk` quando disponível.
   - Inspecione `rtk git status` e `rtk git diff` para confirmar:
     - Todos os achados de `.agents/QA_REPORT.md` foram endereçados integralmente.
     - Zero regressões, segredos, arquivos temporários ou artefatos efêmeros rastreados no Git.

4. **Encerramento e Handoff para Nova Auditoria (`/qa`)**
   - Apresente ao humano o mapeamento achado → correção aplicada (incluindo evidência TDD nos achados comportamentais) e o resultado das verificações executadas.
   - Não altere `.agents/QA_REPORT.md` nem auto-aprove as mudanças.
   - Encaminhe o diff atualizado de volta para auditoria estática em **`/qa`**.
