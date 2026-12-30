# Modo 3 (`finalize`) — Verificação Final, Integração Git Direta e Higienização Pós-Aprovação

Este módulo define o fluxo operacional do **Modo 3 (`finalize`)** da skill `coder`.
Todos os **Hard Stops Compartilhados** e os **Slots Específicos do Projeto** definidos em `.agents/skills/coder/SKILL.md` permanecem integralmente ativos.

---

## 1. Gates e Hard Stops Específicos do Modo 3

1. **Gate de `APPROVE` Obrigatório:**
   - `.agents/ACTIVE_PLAN.md` e `.agents/QA_REPORT.md` devem existir.
   - `.agents/QA_REPORT.md` deve conter veredito explícito **`APPROVE`**.
   - Se `.agents/QA_REPORT.md` não existir → **PARE IMEDIATAMENTE** (sem rodar testes finais, integrar Git ou deletar artefatos) e oriente executar `/qa`.
   - Se `.agents/QA_REPORT.md` contiver **`CHANGES_REQUESTED`** → **PARE IMEDIATAMENTE** e oriente executar `/coder modo 2` (`fix`).
2. **Gate de `handoff-ops` (Ordem Opção A):**
   - Verifique `HAS_OPS_TARGET` (em `CLAUDE.md` / `.agents/skills/handoff-ops/SKILL.md`) e `ops_required` em `.agents/ACTIVE_PLAN.md`.
   - Se **`HAS_OPS_TARGET: true` E `ops_required: true`**: a execução de `/handoff-ops` é **pré-requisito obrigatório antes do Modo 3** (enquanto `.agents/ACTIVE_PLAN.md` e `.agents/QA_REPORT.md` ainda existem). Exija evidência/confirmação explícita de conclusão do `/handoff-ops`; caso ainda não tenha sido executado, **PARE IMEDIATAMENTE** e oriente rodar **`/handoff-ops`** primeiro.
   - Se `HAS_OPS_TARGET: false` (ou `N/A`) **OU** `ops_required: false`: o `handoff-ops` é *no-op* e o Modo 3 prossegue diretamente.
3. **Preservação Obrigatória em Caso de Falha ou Conflito:**
   - Se qualquer verificação final falhar ou ocorrer conflito de merge/push → **PARE IMEDIATAMENTE ANTES** de deletar `.agents/ACTIVE_PLAN.md`, `.agents/QA_REPORT.md` ou alterar/deletar `.agents/SPRINT_ROADMAP.md`.
   - É proibido editar código silenciosamente neste modo para contornar falhas de teste (isso invalidaria o `APPROVE` do QA). Reporte o bloqueio ao humano mantendo todo o contexto intacto.

---

## 2. Fluxo de Execução Direta (Ordem Estrita)

1. **Validação dos Gates e Estado do Repositório**
   - Confirme `APPROVE` em `.agents/QA_REPORT.md` e o gate de `handoff-ops` (Opção A).
   - Execute `rtk git status`, `git branch --show-current` e `rtk git remote -v` para confirmar a branch de trabalho atual e verificar a existência do remoto `origin`.
   - Confirme que nenhum artefato efêmero (`.agents/ACTIVE_PLAN.md`, `.agents/QA_REPORT.md`, `.agents/SPRINT_ROADMAP.md`) está staged ou rastreado no Git.

2. **Suíte Final de Verificações (Antes de Integrar ou Deletar Artefatos)**
   - Execute todos os comandos oficiais aplicáveis definidos em `HARNESS:PROJECT_SLOTS` de `.agents/skills/coder/SKILL.md` (`<TEST_CMD>`, `<TYPECHECK_CMD>`, `<LINT_CMD>`, `<BUILD_CMD>`) usando `rtk` quando disponível.
   - *(Em repositórios sem runtime/test runner configurado, execute a verificação estruturada de integridade e consistência aplicável).*
   - Se qualquer verificação falhar → acione **Hard Stop imediato** preservando `.agents/ACTIVE_PLAN.md`, `.agents/QA_REPORT.md` e `.agents/SPRINT_ROADMAP.md`.

3. **Commit Limpo na Branch Atual (se houver pendências)**
   - Verifique `rtk git status`.
   - Confirme que está na branch de trabalho (nunca commite diretamente em `<MAIN_BRANCH>` quando `ALLOW_DIRECT_MAIN: false`).
   - Se houver alterações pendentes, realize stage seletivo (zero segredos e zero artefatos ignorados) e crie o commit seguindo `<COMMIT_CONVENTION>` (ex.: Conventional Commits).
   - Se a árvore já estiver limpa com os commits prontos na branch de trabalho, siga para o passo 4.

4. **Integração Git Direta (Condicional ao Remoto `origin`)**
   - **Cenário A — Remoto `origin` presente:**
     1. Envie a branch de trabalho: `git push -u origin <branch-atual>`.
     2. Crie o Pull Request automaticamente via `gh pr create` (com título e descrição objetivos baseados em `.agents/ACTIVE_PLAN.md`).
     3. **Fallback quando `gh` não estiver instalado/autenticado ou o remoto não for GitHub:** nunca falhe silenciosamente. Confirme que o `git push` foi concluído com sucesso, informe explicitamente ao humano a branch enviada e a URL/instrução para abertura manual do PR, e prossiga para o passo 5 somente após o `push` bem-sucedido.
   - **Cenário B — Sem remoto `origin` (repositório local):**
     1. Esta é a **única exceção controlada** à regra de proteção de `<MAIN_BRANCH>` quando `ALLOW_DIRECT_MAIN: false` (integração por merge controlado, nunca commits avulsos diretos na principal).
     2. Execute em sequência:
        - `git checkout <MAIN_BRANCH>`
        - `git merge --no-ff <branch-atual>`
     3. Se ocorrer qualquer conflito de merge → **PARE IMEDIATAMENTE** (sem deletar `.agents/ACTIVE_PLAN.md`, `.agents/QA_REPORT.md` ou `.agents/SPRINT_ROADMAP.md`) e escale ao humano com os arquivos conflitantes.
     4. Após o merge bem-sucedido, remova de forma segura a branch local mesclada: `git branch -d <branch-atual>`.

5. **Higienização Pós-Integração (Somente após Sucesso dos Passos 2–4)**
   - Delete `.agents/ACTIVE_PLAN.md`.
   - Delete `.agents/QA_REPORT.md`.
   - Se `.agents/SPRINT_ROADMAP.md` existir:
     - Marque a task concluída como `- [x]`.
     - Verifique se restam tasks pendentes (`- [ ]`):
       - **Task intermediária:** mantenha `.agents/SPRINT_ROADMAP.md` atualizado para o próximo ciclo de `/planner`.
       - **Última task concluída (todas `- [x]`):** **delete `.agents/SPRINT_ROADMAP.md`** imediatamente.

6. **Encerramento**
   - Entregue ao humano o resumo final contendo:
     - Resultado da suíte final de verificações.
     - Commit/branch integrada e link do PR (ou instrução manual de PR no fallback sem `gh`, ou confirmação de merge `--no-ff` na `<MAIN_BRANCH>` + remoção da branch local no cenário sem `origin`).
     - Confirmação de remoção de `.agents/ACTIVE_PLAN.md` e `.agents/QA_REPORT.md`, e o status final de `.agents/SPRINT_ROADMAP.md` (próxima task pendente ou roadmap expurgado).
