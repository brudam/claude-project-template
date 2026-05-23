# Protocolo de Colaboração Multi-Sessão — {{NOME_PROJETO}}

> **Para quem é este documento:** sessões Claude (várias rodando em paralelo), desenvolvedores humanos (Daniel + time), futuras integrações automatizadas (CI/CD, hooks).
>
> **Quando ler:** **NO INÍCIO de toda sessão**, antes de tocar em qualquer código.

---

## Por que este documento existe

Múltiplas sessões Claude e devs humanos podem trabalhar simultaneamente no mesmo repositório, compartilhando working tree. Sem coordenação explícita, observa-se:

- Branches contaminadas (HEAD pula entre sessões)
- Commits feitos na branch errada
- PRs criadas com `--head` errado pelo `gh`
- Docs revertidos no working tree por sessão paralela
- Trabalho duplicado por falta de visibilidade

Este protocolo elimina esses problemas com 3 fases obrigatórias: **Discovery → Trabalho → Handoff**.

---

## Fase 1 — Discovery (INÍCIO de toda sessão)

**Tempo estimado:** 3-5 minutos. Use `/discovery <tarefa>` (slash command) para automatizar.

### 1.1 Sincronizar com remoto

```bash
git fetch --all --prune
git checkout main
git pull origin main --ff-only
```

Se `--ff-only` falhar (divergência), parar e investigar.

### 1.2 Saber o que outras sessões estão fazendo

```bash
gh pr list --state open --json number,title,headRefName,updatedAt,author
git branch -r --sort=-committerdate | head -10
gh pr list --state merged --limit 10
```

### 1.3 Ler docs vivos

- `ACTIVE_WORK.md` (completo)
- `STATUS.md` (head 60)
- `CLAUDE.md` (auto-carregado)
- `INDEX.md` (se relevante)

### 1.4 Identificar memórias relevantes

Memórias persistentes em `~/.claude/projects/<id>/memory/`. Ver tabela "Memórias por contexto" em `CLAUDE.md`.

### 1.5 Conflitos potenciais

- PRs abertas tocando arquivos que você vai modificar
- Seção "Código intocável" em ACTIVE_WORK.md

### 1.6 Reporte estruturado

Antes de iniciar trabalho, reporte:
- Main HEAD + PRs abertas + branches recentes
- Memórias do escopo
- Conflitos identificados
- Plano (branch alvo + escopo)

Aguarde confirmação antes de criar branch.

---

## Fase 2 — Trabalho

### 2.1 Anunciar (`/anuncia <escopo>`)

Adicione linha em "🔴 Em andamento" do ACTIVE_WORK.md + commit em main + push.

### 2.2 Criar branch

```bash
git checkout -b <tipo>/<modulo>-<descricao>-<mes-ano>
```

### 2.3 Codar

Seguindo as regras-killer do `~/.claude/CLAUDE.md` (globais) e `CLAUDE.md` (deste projeto).

### 2.4 Quality gates antes do commit

- Lint/format completo (Pint, Prettier, ESLint, Black, etc.)
- Tests local
- `git add` seletivo (nunca `.` ou `-A`)

### 2.5 Abrir PR

```bash
gh pr create --head <sua-branch> --base main --title "<tipo>(<escopo>): <descricao>" --body "..."
```

**Sempre** com `--head` explícito.

### 2.6 Merge

Após review/CI verde:
```bash
gh pr merge <N> --squash --delete-branch
```

---

## Fase 3 — Handoff (FIM de sessão)

Use `/handoff <slug>` para automatizar.

### 3.1 Sincronizar
```bash
git fetch && git checkout main && git pull
```

### 3.2 Atualizar docs vivos

- Mover linha de "🔴 Em andamento" → "✅ Histórico recente" em ACTIVE_WORK.md
- Atualizar STATUS.md se fechou frente importante

### 3.3 Salvar memórias

Identifique padrões/decisões/jornadas novas e crie memórias em `~/.claude/projects/<id>/memory/`.

### 3.4 Commit dos docs

```bash
git add ACTIVE_WORK.md STATUS.md
git commit -m "docs: handoff sessão <slug>"
git push origin main
```

### 3.5 Resumo final

Reporte: PRs mergeadas + memórias criadas + próximas frentes + estado de main.

---

## Casos especiais

### Branch contaminada (HEAD pula sem comando seu)

Outra sessão fez `git checkout` na mesma working tree.

**Solução**: migrar para git worktree separado:
```bash
git worktree add /tmp/{{NOME_PROJETO}}-<nome>
cd /tmp/{{NOME_PROJETO}}-<nome>
```

Cada sessão tem sua working tree isolada.

### `gh pr create` com head errado

Sintoma: PR sai como `main → main` ao invés de `<branch> → main`.

**Solução**: sempre passar `--head <branch>` explícito.

### Trabalho duplicado

Duas sessões mexem no mesmo arquivo sem ver. Solução é Discovery rigoroso (passo 1.5).
