# Migrate Python invocation to `uv run` — background

## Why

Python-oppstart på Windows er ~100–200ms per `python script.py`-invokasjon. uv (Rust-skrevet Python-runner fra astral-sh, installert 2026-04-28) starter på ~10ms.

Dagens flow har subprocess-overhead på færre punkter (skripter importerer helpers in-process; subprocess kalles primært ved spawn, claim, merge, og av brukeren manuelt). Pain er ikke akutt nå.

Migreringen blir derimot relevant hvis mill beveger seg mot subprocess-CLI-arkitektur (jf. 2026-04-28-diskusjonen om strict mill↔millpy API / ports-and-adapters: hver wiki/state/review-operasjon som egen CLI). Da blir 50+ subprocess-kall per mill-go-task vanlig — 50 × 150ms = 7.5s ren oppstart-overhead vs uv's 50 × 10ms = 0.5s.

Sekundær gevinst nå: uv kan håndtere venv og dependencies via `pyproject.toml`. Slipper PYTHONPATH-trikset (`export PYTHONPATH=...; python ...`) som er kilde til recurring friction (bug-1-tråden hadde flere PowerShell-vs-Bash-feil knyttet til PYTHONPATH-syntaks).

## What

1. **Legg til `pyproject.toml`** i `plugins/mill/` med Python-versjon, runtime-dependencies (PyYAML, og hva andre mill bruker), test-dependencies, og uv-konfig så `uv run plugins/mill/scripts/mill-X.py` automatisk finner riktig venv og PYTHONPATH.
2. **Migrer invocation-linjer** i:
   - Alle SKILL.md prose-eksempler (`python plugins/mill/scripts/mill-X.py` → `uv run plugins/mill/scripts/mill-X.py`)
   - `.millhouse/<script>.py` shortcut wrappers (bruker `runpy` — sjekke at uv ikke bryter dette; ellers oppdater wrapper-templates)
   - Tester (`plugins/mill/unit_tests/run-all.py`, `plugins/mill/integration_tests/`)
   - Pre-commit hooks (om noen)
   - `update-plugins.ps1` om den invoker mill-scripts
3. **Smoke-test alle 17 mill-X.py** via `uv run` — verifiser at de fortsatt kjører identisk.
4. **Dokumenter migreringen** i CLAUDE.md (under "Conventions worth carrying"): "Mill scripts invokes via `uv run`, ikke `python`."

## Risk

Lav. uv kjører eksisterende Python-kode uten endringer; det er bare en raskere runner. Hvis noe brekker, beholder vi `python`-kommandoen som backup mens vi feilsøker. Eneste ekte risiko: shortcut-wrappers som bruker `runpy.run_path` — sjekk at uv ikke bryter denne entry-pathen før alt migreres.

## Dependencies / sequencing

- **Bug 17 (rename-scripts-to-millpy)**: hvis Option B/C valgt og scripts renamet til `millpy-X.py`, er invocation-linjene allerede touched i bug 17. uv-migrering kan arve renamede paths. Anbefalt: bug 17 først, deretter denne.
- **Bug 11 (container-restructure)**: rewriter mill-setup phase 4.7 (shortcut wrappers) og hub-detection. uv-migrering skal være kompatibel med den fix-en. Anbefalt: bug 11 først, deretter denne.
- **Strict mill↔millpy API design**: hvis denne diskusjonen lander i en konkret task som lager subprocess-CLI-er, så VINNER uv-migreringen mest når den er der. Begge kan kjøre parallelt i prinsippet, men en konsistent rekkefølge (uv først → CLI-tasken arver `uv run`-invocation) er enklere.

Anbefalt timing: SISTE i Phase E, etter bug 17 og bug 11. Da er rename-flyten og hub-overhalen ferdig, og uv-migreringen blir én ren søk-og-erstatt på `python ` → `uv run`.

## Open questions

- **Pyproject location**: `plugins/mill/pyproject.toml` eller `plugins/mill/scripts/pyproject.toml`? Avhenger av om uv skal omfatte tester også (sannsynligvis ja → `plugins/mill/`).
- **Backwards compatibility**: skal vi støtte både `python` og `uv run` i en overgangsperiode? Anbefaling: nei — én sannhetskilde. Hvis migreringen feiler på en SKILL.md, fix den, ikke bygg fallback.
- **`uv` installert per machine**: hver utviklermaskin må ha uv installert. Mill-setup Phase 1 (verify dependencies) bør sjekke dette. Lav-friction install (`irm https://astral.sh/uv/install.ps1 | iex`, ingen admin).

## Related

- 2026-04-28-diskusjonen om strict mill↔millpy API (ports-and-adapters, CLI-baserte interfaces)
- Bug 17 (rename-scripts-to-millpy) — naturlig å sekvensere etter
- Bug 11 (container-restructure) — touches mill-setup invocation flow
- Issue #35 (mill-setup SKILL.md PowerShell-vs-Bash PYTHONPATH-friction) — uv eliminerer hele PYTHONPATH-trikset, sekundær gevinst

## Folded scope

### Issue #70 — SKILL.md helper API call-shapes ut av sync med ekte signaturer

Fire TypeErrors i én mill-go-run for slug `gh-issues-comments`: `_config.load(mill_dir)` (real: `load_config(mill_dir, git_root)`), `_wiki.write_commit_push(wiki_path, msg)` (real: tre-arg signatur `wiki_path, paths, msg`), pluss to til i samme sesjon. Foldet fra task 6 — audite alle SKILL.md call-eksempler mot ekte helper-signaturer er naturlig å gjøre i same sweep som uv-migreringen berører alle invocation-linjer og SKILL.md-prosa.

### SCRIPTS.md referansedok

Ny `plugins/mill/SCRIPTS.md` som lister alle `millpy-*.py` CLI-er med argparse-tabeller og argument-signaturer. Genereres fra `--help`-output og vedlikeholdes i sync med scripts som del av uv-sweep-en. Gir CC et kanonisk oppslagssted — eliminerer behovet for å lese .py-kildekode for å forstå hva et script aksepterer.
