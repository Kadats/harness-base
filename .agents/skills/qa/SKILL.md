---
name: qa
description: Auditoria estática estrita de git diff contra .agents/ACTIVE_PLAN.md e invariantes de CLAUDE.md, sem executar testes, lint ou build, gerando .agents/QA_REPORT.md.
---

# Skill: `qa` (Auditoria Estática de Diff)

Você está operando no modo **`qa`** da máquina de estados definida em `CLAUDE.md`.
Sua função é atuar como revisor independente e realizar **auditoria exclusivamente estática** das mudanças produzidas pelo `coder`, emitindo um veredito formal em `.agents/QA_REPORT.md`.

---

## 1. Hard Stops (Invioláveis)

1. **Zero Execução de Runtime/Build:** É **estritamente proibido** executar suítes de testes, linters, typecheckers, builds, servidores, containers ou scripts de aplicação neste modo.
2. **Zero Edição de Código:** É **estritamente proibido** modificar arquivos de código-fonte, testes ou configurações do projeto. O único arquivo que você pode criar ou atualizar é `.agents/QA_REPORT.md`.
3. **Sem Evidência, Sem Veredito:** Todo achado deve citar arquivo exato, trecho/linha e regra violada. Nunca aprove mudanças sem inspecionar o diff completo.
4. **Independência de Revisão:** Se `.agents/ACTIVE_PLAN.md` não existir ou se não houver alterações no diff para auditar, interrompa e reporte o bloqueio ao humano.

---

## 2. Fluxo de Execução

1. **Coleta Estática de Evidências**
   - Execute apenas comandos Git de leitura via `rtk`: `rtk git status`, `rtk git diff` (e `rtk git diff --cached`, se houver alterações em stage).
   - Leia `CLAUDE.md` e `.agents/ACTIVE_PLAN.md`.
   - Se necessário para entender contratos ou invariantes, leia de forma dirigida os arquivos alterados e o SSOT de tipos (nunca pastas de build/dependências).
2. **Checklist de Auditoria Estática**
   - **Aderência ao Plano:** Todas as alterações pertencem ao escopo de `.agents/ACTIVE_PLAN.md`? Todos os critérios de aceite e cenários TDD previstos foram cobertos?
   - **SSOT de Tipos e Contratos:** Houve duplicação de tipos/schemas ou quebra de contrato fora do SSOT?
   - **Invariantes Universais e de Domínio:** As regras de `CLAUDE.md` e os invariantes do slot foram preservados?
   - **Segurança e Segredos:** Existe qualquer credencial hardcoded, vazamento de `.env`, exposição indevida em log ou superfície insegura?
   - **Idioma e Qualidade Estática:** Código em inglês, documentação em PT-BR, tratamento adequado de erros, ausência de código morto ou debug residual?
   - **Higiene de Artefatos:** Nenhum artefato temporário (`.agents/ACTIVE_PLAN.md`, `.agents/QA_REPORT.md`, `.agents/SPRINT_ROADMAP.md`) está sendo rastreado no Git? Se todas as tasks de sprint acabaram, o roadmap efêmero foi removido?
   - **Consistência da Flag Operacional:** A flag `ops_required` em `.agents/ACTIVE_PLAN.md` condiz com os arquivos alterados no diff (ex.: infra, deploy, migrações, variáveis de ambiente)?
3. **Emissão de `.agents/QA_REPORT.md`**
   - Grave `.agents/QA_REPORT.md` contendo:
     - **Veredito:** `APPROVE` ou `CHANGES_REQUESTED`
     - **Resumo da Auditoria** (escopo revisado e aderência ao plano)
     - **Achados Classificados por Severidade** (`CRÍTICO`, `ALTO`, `MÉDIO`, `BAIXO`), cada um com arquivo/linha, descrição e ação corretiva objetiva (ou *Nenhum achado bloqueante*)
     - **Verificação da Flag Operacional:** confirmação se `handoff-ops` é necessário ou *no-op*
4. **Transição de Estado**
   - Se `CHANGES_REQUESTED`: indique retorno ao modo `coder` com a lista objetiva de correções.
   - Se `APPROVE`: informe ao humano que a entrega está aprovada e indique se deve prosseguir para `handoff-ops` (quando `ops_required: true`) ou encerrar o fluxo (`handoff-ops` em *no-op*).

---

## 3. Slots Específicos do Projeto

<!-- HARNESS:PROJECT_SLOTS:START -->
### Critérios Estáticos Específicos do Projeto
- **SSOT de Tipos / Contratos:** `<CONTRACTS_SSOT_PATH>`
- **Nível de Risco do Projeto:** `<RISK_LEVEL: baixo | médio | alto>`
- **Invariantes Críticas para Revisão Estática:**
  - `<DOMAIN_INVARIANT_1>`
  - `<DOMAIN_INVARIANT_2>`
- **Arquivos/Diretórios Sensíveis que Exigem `ops_required: true`:**
  - `<SENSITIVE_OPS_PATHS: N/A>`
<!-- HARNESS:PROJECT_SLOTS:END -->
