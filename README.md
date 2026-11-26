# Skillsopencode

Setup pessoal do OpenCode V2: skills, agentes próprios e roteamento de
modelos com esforço por tarefa.

Baseado no padrão da comunidade (coleção superpowers + docs V2 do OpenCode):
**modelo inteligente planeja, modelo barato e rápido executa**.

## Roteamento de modelos

Dados de custo da instalação local; inteligência segundo o Artificial
Analysis Index.

| Papel | Modelo | Esforço | Custo in/out (1M) | Inteligência (AA) |
|---|---|---|---|---|
| `build` (principal) | `opencode-go/glm-5.3#high` | high | $1.40/$4.40 | 45 |
| `plan` (planejador) | `opencode-go/glm-5.3#max` | max | $1.40/$4.40 | 45 |
| `general` (worker denso) | `opencode/deepseek-v4.1-flash#high` | high | $0.12/$0.48 | 33 |
| `explore` (varredura) | `opencode/deepseek-v4.1-flash#low` | low | $0.12/$0.48 | 33 |
| `title`/`summary`/`compaction` | `opencode/deepseek-v4.1-flash#low` | low | $0.12/$0.48 | 33 |

Regras:

1. **Esforço proporcional à complexidade da tarefa** — `#max` só no
   planejador (roda pouco e rende mais); `#high` no que edita/arquiteta;
   `#low` em varredura e tarefas ocultas de manutenção.
2. **Variant sempre pinada** (`#low/#high/#max`): esforço é uma variante do
   modelo, não um parâmetro — subagente que define modelo sem variante perde
   o reasoning-effort silenciosamente.
3. Provider `opencode` do DeepSeek v4.1-flash é mais barato que o
   `opencode-go` ($0.12 vs $0.15 / $0.48 vs $0.60) — usar `opencode/`.

## Agentes próprios (`agents/`)

Workers em DeepSeek v4.1-flash, formato Markdown V2
(`~/.config/opencode/agents/<name>.md`):

| Agente | Esforço | Faz | Permissões |
|---|---|---|---|
| `reviewer` | high | Revisa diff/commits por severidade com `path:line` | read-only (+git diff/log/show) |
| `researcher` | low | Pesquisa web + codebase, relatório com fontes citadas | sem edit/shell |
| `tester` | high | Roda a suíte, tria falhas, corrige as pequenas com verificação | edit+shell, sem subagent |
| `documenter` | high | Docs a partir de código/diffs reais | edit só em Markdown |

## Skills (`*/SKILL.md`)

14 skills adaptadas para o OpenCode V2 (coração da coleção superpowers,
reescritas): brainstorming, writing-plans, executing-plans,
subagent-driven-development, dispatching-parallel-agents,
test-driven-development, systematic-debugging, requesting-code-review,
receiving-code-review, verification-before-completion, using-git-worktrees,
finishing-a-development-branch, writing-skills, e **using-skills** (índice
que roteia cada fase da tarefa para a skill certa).

## Instalação

```sh
git clone git@github.com:cleiton1231/Skillsopencode.git
# skills
mkdir -p ~/.config/opencode/skills
cp -r Skillsopencode/*/ ~/.config/opencode/skills/
# agentes
mkdir -p ~/.config/opencode/agents
cp Skillsopencode/agents/*.md ~/.config/opencode/agents/
```

O bloco `agents` do `opencode.jsonc` está em
[`config.example.jsonc`](config.example.jsonc) — mesclar no
`~/.config/opencode/opencode.jsonc`. Config aplica ao vivo, sem restart.

## Fontes

- Artificial Analysis — GLM-5.3 vs DeepSeek v4.1 Flash (inteligência,
  velocidade, custo)
- Docs OpenCode V2 — [agents](https://opencode.ai/docs/agents/),
  [config](https://opencode.ai/config.json)
- Comunidade — obra/superpowers, gists de setups de agentes
