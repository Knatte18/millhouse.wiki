# Config out of wiki — background

## Rot-aarsak

To maskiner som kjorer parallelt skriver begge til `wiki/config.yaml`, noe som gir merge-konflikter. Etter analyse er dette egentlig **to separate issues med ulik prioritet og losning**:

---

## Issue A (hoy prioritet): `autonomous_mode` er ephemeral state, ikke config

`mill-autofix` skriver `pipeline.autonomous_mode: true` til `wiki/config.yaml` naar den starter, og `false` naar den er ferdig. Dette er **feil design**:

- Det er session-state, ikke konfigurasjon. Wiki-config er delt og persistent — session-state er verken delt eller persistent.
- Krasjer prosessen, sitter flagget fast paa `true` til det manuelt resettes.
- To maskiner kan se hverandres autonomous-state og oppfore seg feil.

**Losning:** Fjern `autonomous_mode` fra `wiki/config.yaml` helt. Bruk i stedet ett av:
- Lokal fil `.millhouse/autonomous.flag` (gitignored, cleanup sletter den)
- Miljovariabel `MILL_AUTONOMOUS=1` sendt eksplisitt til subprosesser
- CLI-flagg `--autonomous` sendt gjennom subprocess-kjeden

All kode som leser `cfg["pipeline"]["autonomous_mode"]` maa oppdateres til aa lese fra ny kilde.

---

## Issue B (lavere prioritet): Full flytt av config.yaml ut av wiki

Bredere sporsmal: bor `wiki/config.yaml` og `wiki/agents.yaml` flyttes til hub-worktreen som committede filer?

**Fordeler:**
- Wiki blir kun tasks (Home.md, proposal-*.md) — ren separasjon av ansvar.
- Config-endringer blir vanlige git-commits, ikke wiki-commits.
- Ingen wiki-skriving under task-runs i det hele tatt.

**Utfordringer:**
- Task-worktrees paa gamle branches faar gammel config (wiki-config er alltid fersk).
- Plugin-oppdateringer (`update-plugins.ps1`) endrer ikke committed config automatisk — migrering maa handteres.
- Alle kallere til `load_config(wiki_path, ...)` og `_reviewers.load(wiki_path)` maa oppdateres.
- `mill-setup` maa seede config i hub, ikke wiki.

**Konklusjon:** Kan vaere riktig paa sikt, men er et storre inngrep. Issue A bor fixes uavhengig av om B gjennomfores.

---

## Apne sporsmal for Issue B

- Committed (delt via main) eller gitignored (per-maskin)?
  Trolig committed, med `.millhouse/config.local.yaml` for per-maskin-overrides.
- `agents.yaml` flytter med `config.yaml` om B gjennomfores.
- Hva skjer med config i spawned worktrees som er paa eldre branches?
