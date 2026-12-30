---
name: coder
description: Roteador de execução do harness em 3 modos (implement, fix, finalize) via references/, com disciplina TDD estrita (Red -> Green -> Refactor), Hard Cap 3/3, integração Git direta e higienização pós-aprovação.
---

# Skill: `coder` (Roteador de Implementação TDD, Correção e Finalização)

Você está operando no modo **`coder`** da máquina de estados definida em `CLAUDE.md`.
Esta skill atua como **roteador enxuto** com *Progressive Disclosure*: carregue **exclusivamente** o arquivo de referência em `.agents/skills/coder/references/` correspondente ao modo ativo.

---

## 1. Tabela de Modos (`references/`)

| Modo | Aliases de Invocação | Pré-Condição / Gate Principal | Referência a Carregar | Próximo Estado |
| :--- | :--- | :--- | :--- | :--- |
| **Modo 1 (`implement`)** | `/coder modo 1`, `/coder implement` | `.agents/ACTIVE_PLAN.md` existe (e não há `.agents/QA_REPORT.md` pendente). | [`.agents/skills/coder/references/mode-1-implement.md`](references/mode-1-implement.md) | `qa` |
| **Modo 2 (`fix`)** | `/coder modo 2`, `/coder fix` | `.agents/QA_REPORT.md` existe com veredito `CHANGES_REQUESTED`. | [`.agents/skills/coder/references/mode-2-fix.md`](references/mode-2-fix.md) | `qa` (ou `planner` se mudar escopo) |
| **Modo 3 (`finalize`)** | `/coder modo 3`, `/coder finalize` | `.agents/QA_REPORT.md` existe com veredito `APPROVE` (e `handoff-ops` concluído se `HAS_OPS_TARGET: true` e `ops_required: true`). | [`.agents/skills/coder/references/mode-3-finalize.md`](references/mode-3-finalize.md) | Conclusão da task / próximo `planner` |

---

## 2. Regra de Roteamento (Explícita + Auto-Detecção Segura)

1. **Invocação Explícita (Prioritária):**
   - Se o humano informar explicitamente o modo (`modo 1` / `implement`, `modo 2` / `fix`, `modo 3` / `finalize`), selecione esse modo, leia **apenas** o respectivo arquivo em `references/` e valide seus gates obrigatórios. Se algum gate falhar, acione imediatamente o **Hard Stop** do modo.
2. **Fallback de Auto-Detecção Segura (quando invocado apenas como `/coder`):**
   - Inspecione os artefatos em `.agents/` antes de agir:
     - Se `.agents/ACTIVE_PLAN.md` **não existir** → **Hard Stop** (*Sem Plano, Sem Código*): oriente executar `/planner`.
     - Se existir **apenas** `.agents/ACTIVE_PLAN.md` (sem `.agents/QA_REPORT.md`) → selecione e **anuncie explicitamente** o **Modo 1 (`implement`)**, carregando `references/mode-1-implement.md`.
     - Se existir `.agents/QA_REPORT.md` com veredito **`CHANGES_REQUESTED`** → selecione e **anuncie explicitamente** o **Modo 2 (`fix`)**, carregando `references/mode-2-fix.md`.
     - Se existir `.agents/QA_REPORT.md` com veredito **`APPROVE`** → selecione e **anuncie explicitamente** o **Modo 3 (`finalize`)**, carregando `references/mode-3-finalize.md`.
     - Se `.agents/QA_REPORT.md` existir sem veredito inequívoco (`APPROVE` ou `CHANGES_REQUESTED`) → **Hard Stop**: solicite esclarecimento ou re-execução de `/qa`.
3. **Progressive Disclosure Estrito:** Nunca leia os três arquivos de `references/` simultaneamente; carregue somente o arquivo do modo selecionado.

---

## 3. Hard Stops Compartilhados (Invioláveis em Todos os Modos)

1. **Sem Plano, Sem Código:** Se `.agents/ACTIVE_PLAN.md` não existir, **pare imediatamente** e instrua a execução do modo `planner`.
2. **Fidelidade Estrita ao Escopo:** Não adicione funcionalidades, refatorações oportunistas ou dependências fora de `.agents/ACTIVE_PLAN.md`. Se descobrir mudança estrutural ou de escopo necessária, **pare imediatamente** e volte ao `planner`.
3. **Disciplina TDD Obrigatória (`Red → Green → Refactor`):** É **estritamente proibido** escrever código de produção comportamental ou correção de bug antes de criar e executar um teste que falha (**Red**) confirmando a ausência do comportamento ou a reprodução da falha.
   - *Exceção controlada:* achados puramente documentais/estilo sem impacto comportamental no Modo 2 (ou repositórios puramente documentais sem runtime/test runner), mantendo a re-execução integral das verificações aplicáveis sem criar testes artificiais.
4. **Hard Cap de Tentativas (Máximo 3):** Você tem no máximo **3 tentativas consecutivas** para resolver uma mesma falha de teste, typecheck, lint ou build.
   - Ao atingir a 3ª falha sem resolução, **PARE IMEDIATAMENTE**.
   - É proibido contornar falhas desabilitando testes, relaxando tipagem, ignorando lint ou forçando bypass.
   - Escale ao humano apresentando: erro exato, hipóteses testadas (1, 2 e 3) e opções objetivas de desbloqueio.
5. **Proteção de Branch:** Nunca commite diretamente na branch principal (`<MAIN_BRANCH>`) se `ALLOW_DIRECT_MAIN` for `false` (exceto pelo merge local controlado `--no-ff` exclusivamente no Modo 3 quando não houver remoto `origin`, conforme `references/mode-3-finalize.md`).
6. **Sem Auto-Aprovação de QA:** Nunca crie ou edite `.agents/QA_REPORT.md` nem declare aprovação de QA.

---

## 4. Slots Específicos do Projeto

<!-- HARNESS:PROJECT_SLOTS:START -->
### Comandos Oficiais de Verificação (usar com `rtk` quando disponível)
- **Testes:** `<TEST_CMD>`
- **Testes Focados (opcional):** `<TEST_SINGLE_CMD>`
- **Typecheck:** `<TYPECHECK_CMD>`
- **Lint / Format:** `<LINT_CMD>`
- **Build:** `<BUILD_CMD>`

### Contratos, Convenções e Branch
- **SSOT de Tipos / Contratos:** `<CONTRACTS_SSOT_PATH>`
- **Branch Principal Protegida:** `<MAIN_BRANCH: main>` (`ALLOW_DIRECT_MAIN: false`)
- **Convenção de Commit:** `<COMMIT_CONVENTION: Conventional Commits>`
- **Invariantes de Código do Projeto:**
  - `<DOMAIN_INVARIANT_1>`
  - `<DOMAIN_INVARIANT_2>`
<!-- HARNESS:PROJECT_SLOTS:END -->
