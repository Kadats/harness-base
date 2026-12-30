# Agent Harness Base (`harness-base`)

Repositório-base agnóstico e clonável de *agent harness* com constituição operacional (`CLAUDE.md`), documentação em *progressive disclosure* compatível com Obsidian (`docs/`) e máquina de estados com slots ancorados (`HARNESS:PROJECT_SLOTS`).

---

## Como Usar Este Template

Siga exatamente esta sequência ao iniciar um novo projeto:

1. **Clonar o template:**
   ```bash
   git clone <URL_DO_HARNESS_BASE> harness-base
   ```
2. **Renomear a pasta para o nome do novo projeto e entrar nela:**
   ```bash
   mv harness-base <meu-projeto>
   cd <meu-projeto>
   ```
3. **Desvincular ou atualizar o remoto `origin` (obrigatório antes do `/init`):**
   ```bash
   # Opção A: desvincular temporariamente (novo repositório ainda não criado)
   git remote remove origin

   # Opção B: apontar diretamente para o novo repositório do projeto
   git remote set-url origin <URL_DO_NOVO_REPOSITORIO>
   ```
   Valide o remoto com `rtk git remote -v` (ou `git remote -v`).
4. **Executar o bootstrap `/init`:**
   - Invoque a skill `.agents/skills/init/SKILL.md` (`/init`) no Antigravity IDE.
   - Responda à entrevista curta de descoberta (domínio, stack, comandos oficiais, SSOT de contratos, política de branches, risco/invariantes e alvo operacional).
   - O agente executará o *self-patch* exclusivamente dentro dos blocos `<!-- HARNESS:PROJECT_SLOTS:START -->` ... `<!-- HARNESS:PROJECT_SLOTS:END -->`, inicializará a base Obsidian em `docs/` e criará `docs/decisions/0001-harness-bootstrap.md`.
5. **Revisar o diff dos blocos `HARNESS:PROJECT_SLOTS`:**
   - Inspecione `rtk git diff` para confirmar que apenas os blocos `HARNESS:PROJECT_SLOTS` (além dos arquivos de documentação/ADR esperados) foram alterados e que o motor e os *Hard Stops* das skills permaneceram intactos.
   - Faça o commit inicial de bootstrap na branch principal do novo projeto.
6. **Iniciar o ciclo de engenharia pelo modo `planner`:**
   - O `/init` encerra com *Hard Stop* antes de qualquer código de produção.
   - A primeira funcionalidade ou configuração de aplicação deve começar obrigatoriamente pelo modo **`planner`** (`.agents/skills/planner/SKILL.md`), seguindo o fluxo completo com disciplina TDD (`Red → Green → Refactor`):
     ```text
     planner -> coder [Modo 1: implement] -> qa
        ^                                     |
        |      +--- CHANGES_REQUESTED --------+
        |      v                              |
        |   coder [Modo 2: fix] ---> qa       |
        +--- (mudança de escopo)              |
                                              v (APPROVE)
                           handoff-ops (se ativo; senão no-op)
                                              |
                                              v
                                  coder [Modo 3: finalize]
     ```

---

## Por que o `/init` Bloqueia Quando `origin` Ainda Aponta para o Repositório-Base?

O modo `init` possui um **Hard Stop inviolável de isolamento de remoto** que interrompe o bootstrap sempre que `origin` ainda aponta para o repositório-base original (`harness-base`).

Essa trava existe para:
- **Proteger o template "virgem":** impede que o *self-patch* de um projeto específico sobrescreva acidentalmente os placeholders genéricos do repositório-base compartilhado.
- **Evitar vazamento de contexto entre projetos:** garante que nomes de domínio, invariantes, comandos e ADRs de um projeto nunca sejam enviados por `git push` acidental ao remoto do template.

Antes de rodar `/init`, sempre remova o remoto original (`git remote remove origin`) ou substitua-o pela URL do novo repositório (`git remote set-url origin <novo-repo>`).

---

## Estrutura do Repositório

- [`CLAUDE.md`](CLAUDE.md) — Constituição do harness, invariantes universais, máquina de estados e bloco `HARNESS:PROJECT_SLOTS`.
- [`.gitignore`](.gitignore) — Proteção de artefatos efêmeros de agente, segredos, caches multi-stack e arquivos voláteis do Obsidian (preservando fixtures `.log` dentro de diretórios de testes).
- [`docs/00-Index-MOC.md`](docs/00-Index-MOC.md) — Índice MOC (ponto de entrada único para *progressive disclosure* no Obsidian).
  - [`docs/architecture/00-Architecture-Overview.md`](docs/architecture/00-Architecture-Overview.md)
  - [`docs/decisions/0000-ADR-Template.md`](docs/decisions/0000-ADR-Template.md)
  - [`docs/runbooks/00-Operations-Runbook.md`](docs/runbooks/00-Operations-Runbook.md)
- `.agents/skills/` — Skills da máquina de estados:
  - [`init/SKILL.md`](.agents/skills/init/SKILL.md) — Bootstrap e *self-patch* controlado.
  - [`planner/SKILL.md`](.agents/skills/planner/SKILL.md) — Planejamento TDD e geração de `.agents/ACTIVE_PLAN.md` (sem código de produção).
  - [`coder/SKILL.md`](.agents/skills/coder/SKILL.md) — Roteador em 3 modos sob disciplina TDD (`Red → Green → Refactor`), Hard Cap de 3 tentativas, integração Git direta e higienização pós-aprovação, com módulos de *progressive disclosure* em `.agents/skills/coder/references/`:
    - [`references/mode-1-implement.md`](.agents/skills/coder/references/mode-1-implement.md) — **Modo 1 (`implement`)**: implementação TDD a partir de `.agents/ACTIVE_PLAN.md` e higiene pré-QA.
    - [`references/mode-2-fix.md`](.agents/skills/coder/references/mode-2-fix.md) — **Modo 2 (`fix`)**: correção cirúrgica sob TDD de achados `CHANGES_REQUESTED` de `.agents/QA_REPORT.md`.
    - [`references/mode-3-finalize.md`](.agents/skills/coder/references/mode-3-finalize.md) — **Modo 3 (`finalize`)**: verificação final, push + PR (ou merge local `--no-ff` sem `origin`) e higienização dos artefatos efêmeros pós-`APPROVE`.
  - [`qa/SKILL.md`](.agents/skills/qa/SKILL.md) — Auditoria 100% estática de `git diff` (incluindo cobertura dos cenários TDD) com veredito `APPROVE` / `CHANGES_REQUESTED` em `.agents/QA_REPORT.md`.
  - [`handoff-ops/SKILL.md`](.agents/skills/handoff-ops/SKILL.md) — Operações pós-QA condicionais executadas antes do `coder` Modo 3 quando ativas (*no-op* automático quando não há alvo operacional).
