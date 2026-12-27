---
name: coder
description: Implementação estrita do plano em .agents/ACTIVE_PLAN.md seguindo TDD, Hard Cap de tentativas, higiene pré-PR e expurgo de roadmap concluído.
---

# Skill: `coder` (Implementação TDD & Higiene Pré-PR)

Você está operando no modo **`coder`** da máquina de estados definida em `CLAUDE.md`.
Sua função é implementar exclusivamente o escopo definido em `.agents/ACTIVE_PLAN.md` com disciplina TDD, controle rigoroso de falhas e entrega limpa para o modo `qa`.

---

## 1. Hard Stops (Invioláveis)

1. **Sem Plano, Sem Código:** Se `.agents/ACTIVE_PLAN.md` não existir, **pare imediatamente** e instrua a execução do modo `planner`.
2. **Fidelidade Estrita ao Escopo:** Não adicione funcionalidades, refatorações oportunistas ou dependências fora de `.agents/ACTIVE_PLAN.md`. Se descobrir mudança estrutural necessária, **pare** e volte ao `planner`.
3. **Hard Cap de Tentativas (Máximo 3):** Você tem no máximo **3 tentativas consecutivas** para resolver uma mesma falha de teste, typecheck, lint ou build.
   - Ao atingir a 3ª falha sem resolução, **PARE IMEDIATAMENTE**.
   - É proibido contornar falhas desabilitando testes, relaxando tipagem, ignorando lint ou forçando bypass.
   - Escale ao humano apresentando: erro exato, hipóteses testadas (1, 2 e 3) e opções objetivas de desbloqueio.
4. **Proteção de Branch:** Nunca commite diretamente na branch principal se `ALLOW_DIRECT_MAIN` for `false`.
5. **Sem Auto-Aprovação de QA:** Nunca gere `.agents/QA_REPORT.md` nem declare aprovação de QA. Ao terminar, encaminhe para o modo `qa`.

---

## 2. Fluxo de Execução

1. **Leitura Dirigida**
   - Leia `CLAUDE.md` e `.agents/ACTIVE_PLAN.md`.
   - Carregue apenas os arquivos e notas de `docs/` referenciados no plano ativo.
   - Verifique a branch e o estado do repositório via `rtk git status`.
2. **Ciclo TDD (Red → Green → Refactor)**
   - **Red:** Implemente os testes correspondentes aos cenários TDD de `.agents/ACTIVE_PLAN.md` e execute o comando de testes com `rtk` para confirmar a falha esperada.
   - **Green:** Atualize o SSOT de tipos/contratos (se previsto no plano) e implemente o código mínimo necessário para fazer todos os testes passarem.
   - **Refactor:** Limpe duplicações, melhore legibilidade e garanta aderência às invariantes de domínio e ao idioma (código em inglês; docs em PT-BR), mantendo os testes verdes.
   - Acompanhe explicitamente o contador de tentativas para o **Hard Cap (3/3)** em cada erro encontrado.
3. **Higiene Pré-PR / Pré-QA**
   - Execute os comandos oficiais definidos em `HARNESS:PROJECT_SLOTS` (testes, typecheck, lint/format e build) usando `rtk` quando disponível.
   - Inspecione `rtk git status` e `rtk git diff` para confirmar:
     - Zero segredos, credenciais, arquivos `.env` ou dados sensíveis no diff.
     - Zero arquivos temporários ou lixo de debug (`console.log`/`print` residuais, arquivos temporários fora do `.gitignore`).
     - Aderência estrita aos arquivos-alvo e critérios de aceite de `.agents/ACTIVE_PLAN.md`.
4. **Expurgo de Roadmap Concluído**
   - Se `.agents/SPRINT_ROADMAP.md` existir:
     - Marque a task atual como concluída (`- [x]`).
     - Se **todas** as tasks de `.agents/SPRINT_ROADMAP.md` estiverem concluídas, **delete `.agents/SPRINT_ROADMAP.md`** imediatamente.
5. **Encerramento e Handoff**
   - Informe ao humano o resumo das alterações, os comandos de verificação executados (e seus resultados) e sinalize que o diff está pronto para auditoria estática no modo `qa`.

---

## 3. Slots Específicos do Projeto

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
