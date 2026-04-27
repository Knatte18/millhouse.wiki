# Discussion: (bug 1) PowerShell → bash i mill-setup SKILL.md

```yaml
task: (bug 1) PowerShell → bash i mill-setup SKILL.md
slug: mill-setup-skill-bash
status: discussing
parent: main
```

## Problem

`plugins/mill/skills/mill-setup/SKILL.md` inneholder PowerShell-syntaks i kommando-eksempler. Bash-tool-et i Claude Code er en Unix-shell (git-bash på Windows), så snippets med `$env:PYTHONPATH = (Resolve-Path ...)` og `${env:CLAUDE_PLUGIN_ROOT}` krasjer ved kjøring (`syntax error near unexpected token '('`). Hver code-fence er også merket ` ```powershell `, som bekrefter intensjonen og misleder lesere.

Bug-en er rapportert to ganger (issue #3 lukket uten fix, issue #35 ny 2026-04-27). Reproduserbar: en `/mill-setup`-kjøring 2026-04-27 traff feilen og måtte handles inn med `export PYTHONPATH=...` mid-session. Søk-og-erstatt i én SKILL.md.

I tillegg er det ingen sentralt sted som forteller CC å skrive PowerShell-syntaks når CC produserer kommandoer brukeren skal kopiere selv inn i sin terminal — brukerens IDE-terminal er PowerShell 5, så bash-kommandoer feiler ved paste. Denne tasken bunder en minimal PS-konvensjon inn i eksisterende skills (`mill:cli`, `mill:linting`) i samme PR.

## Scope

**In:**

- `plugins/mill/skills/mill-setup/SKILL.md` — bytt PowerShell-syntaks til bash i kommando-eksempler:
  - `$env:PYTHONPATH = "${env:CLAUDE_PLUGIN_ROOT}/scripts"` (linje 47-49) → `export PYTHONPATH="${CLAUDE_PLUGIN_ROOT}/scripts"`
  - `python "${env:CLAUDE_PLUGIN_ROOT}/scripts/_sibling.py" "<hub-path>"` (linje 79) → `python "${CLAUDE_PLUGIN_ROOT}/scripts/_sibling.py" "<hub-path>"`
  - Phase 4.7-snippet (linje 215) `sys.path.insert(0, '${env:CLAUDE_PLUGIN_ROOT}/scripts')` → `sys.path.insert(0, '${CLAUDE_PLUGIN_ROOT}/scripts')`
  - Alle ` ```powershell `-fences i filen → ` ```bash ` (samtlige forekomster)
- `plugins/mill/skills/cli/SKILL.md` — ny "PowerShell"-seksjon (5-10 linjer) som dekker:
  - Brukerens IDE-terminal er PowerShell 5; PS7-only-features (`?:` ternary, `??` null-coalescing, `&&`/`||` chaining, `Get-Content -AsHashtable`) er forbudt i kommandoer CC produserer for brukeren.
  - **Når CC printer kommandoer brukeren skal kopiere/kjøre selv → bruk PowerShell-syntaks, aldri bash.** Bash-kommandoer feiler ved paste i PS5-terminalen.
  - Når CC eksekverer via Bash-tool → bash-syntaks som før (uendret).
  - Korte eksempel-mappinger: `$env:VAR` (ikke `export VAR=`), `Get-ChildItem` (ikke `ls`), `Resolve-Path` (ikke `realpath`), `Remove-Item` (ikke `rm`).
- `plugins/mill/skills/linting/SKILL.md` — ny "PowerShell rules"-seksjon (2-3 linjer): PS5-syntaks only; PascalCase for funksjoner; full konvensjon TBD når første `.ps1` faktisk skrives.
- Røyktest etter SKILL.md-fix: kjør `export PYTHONPATH="${CLAUDE_PLUGIN_ROOT}/scripts" && python -c "import _wiki"` i bash for å bekrefte at den nye snippet-en faktisk fungerer.

**Out:**

- Bug 2 (window-title-format i `.vscode/settings.json` skrevet av mill-spawn) — allerede fikset i `c606a5a` (polish-merge); dette worktreet ble spawnet 16 minutter før mergen landet, så observert feilfil er pre-merge artefakt. Brukeren har eksplisitt sagt nei til migrerings-kommando for eksisterende worktrees.
- `mill-color.py`s preserve-existing-title-oppførsel (linje 83-103) — kunne vært strammere, men ute av scope. Brukerens beslutning konsistent med "ingen migrering".
- `wiki/proposal-mill-setup-skill-bash.md` — historisk dokumentasjon, lar PowerShell-eksemplene stå.
- Ny `ps1` plugin/skill-set — eksplisitt avvist; bake inn i eksisterende skills.
- `mill:testing` skill — for vag for PS-Pester-konvensjoner; utsettes til vi faktisk har en `.ps1` å teste.
- Automatiserte lint/grep-tester som fanger PowerShell-syntaks i SKILL.md-filer — engangsfix, ikke verdt automatisering.
- Endring av selve fixen i `_vscode.py`, `mill-spawn.py`, `mill-color.py`, `mill-worktree.py` — disse produserer allerede `<short>: <slug>` (verifisert i [`_vscode.py`](plugins/mill/scripts/_vscode.py)).

## Decisions

### Drop bug 2 fra scope

- Decision: Bug 2 (window-title) droppes helt fra denne tasken. Ingen kode-arbeid, ingen migrering, tasken forblir kun bug 1 + bake-inn av PS-konvensjoner.
- Rationale: Polish-mergen `c606a5a` har allerede fikset `_vscode.write_settings` til `<short>: <slug>`-form, og alle tre callers (`mill-spawn`, `mill-color`, `mill-worktree`) er oppdatert. Brukeren har sagt nei til migrering av eksisterende worktrees. Det er null kode-endringer som gjenstår.
- Rejected: (a) inkludere som verifikasjons-trinn — unødvendig, polish-mergen har egne tester; (b) skrive migrerings-kommando — eksplisitt avvist av bruker; (c) endre `mill-color.py` preserve-eksisterende-tittel — scope-ekspansjon uten konkret behov.

### Bake PS-konvensjoner inn i eksisterende skills, ikke ny plugin

- Decision: Bake PowerShell-konvensjoner inn i `mill:cli` (invocation + når-å-bruke) og `mill:linting` (style — minimal). Ingen ny `ps1` plugin.
- Rationale: Brukeren skriver sjelden `.ps1`-script; kompleksitet av en hel plugin matcher ikke faktisk bruk. `mill:cli` er allerede "shell command guidelines" — naturlig hjem for invocation-regler. `mill:linting` har allerede en "Python rules"-seksjon som mønster — å legge til PS-rules-seksjon parallelt er konsistent.
- Rejected: (a) ny `ps1` plugin med build/comments/testing — for stort for faktisk bruk; (b) bare `mill:cli` (alt på ett sted) — `mill:linting` er der style-rules hører hjemme per eksisterende mønster; (c) bare `mill:linting` — invocation/når-å-bruke er ikke style, hører i cli; (d) inkludere `mill:testing` — for vagt uten konkret PS-test-behov.

### CC printer PS for brukeren, ikke bash

- Decision: Ny eksplisitt regel i `mill:cli`: når CC produserer kommandoer brukeren skal kopiere/kjøre selv, skriv PowerShell. Når CC eksekverer via Bash-tool, skriv bash som før.
- Rationale: Brukerens IDE-terminal er PowerShell 5 (dokumentert i global CLAUDE.md). Bash-kommandoer feiler ved paste — observert gjentagende. Dette er en CC-output-regel, ikke en CC-execution-regel.
- Rejected: (a) "bruk hva CC vil" — feiler i praksis, tilbakefall til bash; (b) plassere regelen i `mill:conversation` (response-style) — den hører konseptuelt til "hva slags kommandoer", som er cli-territorium.

### Minimal PS-innhold i første versjon

- Decision: 5-10 linjer i `mill:cli`, 2-3 linjer i `mill:linting`. Ingen full PS-styleguide, ingen Pester-eksempler.
- Rationale: Vi har ingen `.ps1` i repoet i dag. Å skrive en full styleguide nå er spekulativt. Vekst når reelle behov dukker opp.
- Rejected: (a) full skill-set med build/comments/testing — premature optimization; (b) bare invocation, ingen linting-tillegg — bryter "blanding"-beslutningen; (c) PS-style i 30+ linjer — for mye skill-text uten konkret bruk.

### Røyktest av fixen

- Decision: Etter SKILL.md-fix, kjør `export PYTHONPATH="${CLAUDE_PLUGIN_ROOT}/scripts" && python -c "import _wiki"` i bash som verifikasjon.
- Rationale: Billig (én kommando), bekrefter at den nye snippet-en faktisk fungerer i målmiljøet (Bash-tool). Issue #3 ble lukket uten fix; røyktesten beskytter mot at samme glipp skjer igjen.
- Rejected: (a) ingen røyktest — historikken viser at lesetest alene har feilet før; (b) full `/mill-setup`-rerun mot scratch-repo — for tungt for en prose-fix; (c) automatisert grep-test for PS-syntaks i SKILL.md-filer — engangsfix, ikke verdt vedlikehold.

## Technical context

**Filen som skal endres:**

- [`plugins/mill/skills/mill-setup/SKILL.md`](plugins/mill/skills/mill-setup/SKILL.md) — én fil, prose-only. Ingen Python, ingen tester, ingen API-endringer.

**Relevante steder for verifikasjon:**

- [`plugins/mill/scripts/_vscode.py`](plugins/mill/scripts/_vscode.py) linje 33-47 (`_derive_window_title`): bekrefter at title-format er `<short>: <slug>` etter polish-merge. Brukes som referanse for at bug 2 er ute av scope.
- [`plugins/mill/scripts/mill-spawn.py`](plugins/mill/scripts/mill-spawn.py) linje 213-215: nåværende mill-spawn kaller `_vscode.write_settings(... short_name=short, slug=slug)`. Ingen `window_title=`.

**Skills som utvides:**

- [`plugins/mill/skills/cli/SKILL.md`](plugins/mill/skills/cli/SKILL.md) — kort fil i dag (24 linjer), vokser til ~35.
- [`plugins/mill/skills/linting/SKILL.md`](plugins/mill/skills/linting/SKILL.md) — har "Python rules" som mønster; ny "PowerShell rules"-seksjon legges parallelt.

**Eksisterende konvensjoner som SKILL.md-rendringen må respektere:**

- Markdown-skill ([`plugins/mill/skills/markdown/SKILL.md`](plugins/mill/skills/markdown/SKILL.md)): YAML frontmatter (`---`) er reservert for SKILL.md selv — det stemmer for vår fil. Ingen endring i frontmatter-form.
- Code-fences merkes med språk-tag for syntax-highlighting; bytte fra `powershell` til `bash` er konsistent med resten av repo (ingen andre `powershell`-fences i mill-skill-treet).

**Verifisering at konteksten er korrekt:**

- `grep -nE "\$env:|\\\${env:|powershell" plugins/mill/skills/mill-setup/SKILL.md` skal returnere null treff etter fix (modulo tilfeller der teksten beskriver hva PS *ikke* skal brukes til).

## Constraints

Ingen `CONSTRAINTS.md` i hub-rot (sjekket via `_constraints.read_if_exists()`-mønster).

Implisitte constraints fra eksisterende kode-base:

- **`${CLAUDE_PLUGIN_ROOT}` er load-bearing** — alle plugin-script-referanser må gå via `${CLAUDE_PLUGIN_ROOT}` (CLAUDE.md path invariants), aldri via `plugins/mill/...` direkte. Fixen må bevare denne semantikken; bytte til `realpath plugins/mill/scripts` (som proposal-en skisserer som alternativ) ville bryte invariant. Foretrukket: behold `${CLAUDE_PLUGIN_ROOT}` med bash-syntaks (`${CLAUDE_PLUGIN_ROOT}`, ikke `${env:CLAUDE_PLUGIN_ROOT}`).
- **Idempotens i mill-setup** — alle phase-eksempler må fortsatt være idempotent-safe. Ingen kommando-endring som introduserer side-effects (f.eks. `realpath` med relative paths).
- **Eksisterende `mill:cli`/`mill:linting`-stil** — korte, listebaserte, ingen prose-tunge avsnitt. PS-tilleggene må matche den stramme tonen.

## Testing

**Bug 1 (SKILL.md-fixen):**

- Manuell røyktest (ikke unit-test): `export PYTHONPATH="${CLAUDE_PLUGIN_ROOT}/scripts" && python -c "import _wiki"` i bash. Suksess = ingen exception, ingen feilkode.
- Visuell lesetest: `grep -nE "\\\$env:|\\\$\\{env:|powershell" plugins/mill/skills/mill-setup/SKILL.md` returnerer null treff i kommando-eksempel-fences. Mønsteret må fange både `$env:` (linje 47-48) og `${env:CLAUDE_PLUGIN_ROOT}` (linje 79 og 215) — uten `\\\$\\{env:`-grenen ville fixen kunne slippe gjennom med uendrede `${env:...}`-referanser.

**`mill:cli` og `mill:linting` SKILL.md-utvidelser:**

- Ingen automatisert test. Skills er prose; valideringen er at innholdet leses og applikeres av CC i fremtidige sessions.
- Ingen ny TDD-kandidat. Tasken endrer ingen Python-kode.

**Eksisterende tester som må passere uendret:**

- `python plugins/mill/unit_tests/run-all.py` skal kjøre uten regresjoner (sanity, ikke ny dekning).

**Edge cases verdt å nevne for plan-skrivingen:**

- SKILL.md har flere ` ```powershell `-fences. Plan må eksplisitt si "alle forekomster", ikke bare de tre konkrete linjenumrene som proposal-en viser, fordi linjenumre kan ha forskjøvet seg siden proposal-en ble skrevet.
- `${env:CLAUDE_PLUGIN_ROOT}` forekommer minst to ganger (linje 79 og 215). Plan må fange begge.

## Q&A log

- **Q:** Skal bug 2 (window-title) bundles inn i tasken? **A:** Nei — polish-mergen har allerede fikset koden, ingen migrering ønsket, drop helt fra scope.
- **Q:** Er current title-format `MH: mill-setup-skill-bash` kort nok? **A:** Ja, slug er kort nok som task-spesifikt navn for nå.
- **Q:** Skal `proposal-mill-setup-skill-bash.md` oppdateres? **A:** Nei — historisk dokumentasjon, la PS-eksempler stå.
- **Q:** Verifikasjon etter fix? **A:** Røyktest med `export PYTHONPATH=... && python -c "import _wiki"`. Ikke full mill-setup-rerun.
- **Q:** Skal vi lage automatisert lint/test for PS-syntaks i SKILL.md? **A:** Nei, engangsfix, ikke verdt automatisering.
- **Q:** Skal vi lage en ny `ps1` plugin med skill-set? **A:** Nei. Bake inn i eksisterende skills.
- **Q:** Hvor bakes PS-konvensjonene inn? **A:** `mill:cli` (invocation + når-å-bruke) + `mill:linting` (minimal style-seksjon). Ikke `mill:testing` (for vagt).
- **Q:** Hva er minimums-innhold for PS-seksjonen? **A:** Bare invocation + en eksplisitt regel om at CC skal skrive PS når brukeren skal kopiere/kjøre kommandoer selv (5-10 linjer i cli). 2-3 linjer i linting.
- **Q:** Hvilken farge har worktreet? **A:** `#7d2d6b` = `purple` (palette-match). Ingen kode-konsekvens, kun for VS Code title-bar.
