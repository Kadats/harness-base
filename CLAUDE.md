# CLAUDE.md — Constituição do Agent Harness

Este arquivo é a constituição operacional deste repositório. Todo agente deve respeitar estas invariantes antes de planejar, codar, auditar ou operar qualquer mudança.

> **Bootstrap inicial:** Se os blocos `HARNESS:PROJECT_SLOTS` abaixo ainda contiverem placeholders (`<...>`), execute primeiro a skill `/init` (`.agents/skills/init/SKILL.md`) antes de qualquer alteração de código de produção.

---

## 1. Invariantes Universais

1. **Separação de Idiomas**
   - **Código e artefatos técnicos** (identificadores, tipos, assinaturas, testes, logs estruturados, nomes de branches e chaves YAML): **Inglês**.
   - **Documentação e comunicação** (`docs/`, ADRs, planos, relatórios de QA e respostas ao humano): **Português do Brasil (PT-BR)**.
2. **Single Source of Truth (SSOT) de Tipos e Contratos**
   - Todo contrato, schema ou tipo compartilhado entre módulos deve viver no SSOT definido em `HARNESS:PROJECT_SLOTS`.
   - É proibido duplicar definições de contratos ou criar tipos paralelos divergentes entre camadas.
3. **Zero Vazamento de Segredos**
   - Nunca escrever, commitar ou registrar em log chaves privadas, senhas, credenciais, cookies de sessão ou arquivos `.env`.
   - Utilizar exclusivamente variáveis de ambiente documentadas em `.env.example` (sem valores reais).
   - Sempre revisar `rtk git diff` antes de finalizar qualquer tarefa para garantir ausência de dados sensíveis.
4. **Economia de Contexto e Uso de `rtk`**
   - Usar o prefixo `rtk` em comandos de terminal (`rtk git ...`, runners de teste, linters, typecheckers e builds) sempre que `rtk` estiver disponível no ambiente.
   - Nunca ler, listar recursivamente ou indexar pastas de dependências, caches ou artefatos de build (`node_modules/`, `.venv/`, `dist/`, `build/`, `target/`, `coverage/`, etc.).
5. **Progressive Disclosure via Obsidian**
   - O ponto de entrada único da documentação é [`docs/00-Index-MOC.md`](docs/00-Index-MOC.md).
   - Nunca carregar toda a pasta `docs/` preventivamente. Leia primeiro o índice MOC e abra **apenas** as notas diretamente vinculadas à tarefa atual.
6. **Higiene de Artefatos Temporários**
   - Artefatos efêmeros de execução (`.agents/ACTIVE_PLAN.md`, `.agents/QA_REPORT.md`, `.agents/SPRINT_ROADMAP.md`) são ignorados pelo Git e nunca devem ser versionados.
   - Quando um roadmap efêmero de sprint (`.agents/SPRINT_ROADMAP.md`) tiver todas as suas tasks concluídas, ele deve ser deletado pelo `coder` no fechamento da última task.

---

## 2. Máquina de Estados do Harness

Toda mudança neste repositório segue uma máquina de estados estrita. Cada modo possui escopo exclusivo e **Hard Stops** invioláveis:

```text
[Novo Projeto] -> init (bootstrap & self-patch de slots)
                     |
                     v
[Nova Demanda] -> planner -> coder -> qa -> handoff-ops (condicional)
                     ^        ^        |
                     |        +-- CHANGES_REQUESTED --+
                     +-------- (escopo alterado) -----+
```

| Modo | Skill | Responsabilidade Principal | Restrição Inviolável (Hard Stop) |
| :--- | :--- | :--- | :--- |
| **`init`** | `.agents/skills/init/SKILL.md` | Entrevista de descoberta, *self-patch* restrito a `HARNESS:PROJECT_SLOTS`, inicialização do vault Obsidian e registro em `docs/decisions/`. | **Proibido** escrever código de produção ou alterar regras fora de `HARNESS:PROJECT_SLOTS`. |
| **`planner`** | `.agents/skills/planner/SKILL.md` | Análise arquitetural, criação de `.agents/SPRINT_ROADMAP.md` (se demanda grande) e geração de `.agents/ACTIVE_PLAN.md` com cenários TDD e flag `ops_required`. | **Proibido** criar ou editar código de produção ou testes executáveis. |
| **`coder`** | `.agents/skills/coder/SKILL.md` | Execução estrita de `.agents/ACTIVE_PLAN.md` em ciclo TDD, respeito ao Hard Cap de tentativas, higiene pré-PR e expurgo de `.agents/SPRINT_ROADMAP.md` ao final. | **Proibido** fugir do plano ativo ou insistir após o Hard Cap sem escalar ao humano. |
| **`qa`** | `.agents/skills/qa/SKILL.md` | Auditoria estática de `git diff` contra `.agents/ACTIVE_PLAN.md` e invariantes, gerando `.agents/QA_REPORT.md`. | **Proibido** executar testes, linters, typecheck ou builds (100% auditoria estática). |
| **`handoff-ops`** | `.agents/skills/handoff-ops/SKILL.md` | Checklist e execução de passos operacionais pós-aprovação (deploy, containers, migrações, persistência). | **No-op obrigatório** quando `ops_required: false` ou quando o projeto não possui runtime/deploy configurado. |

---

## 3. Regra de Auto-Atualização Controlada (`HARNESS:PROJECT_SLOTS`)

- Somente o bloco delimitado pelos marcadores `<!-- HARNESS:PROJECT_SLOTS:START -->` e `<!-- HARNESS:PROJECT_SLOTS:END -->` pode ser adaptado para o projeto concreto.
- O motor do harness (seções fora dos marcadores neste arquivo e nas skills em `.agents/skills/`) é imutável durante o `/init`.
- Toda atualização de slots deve passar por revisão de `git diff` e ser documentada em uma ADR em `docs/decisions/`.

---

## 4. Contexto e Configuração do Projeto

<!-- HARNESS:PROJECT_SLOTS:START -->
### Identidade do Projeto
- **Nome:** `<PROJECT_NAME>`
- **Domínio / Propósito:** `<PROJECT_DOMAIN_AND_PURPOSE>`
- **Tipo de Aplicativo:** `<APP_TYPE: CLI | API | Worker | Automação | Biblioteca | Web App>`
- **Stack Principal:** `<LANGUAGE_AND_RUNTIME>` / `<FRAMEWORK_OR_LIBS>`

### Single Source of Truth (SSOT) & Estrutura
- **SSOT de Tipos / Contratos:** `<CONTRACTS_SSOT_PATH>`
- **Diretório de Código-Fonte:** `<SRC_DIR>`
- **Diretório de Testes:** `<TESTS_DIR>`

### Comandos Oficiais (executar com prefixo `rtk` quando disponível)
- **Testes:** `<TEST_CMD>`
- **Typecheck:** `<TYPECHECK_CMD>`
- **Lint / Format:** `<LINT_CMD>`
- **Build:** `<BUILD_CMD>`

### Política de Git & Branches
- **Branch Principal Protegida:** `<MAIN_BRANCH: main>`
- **Padrão de Branch de Trabalho:** `<BRANCH_PATTERN: feat/<slug> | fix/<slug> | chore/<slug>>`
- **Convenção de Commit:** `<COMMIT_CONVENTION: Conventional Commits>`
- **Commit direto na branch principal:** `<ALLOW_DIRECT_MAIN: false>`

### Nível de Risco & Invariantes Específicas do Domínio
- **Nível de Risco:** `<RISK_LEVEL: baixo | médio | alto>`
- **Invariantes Críticas do Domínio:**
  - `<DOMAIN_INVARIANT_1>`
  - `<DOMAIN_INVARIANT_2>`

### Operações, Persistência e Deploy
- **Possui Deploy / Containers / Persistência?** `<HAS_OPS_TARGET: false>`
- **Alvo de Deploy / Runtime:** `<DEPLOY_TARGET: N/A>`
- **Persistência / Estado / Migrações:** `<PERSISTENCE_STRATEGY: N/A>`
<!-- HARNESS:PROJECT_SLOTS:END -->
