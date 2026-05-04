# Script invocation hygiene — background

Konsolidert fra hub-path-vs-git-root og no-source-repo-invocations. Begge handler om hva scripts antar om sin egen root: én bruker `git_root` der den skulle brukt `cwd`, den andre kjører fra source-treet der den skulle brukt plugin-cachen.

## To underdomener

### A. cwd vs git-toplevel — `.millhouse/` og `.wiki` på feil sted

`git rev-parse --show-toplevel` returnerer repo-roten, ikke cwd (hubben). Når mill brukes som plugin i en undermappe av et større repo, konstruerer 5 scripts `.millhouse/`-stier fra feil root — `.millhouse/` (og `.wiki` etter rename-hub-junctions) havner på repo-roten i stedet for cwd.

**Berørte scripts:**

| Script | Linje | Feil |
|---|---|---|
| `millpy-claim.py` | 167 | `mill_dir = git_root / ".millhouse"` |
| `millpy-color.py` | 79 | `mill_dir = git_root / ".millhouse"` |
| `millpy-spawn.py` | 107 | kopierer `.millhouse/` fra `git_root / ".millhouse"` |
| `millpy-worktree.py` | 269 | samme |
| `_config.py` | 42 | `local_path = git_root / ".millhouse" / "config.local.yaml"` |

`millpy-terminal.py` og `millpy-vscode.py` er korrekte — de bruker `resolve_hub_relative_path`.

**Fix:** Erstatt `git_root / ".millhouse"` med `Path.cwd() / ".millhouse"` i de berørte scriptene. `_config.py` bør ta worktree-root (cwd) som parameter. Samme prinsipp for `.wiki`-junctionstien (ny layout fra rename-hub-junctions): opprettes som `cwd / ".wiki"`, ikke `git_root / ".wiki"`.

### B. Source-repo vs plugin-cache — feil invocation root

CC behandler stadig millhouse-repoet som om det er et plugin og kjører `python plugins/mill/scripts/<script>.py` direkte fra source-treet. Repoet er **kildekoden** til pluginet, ikke pluginet — pluginet ligger installert i `~/.claude/plugins/cache/millhouse/<plugin>/<version>/`. Operasjonelle kall (commit til wiki, mill-add, sidebar-regen, mill-cleanup, etc.) skal alltid bruke cache-versjonen.

**Symptomer:**
- `plugins/mill/uv.lock` (og codeguide tilsvarende) blir generert i source-treet av `uv run --project plugins/mill ...`
- Endringer i source påvirker ikke cache-versjonen — bugs i cache-versjonen oppdages ikke
- Source-paths lekker inn i operasjonelle kommandoer

**Allerede dokumentert (men brytes):** CLAUDE.md har "Mill scripts are invoked via uv run, not python", men regelen er om `uv` vs `python`, ikke om source-repo vs cache. CC ser regelen og bruker `uv` — men fra source-treet.

**Fix:**
1. Skjerp CLAUDE.md med eksplisitt regel: source-repo-paths (`plugins/mill/...`) skal ALDRI stå i operasjonelle Bash-kommandoer. Tester er eneste unntak.
2. Skjerp mill-add, mill-setup og lignende SKILL.md med "wrong vs right" eksempler.
3. `.millhouse/`-wrappers skal alltid forwarde til cache via uv (overlapper med `uv-wrapper-enforce`).
4. Gitignore `**/plugins/*/uv.lock` for å unngå lekkasje når noen ved en feil kjører uv fra source.
5. Vurder pre-tool-hook eller lint-regel som blokkerer Bash-kommandoer med `plugins/mill/scripts/`-paths utenfor test-kontekst.

## Felles tematikk

Begge underdomener er om at scripts og deres invocation må vite hvilken root de tilhører:
- (A) lokal root: cwd (hubben), ikke git-toplevel
- (B) globalt root: plugin-cache, ikke source-tre

Felles fix-overflater:
- SKILL.md-prosa: konsekvent bruk av `Path.cwd()` og `${CLAUDE_PLUGIN_ROOT}` i alle eksempler
- `_paths.py`: helpers er allerede der (`resolve_hub_relative_path`); må brukes konsekvent
- `.millhouse/`-wrappers: må peke til cache OG bruke cwd-relative paths

## Folded

(begge underdomener self-observed; ingen GH-issues)
