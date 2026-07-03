# Template de agentes especializados — receita de bootstrap

> Usado pelo `/init-projeto`. Materializa em `<projeto>/.claude/agents/*.md` um time de
> subagentes **adaptado à stack**. Não copie cru — cada agente deve **ler o CLAUDE.md
> do projeto** (fonte da verdade) e refletir a stack/regras-killer reais.

## 1. Escolher o lineup por stack

O lineup **muda** conforme o projeto. Regra de decisão:

| Condição detectada | Lineup |
|---|---|
| **Web full-stack com framework** (Laravel/Rails/Django + front) | `ux-designer` · `dev-backend` · `dev-frontend` · `qa-testes` · `revisor-codigo` |
| **Backend/API only** (sem UI própria) | `dev-backend` · `qa-testes` · `revisor-codigo` (sem ux/front) |
| **Legado procedural / sem framework** (PHP puro, scripts) | `ux-designer` (se tem UI) · `dev-<linguagem>-legado` · `qa-manual` · `revisor-codigo` |
| **Sem testes automatizados** | trocar `qa-testes` → **`qa-manual`** (protocolo de teste manual É o gate) |
| **Multi-tenant / arquitetura forte (personas, Outbox, ADRs)** | trocar `revisor-codigo` → **`revisor-arquitetura`** (checklist de princípios/anti-padrões do projeto) |
| **Front em repo separado (SPA)** | `dev-frontend` aponta pro repo do front + regras de paridade/design-system |

Não crie agente que não se aplica (ex: sem UI → sem `ux-designer`/`dev-frontend`).

## 2. Preencher cada template

Cada arquivo tem um bloco `<!-- PREENCHER -->` no topo. Substitua pelos valores reais
detectados (não deixe placeholder no arquivo final):

- `{{PROJETO}}` — nome do projeto
- `{{STACK}}` — ex: "Laravel 12 · PHP 8.3 · Blade+React · MariaDB"
- `{{DOMINIO}}` — o que o produto faz + quem é o usuário final
- `{{TEST_CMD}}` — comando de teste real (ex: `vendor/bin/pest`, `php artisan test`, `npm test`) ou "sem suíte — teste manual"
- `{{LINT_CMD}}` — ex: `vendor/bin/pint`, `npm run lint`, `black`
- `{{FRONT_STACK}}` — ex: "Blade + React 19 + Tailwind" / "jQuery + Bootstrap 5" / "Vue SPA (repo X)"
- `{{DESIGN_SYSTEM}}` — path/doc do design system se houver
- `{{REGRAS_KILLER}}` — 3-6 regras-killer do CLAUDE.md do projeto que o agente deve honrar

Deixe o **corpo genérico intacto** — ele já manda "ler o CLAUDE.md, em conflito ele vence".
O valor está em ancorar as regras-killer e os comandos reais de gate.

## 3. Modelos (frontmatter `model:`)

- `revisor-*` e `qa-*` → **opus** (raciocínio de auditoria/repro).
- `ux-designer` → **sonnet**.
- `dev-*` → **inherit** (herda o modelo da sessão).

## 4. Ligar no CLAUDE.md do projeto

Adicione a seção `## 🤖 Agentes especializados` (bloco pronto em `_claude_md_section.md`)
com a tabela etapa→agente e a cadeia padrão. Grau A (forte, não-bloqueante).

## 5. Compartilhar com o time (git)

Se o `.gitignore` ignora `.claude/*`, adicionar `!.claude/agents/` (espelha `!.claude/commands/`).
Commit: `chore(agentes): time de subagentes + delegação por etapa no CLAUDE`.

## Cadeia padrão de frente

`ux-designer` → mockup aprovado → `dev-backend` ∥ `dev-frontend` → `qa-*` → `revisor-*` → merge.
