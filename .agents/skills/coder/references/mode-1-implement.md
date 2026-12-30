# Modo 1 (`implement`) — Implementação TDD a partir de `.agents/ACTIVE_PLAN.md`

Este módulo define o fluxo operacional do **Modo 1 (`implement`)** da skill `coder`.
Todos os **Hard Stops Compartilhados** e os **Slots Específicos do Projeto** definidos em `.agents/skills/coder/SKILL.md` permanecem integralmente ativos.

---

## 1. Gates e Hard Stops Específicos do Modo 1

1. **Plano Ativo Obrigatório:** `.agents/ACTIVE_PLAN.md` deve existir. Se não existir, **PARE IMEDIATAMENTE** e oriente executar `/planner`.
2. **Sem Relatório de QA Pendente:** Verifique se `.agents/QA_REPORT.md` já existe:
   - Se contiver `CHANGES_REQUESTED` → **PARE IMEDIATAMENTE** e oriente executar `/coder modo 2` (`fix`).
   - Se contiver `APPROVE` → **PARE IMEDIATAMENTE** e oriente avançar para `/handoff-ops` (se `HAS_OPS_TARGET: true` e `ops_required: true`) ou `/coder modo 3` (`finalize`).
3. **Garantia de Branch de Trabalho:** Verifique a branch atual via `rtk git status`. Se estiver na branch principal (`<MAIN_BRANCH>`) e `ALLOW_DIRECT_MAIN` for `false`, crie ou troque para uma branch de trabalho aderente ao `<BRANCH_PATTERN>` **antes** de realizar qualquer edição.
4. **Preservação de Artefatos Efêmeros:** Neste modo é **proibido** deletar `.agents/ACTIVE_PLAN.md` ou editar/deletar `.agents/SPRINT_ROADMAP.md`. A atualização e o expurgo de artefatos efêmeros ocorrem **exclusivamente** no Modo 3 (`finalize`), após aprovação do QA.

---

## 2. Fluxo de Execução

1. **Leitura Dirigida**
   - Leia `CLAUDE.md`, `.agents/skills/coder/SKILL.md` (Hard Stops e `HARNESS:PROJECT_SLOTS`) e `.agents/ACTIVE_PLAN.md`.
   - Carregue **apenas** os arquivos e notas de `docs/` explicitamente referenciados em `.agents/ACTIVE_PLAN.md`.
   - Valide o estado inicial do repositório e a branch de trabalho via `rtk git status`.

2. **Ciclo Estrito TDD (`Red → Green → Refactor`)**
   - **Red (obrigatório antes do código de produção):**
     - Implemente os testes correspondentes a todos os cenários TDD obrigatórios de `.agents/ACTIVE_PLAN.md` (casos felizes, casos de borda e casos de erro).
     - Execute `<TEST_CMD>` (ou `<TEST_SINGLE_CMD>`) com prefixo `rtk` para confirmar a falha esperada antes de implementar a produção.
     - *(Nota: em repositórios puramente documentais sem runtime/test runner configurado, execute as verificações estruturadas de contrato definidas em `.agents/ACTIVE_PLAN.md`.)*
   - **Green (implementação mínima):**
     - Atualize o SSOT de tipos/contratos (`<CONTRACTS_SSOT_PATH>`), se previsto no plano.
     - Implemente o código mínimo necessário para fazer todos os testes passarem, sem adicionar código fora do escopo do plano.
   - **Refactor (limpeza mantendo verde):**
     - Remova duplicações, melhore legibilidade e garanta aderência às invariantes de domínio e separação de idiomas (código/testes em inglês; documentação em PT-BR), mantendo toda a suíte verde.
   - **Controle de Hard Cap (3/3):**
     - Acompanhe explicitamente o contador de tentativas para cada erro de teste, typecheck, lint ou build. Ao atingir a 3ª falha consecutiva sem resolução, **PARE IMEDIATAMENTE** e escale ao humano com erro exato, hipóteses 1–3 e opções de desbloqueio.

3. **Verificações Oficiais e Higiene Pré-QA**
   - Execute todos os comandos oficiais aplicáveis definidos em `HARNESS:PROJECT_SLOTS` de `.agents/skills/coder/SKILL.md` (`<TEST_CMD>`, `<TYPECHECK_CMD>`, `<LINT_CMD>`, `<BUILD_CMD>`) usando `rtk` quando disponível.
   - Inspecione `rtk git status` e `rtk git diff` para confirmar:
     - Zero segredos, credenciais, arquivos `.env` ou dados sensíveis no diff.
     - Zero arquivos temporários ou lixo de debug (`console.log`, `print` residuais, arquivos fora do `.gitignore`).
     - Nenhum artefato efêmero (`.agents/ACTIVE_PLAN.md`, `.agents/QA_REPORT.md`, `.agents/SPRINT_ROADMAP.md`) staged ou rastreado no Git.
     - Aderência estrita aos arquivos-alvo e critérios de aceite de `.agents/ACTIVE_PLAN.md`.

4. **Encerramento e Handoff para `/qa`**
   - Apresente ao humano o resumo objetivo das alterações, a evidência do ciclo TDD (`Red → Green → Refactor`) e os resultados dos comandos de verificação executados.
   - Confirme que `.agents/ACTIVE_PLAN.md` e `.agents/SPRINT_ROADMAP.md` (se existir) foram mantidos intactos e que `.agents/QA_REPORT.md` não foi criado.
   - Sinalize que o diff está pronto para auditoria estática independente no modo **`/qa`**.
