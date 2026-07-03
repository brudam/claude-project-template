# Claude Project Template

> Template para inicializar projetos novos com a estrutura padrão de coordenação Claude (Brudam).

## O que vem no template

```
.
├── CLAUDE.md.template              ← Renomear → CLAUDE.md e preencher placeholders
├── ACTIVE_WORK.md                  ← Tabela viva de trabalho em andamento
├── STATUS.md                       ← Sprint atual + warnings
├── COLLABORATION_PROTOCOL.md       ← Discovery → Trabalho → Handoff
├── INDEX.md                        ← Mapa de docs autoritativas
├── .gitignore                      ← Permite .claude/commands/, ignora settings.local.json
├── .claude/
│   └── commands/
│       └── README.md               ← Como adicionar comandos específicos
└── templates/
    └── agents/                     ← Templates dos subagentes (ux/dev/qa/revisor) + receita
```

## 🤖 Agentes especializados

`templates/agents/` traz um time de subagentes **fill-in** que o `/init-projeto` materializa em `.claude/agents/` **adaptado à stack** do projeto. Leia `templates/agents/README.md` (receita: lineup por stack + placeholders + modelos).

- Base: `ux-designer`, `dev-backend`, `dev-frontend`, `qa-testes`
- Variantes: `qa-manual` (projeto sem testes automatizados), `revisor-codigo` (padrão), `revisor-arquitetura` (multi-tenant/personas/ADRs)
- `_claude_md_section.md`: bloco pronto pra colar no CLAUDE.md (tabela etapa→agente)

Cadeia padrão: `ux-designer` → mockup aprovado → `dev-backend` ∥ `dev-frontend` → `qa-*` → `revisor-*` → merge. Grau A (forte, não-bloqueante). Cada agente lê o CLAUDE.md do projeto (fonte da verdade).

## Como usar

### Opção 1 — Via slash command `/init-projeto`

Em qualquer projeto novo (dentro do diretório):
```
/init-projeto <NomeProjeto>
```

Claude detecta stack, clona o template, customiza placeholders, ajusta `.gitignore`.

### Opção 2 — Via GitHub template

```bash
gh repo create brudam/<novo-projeto> --template brudam/claude-project-template --private --clone
cd <novo-projeto>
# Editar CLAUDE.md.template substituindo {{NOME_PROJETO}}, {{STACK}}, etc.
# Renomear para CLAUDE.md
```

### Opção 3 — Cópia manual

```bash
cp -r ~/rodo-dev/claude-project-template/{CLAUDE.md.template,ACTIVE_WORK.md,STATUS.md,COLLABORATION_PROTOCOL.md,INDEX.md,.claude,.gitignore} <novo-projeto>/
```

## Placeholders

Substitua nos arquivos:
- `{{NOME_PROJETO}}` → nome do projeto
- `{{STACK}}` → stack (ex: "Laravel 11 + MySQL multi-tenant")
- `{{REMOTE}}` → URL do git remote
- `{{DATA_INICIO}}` → data ISO de início (ex: "2026-05-23")

## Estrutura recomendada para o projeto após bootstrap

```
<projeto>/
├── CLAUDE.md                       ← preenchido a partir do template
├── ACTIVE_WORK.md
├── STATUS.md
├── COLLABORATION_PROTOCOL.md
├── INDEX.md
├── .claude/
│   └── commands/                   ← comandos específicos (criar conforme padrões)
├── .gitignore
├── code/                           ← código da aplicação
├── docs/                           ← documentação
├── mockups/                        ← HTML mockups (regra: mockup antes de tela)
├── plano/                          ← specs de frentes ativas
└── roadmap/                        ← roadmap por módulo
```

## Memórias

Memórias de cada projeto ficam em `~/.claude/projects/<id>/memory/` automaticamente. Cada projeto tem seu MEMORY.md (índice).

## Manutenção do template

Iterações sobre este template via PRs em `brudam/claude-project-template`. Mudanças aprovadas se aplicam a projetos novos; projetos existentes podem absorver via `git diff` manual.

## Comandos universais disponíveis em qualquer projeto

Herdados de `~/.claude/commands/`:

| Comando | Uso |
|---|---|
| `/discovery <tarefa>` | Discovery completo de 8 passos |
| `/discovery-curto <tarefa>` | Discovery enxuto |
| `/anuncia <escopo>` | Adiciona linha em ACTIVE_WORK + commit |
| `/handoff <slug>` | Encerra sessão estruturada |
| `/init-projeto <nome>` | Bootstrap novo projeto com este template |

Ver `~/.claude/CLAUDE.md` (preferências pessoais globais).
