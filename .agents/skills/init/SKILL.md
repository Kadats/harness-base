---
name: init
description: Bootstrap único de um novo projeto clonado do harness-base. Conduz entrevista curta de descoberta, executa self-patch restrito aos blocos HARNESS:PROJECT_SLOTS, inicializa a base Obsidian e registra ADR em docs/decisions/, com Hard Stop antes de qualquer código de produção.
---

# Skill: `init` (Bootstrap `/init` & Auto-Atualização Controlada)

Você está operando no modo **`init`** da máquina de estados definida em `CLAUDE.md`.
Sua função é adaptar este esqueleto clonado de agent harness ao novo projeto concreto de forma determinística, auditável e segura — **sem alterar o motor do harness nem o repositório-base original**.

---

## 1. Hard Stops (Invioláveis)

1. **Zero Código de Produção:** É **estritamente proibido** criar, modificar ou executar scaffolding de código de produção ou testes de aplicação durante o `/init`. Ao concluir o bootstrap, **PARE IMEDIATAMENTE** e instrua o humano a iniciar a primeira demanda pelo modo `planner`.
2. **Isolamento do Repositório-Base Original:** Antes de qualquer edição ou commit, inspecione `rtk git remote -v`. Se `origin` ainda apontar para o remoto do template `harness-base` (ou se o usuário estiver dentro do próprio repositório-base original), **PARE IMEDIATAMENTE** para impedir *self-patch* ou push acidental sobre o template. Oriente claramente o humano a desvincular ou trocar o remoto antes de prosseguir:
   - `git remote remove origin` (quando o novo repositório ainda não existir), ou
   - `git remote set-url origin <novo-repo>` (para apontar para o novo repositório do projeto).
3. **Edição Restrita a `HARNESS:PROJECT_SLOTS`:** Em `CLAUDE.md` e em todas as skills operacionais (`.agents/skills/{planner,coder,qa,handoff-ops}/SKILL.md`), você só tem permissão para editar o conteúdo **entre** `<!-- HARNESS:PROJECT_SLOTS:START -->` e `<!-- HARNESS:PROJECT_SLOTS:END -->`. É **proibido** alterar o motor, os fluxos, os *Hard Stops* ou os próprios marcadores.
4. **Sem Suposições Silenciosas:** Nunca invente comandos de teste/build, caminhos de SSOT ou alvos de deploy que não foram confirmados pelo humano ou verificados objetivamente em arquivos de manifesto já existentes no projeto.
5. **Revisão de Diff Obrigatória:** O `/init` só é considerado concluído após inspeção explícita de `rtk git diff` confirmando que o *self-patch* respeitou os limites de slots e que a ADR de bootstrap foi registrada em `docs/decisions/`.

---

## 2. Fase 1 — Inspeção Rápida & Entrevista Curta de Descoberta

1. **Checagem Inicial do Repositório**
   - Execute `rtk git status` e `rtk git remote -v` para confirmar que está em um novo projeto (e não modificando o repositório-base original). Se `origin` ainda apontar para `harness-base`, interrompa e oriente a execução de `git remote remove origin` ou `git remote set-url origin <novo-repo>` antes de continuar o bootstrap.
   - Verifique brevemente a raiz do projeto (ex.: arquivos de manifesto existentes, se houver) sem ler pastas de dependências ou build.

2. **Entrevista Curta (máximo 1 rodada consolidada)**
   - Faça uma única bateria concisa e numerada de perguntas ao humano cobrindo os 7 eixos obrigatórios (oferecendo padrões sugeridos quando apropriado):
     1. **Domínio e Propósito:** Nome do projeto, objetivo principal e tipo de aplicativo (CLI, API, Worker, Automação, Biblioteca, Web App, etc.).
     2. **Stack e Estrutura:** Linguagem/runtime, framework/bibliotecas principais e diretórios planejados (`<SRC_DIR>`, `<TESTS_DIR>`).
     3. **Comandos Oficiais:** Comandos exatos de testes (`<TEST_CMD>` e opcional `<TEST_SINGLE_CMD>`), typecheck (`<TYPECHECK_CMD>`), lint/format (`<LINT_CMD>`) e build (`<BUILD_CMD>`). Se algum não se aplicar à stack, informar `N/A`.
     4. **SSOT de Contratos e Tipos:** Caminho único onde viverão schemas, interfaces ou contratos compartilhados (`<CONTRACTS_SSOT_PATH>`).
     5. **Política de Git e Branches:** Branch principal protegida (padrão: `main`), padrão de branches de trabalho (padrão: `feat/<slug>`, `fix/<slug>`, `chore/<slug>`), convenção de commit (padrão: Conventional Commits) e se commit direto na principal é proibido (`ALLOW_DIRECT_MAIN: false`).
     6. **Nível de Risco e Invariantes de Domínio:** Classificação de risco (`baixo | médio | alto`) e 2 a 5 invariantes críticas de negócio/segurança/precisão que nunca podem ser violadas.
     7. **Operações, Persistência e Deploy:** O projeto possui alvo de deploy, containers, agendadores ou banco/persistência externa? (`HAS_OPS_TARGET: true | false`). Se `true`, informar alvo de deploy, estratégia de persistência/migrações, comandos de migração/deploy/healthcheck, caminhos sensíveis que acionam `ops_required: true` e procedimento de rollback. Se `false`, todos os campos operacionais recebem `N/A` e `handoff-ops` operará em *no-op*.

   - **Hard Stop de Alinhamento:** Aguarde as respostas do humano antes de executar a Fase 2.

---

## 3. Fase 2 — Protocolo de *Self-Patch* Controlado

Após receber as respostas da entrevista, execute nesta ordem exata:

1. **Atualizar `CLAUDE.md`**
   - Preencher exclusivamente o bloco `<!-- HARNESS:PROJECT_SLOTS:START -->` ... `<!-- HARNESS:PROJECT_SLOTS:END -->` com os valores confirmados.
2. **Inicializar a Base Obsidian (`docs/`)**
   - Atualizar os blocos `HARNESS:PROJECT_SLOTS` e o status (`template` → `active`) em:
     - `docs/00-Index-MOC.md`
     - `docs/architecture/00-Architecture-Overview.md` (incluindo tabela inicial de módulos/fronteiras)
     - `docs/runbooks/00-Operations-Runbook.md` (preencher se `HAS_OPS_TARGET: true`, ou marcar explicitamente como `N/A — no-op` se `false`)
3. **Executar *Self-Patch* nas Skills Operacionais**
   - Editar **exclusivamente** o conteúdo entre `<!-- HARNESS:PROJECT_SLOTS:START -->` e `<!-- HARNESS:PROJECT_SLOTS:END -->` em:
     - `.agents/skills/planner/SKILL.md`
     - `.agents/skills/coder/SKILL.md`
     - `.agents/skills/qa/SKILL.md`
     - `.agents/skills/handoff-ops/SKILL.md`
   - Garantir consistência cruzada total entre todos os slots (ex.: mesmos comandos, mesmo `<CONTRACTS_SSOT_PATH>`, mesma política de branch, mesmo `HAS_OPS_TARGET` e mesmas invariantes).
4. **Registrar ADR de Bootstrap em `docs/decisions/`**
   - Criar `docs/decisions/0001-harness-bootstrap.md` a partir da estrutura de `docs/decisions/0000-ADR-Template.md` registrando:
     - Data, contexto do novo projeto e resumo das escolhas de stack, SSOT, política de Git, invariantes e estratégia operacional.
     - Lista exata dos arquivos cujos blocos `HARNESS:PROJECT_SLOTS` foram preenchidos.
     - Confirmação explícita de que o fluxo de revisão e QA permanece alinhado exclusivamente ao padrão de vereditos `APPROVE` / `CHANGES_REQUESTED`, sem reintroduzir rótulos legados ou variantes paralelas.
   - Adicionar o wikilink `[[0001-harness-bootstrap|ADR-0001: Bootstrap do Harness e Configuração Inicial]]` em `docs/00-Index-MOC.md`.
5. **Auditoria de Diff do *Self-Patch***
   - Executar `rtk git status` e `rtk git diff`.
   - Conferir explicitamente que:
     - Nenhum placeholder `<...>` restou sem preenchimento nos blocos `HARNESS:PROJECT_SLOTS`.
     - Nenhuma linha fora de `HARNESS:PROJECT_SLOTS` foi alterada em `CLAUDE.md` ou nas skills em `.agents/skills/`.
     - A ADR `0001-harness-bootstrap.md` e os slots mantêm exclusivamente o padrão `APPROVE` / `CHANGES_REQUESTED` para vereditos de QA, sem rótulos legados.
     - Nenhum arquivo de código de produção foi criado ou alterado.
     - Nenhum segredo ou valor sensível foi gravado em arquivos rastreados.

---

## 4. Fase 3 — Re-Patch Futuro (Evolução Controlada)

Se o projeto mudar de stack, comandos, SSOT ou estratégia de deploy no futuro:
1. Re-execute `/init` em modo de atualização incremental (informando apenas o que mudou).
2. Edite exclusivamente os blocos `HARNESS:PROJECT_SLOTS` afetados.
3. Revise `rtk git diff` e registre uma nova ADR sequencial em `docs/decisions/NNNN-<slug>.md`, vinculando-a em `docs/00-Index-MOC.md`.

---

## 5. Encerramento & Hard Stop Pré-Implementação

Ao concluir a auditoria de diff da Fase 2:
- Apresente ao humano um resumo objetivo dos arquivos atualizados, da ADR criada e do status de `rtk git status`.
- **PARE IMEDIATAMENTE.** Não implemente nenhuma funcionalidade agora.
- Informe que o projeto está pronto para o primeiro ciclo de engenharia via modo **`planner`** (`.agents/skills/planner/SKILL.md`).
