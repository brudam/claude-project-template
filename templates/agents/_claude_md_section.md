<!-- Bloco pronto pra colar no CLAUDE.md do projeto (antes da seção "Memórias por contexto", se houver). Ajuste a TABELA ao lineup real escolhido: remova linhas de agentes que não foram criados; renomeie dev-backend/dev-frontend pro nome final (ex: dev-backend-laravel); troque qa-testes↔qa-manual e revisor-codigo↔revisor-arquitetura conforme o caso. -->

## 🤖 Agentes especializados (delega por etapa — grau A)

Time de subagentes em `.claude/agents/`. A sessão-maestro roda `/discovery` → `/anuncia` → trabalho → `/handoff` e delega nas etapas. Grau A: forte mas não-bloqueante (tarefa trivial vai inline; se pulou um agente aplicável, diga por quê).

| Etapa | Agente | Escreve prod? | Modelo |
|---|---|---|---|
| Tela/fluxo novo → spec + wireframe (vira mockup) | `ux-designer` | não | sonnet |
| Camada servidor (regra de negócio, dados, jobs) | `dev-backend` | sim | inherit |
| Tela/componente (front) | `dev-frontend` | sim | inherit |
| Antes de liberar teste (cobertura + validação) | `qa-testes` (ou `qa-manual`) | só testes | opus |
| Antes de mergear (qualidade/segurança/arquitetura) | `revisor-codigo` (ou `revisor-arquitetura`) | não (laudo) | opus |

**Cadeia padrão:** `ux-designer` → mockup aprovado → `dev-backend` ∥ `dev-frontend` → `qa-*` → `revisor-*` → merge. Os agentes **executam** este CLAUDE.md (em conflito, ele vence). Catálogo detalhado nos próprios `.claude/agents/*.md`.
