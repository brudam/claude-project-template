# Slash Commands — {{NOME_PROJETO}}

Comandos específicos deste projeto. Comandos universais (`/discovery`, `/discovery-curto`, `/anuncia`, `/handoff`, `/init-projeto`) ficam em `~/.claude/commands/` e funcionam aqui automaticamente.

## Comandos deste projeto

_(Nenhum ainda — adicione conforme padrões emergirem.)_

## Como adicionar comando específico

1. Criar `.claude/commands/<nome>.md` com frontmatter `description:` e prompt no corpo
2. Use `$ARGUMENTS` para receber parâmetros do user
3. Commit + PR

## Exemplo de comando especializado

Veja exemplos no TransportTMS (PR #258): `/cadastro-novo` orienta refatoração de cadastros ricos seguindo padrão consolidado.
