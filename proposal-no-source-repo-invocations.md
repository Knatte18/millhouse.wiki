# Block source-repo invocations of mill scripts — background

## Why

CC behandler stadig millhouse-repoet som om det selv er et plugin og kjører `python plugins/mill/scripts/<script>.py` (eller `uv run --project plugins/mill ...`) direkte fra source-treet. Det er feil:

- Repoet er **kildekoden** til pluginet, ikke pluginet
- Pluginet ligger installert i `~/.claude/plugins/cache/millhouse/<plugin>/<version>/`
- Operasjonelle kall (commit til wiki, mill-add, sidebar-regen, mill-cleanup, etc.) skal alltid bruke cache-versjonen
- Source-treet brukes kun til (a) editing og (b) tests

## Symptomer

- `plugins/mill/uv.lock` (og tilsvarende for codeguide) blir generert i source-treet av `uv run --project plugins/mill ...`
- Endringer i source påvirker ikke cache-versjonen — bugs i cache-versjonen oppdages ikke
- Source-paths lekker inn i operasjonelle kommandoer som kommer i terminal-historikken

## Allerede dokumentert (men brytes)

CLAUDE.md sier: "Mill scripts are invoked via uv run, not python. All SKILL.md examples use uv run --project ${CLAUDE_PLUGIN_ROOT} ${CLAUDE_PLUGIN_ROOT}/scripts/millpy-X.py". Men:
- Regelen er om `uv` vs `python`, ikke om source-repo vs cache. CC ser regelen, og bruker `uv` — men fra source-treet.
- Ingen eksempel viser hva som skjer hvis du IKKE har et `${CLAUDE_PLUGIN_ROOT}` i scope (typisk i en interaktiv Bash-tool-call utenfor en skill).

## Hva som må gjøres

1. **Skjerp CLAUDE.md**: legg til eksplisitt regel om at source-repo-paths (`plugins/mill/...`) ALDRI skal stå i operasjonelle Bash-kommandoer. Tester er eneste unntak.
2. **Skjerp mill-add, mill-setup og lignende SKILL.md**: vis et "wrong vs right" eksempel.
3. **Wrapper-strategi (overlapper med uv-wrapper-enforce)**: `.millhouse/<script>.py`-wrappers skal alltid ende opp med å kalle cache-versjonen via uv. CC skal kunne kalle `python .millhouse/millpy-add.py [args]` og få riktig oppførsel uten å vite hvor cachen ligger.
4. **Detection**: vurder en pre-tool-hook eller lint-regel som blokkerer Bash-kommandoer som inneholder `plugins/mill/scripts/`-paths utenfor test-kontekst.
5. **Gitignore `uv.lock` i source-treet**: `**/plugins/*/uv.lock` til `.gitignore` for å unngå lekkasje når noen (mennesker eller CC) ved en feil kjører uv fra source.

## Relasjon til uv-wrapper-enforce

uv-wrapper-enforce handler om at wrappers selv bruker `uv run`. Denne taska er en superset: wrappers skal bruke `uv run` OG mot cache-versjonen, og CC skal vite at det er den eneste lovlige måten å kjøre scripts på operasjonelt.

## Folded

(self-observed bug; user-reported as recurring CC behavior in 2026-05-04 session)
