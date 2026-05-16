# Config out of wiki — background

## Rot-aarsak

Wiki er et eget git-repo som oppdateres kontinuerlig. To maskiner som kjorer parallelt kan begge skrive til wiki/config.yaml, noe som gir merge-konflikter. I tillegg har config.yaml endret syntax flere ganger, og eksisterende konfig-filer bryter stille naar plugin oppdateres.

---

## Beslutning: config ut av wiki, overlay-mønster

### 1. Config ut av wiki

`wiki/config.yaml` og `wiki/agents.yaml` flyttes ut. Wiki inneholder etter dette kun:
- `Home.md` (task-indeks)
- `proposal-*.md` (task-bakgrunn)

### 2. Plassering: én tracked rot-fil + lokal `.millhouse/`

Delt config og lokal state separeres slik at gitignore forblir uberørt og ingen carve-outs trengs:

```
<repo>/
  mill-config.yaml               ← tracked, committed til main-branch (kun overrides av template)
  .millhouse/                    ← gitignored (uendret semantikk)
    config.local.yaml            ← per-maskin overrides av mill-config
    agents.local.yaml            ← per-maskin agents-overrides (sjelden — kun for Ollama-LAN, intern API, etc.)
    millpy-*.ps1                 ← genererte PS-wrappere fra mill-setup
    autonomous.flag              ← ephemeral session-state (se §5)
```

`mill-config.yaml` ligger som vanlig repo-rot-konfigfil på linje med `.gitignore`, `CLAUDE.md`, `pyproject.toml` — ingen wrapper-mappe nødvendig.

`agents.yaml` får INGEN tracked repo-fil. Innholdet eies av pluginens template og følger plugin-oppdateringer automatisk; maskiner med spesielle behov lager `.millhouse/agents.local.yaml`.

### 3. Overlay-mønster

**Config** — tre lag i prioritetsrekkefølge (sist vinner):

```
1. Plugin-template  (${CLAUDE_PLUGIN_ROOT}/templates/mill-config.yaml)   — alle defaults
2. mill-config.yaml                                                       — repo-overrides (sparse, committed)
3. .millhouse/config.local.yaml                                           — per-maskin overrides (gitignored)
```

**Agents** — to lag:

```
1. Plugin-template  (${CLAUDE_PLUGIN_ROOT}/templates/mill-agents.yaml)   — alle agent-definisjoner
2. .millhouse/agents.local.yaml                                           — per-maskin overrides (valgfri, gitignored)
```

Fordeler:
- Plugin-oppdatering legger til nye nøkler og nye agenter automatisk via templaten.
- `mill-config.yaml` er minimal (kun det som avviker fra defaults).
- Ingen tracked agents-fil — modell-katalogen drives av plugin, ikke av repo.

### 4. Validering av ukjente nøkler

`load_config()` og `load_agents()` validerer overrides mot template-skjemaet og advarer (eller feiler) paa ukjente nøkler. Fanger opp stille syntaks-brudd som "du har `pipeline.implementer` men det heter naa `roles.implementer`".

### 5. `autonomous_mode` fjernes fra config

`pipeline.autonomous_mode` er ephemeral session-state, ikke konfigurasjon. Fjernes fra config.yaml. Erstattes med lokal fil `.millhouse/autonomous.flag` (gitignored, cleanup sletter den). All kode som leser `cfg["pipeline"]["autonomous_mode"]` oppdateres.

### 6. Mill-spawn og worktree-kopiering

Worktrees er ekte git-worktrees med felles working state — `mill-config.yaml` er commited til main-branch og er dermed allerede tilgjengelig i hver worktree via git. Ingen ekstra kopiering nødvendig.

`.millhouse/`-mappa er per-worktree og populeres av `mill-setup`/`mill-spawn` med riktige PS-wrappere; `config.local.yaml` og `agents.local.yaml` arves *ikke* automatisk på tvers av worktrees — operatør kopierer manuelt hvis ønsket.

---

### 7. Mill-setup migrerer eksisterende hubs

Eksisterende hubs har `wiki/config.yaml` og `wiki/agents.yaml`. Mill-setup faar en ny migrasjonsfase som kjorer automatisk ved re-run:

**Config-migrering:**
1. Sjekker om `wiki/config.yaml` finnes
2. Kopierer innholdet til `mill-config.yaml` i repo-rota (kun hvis `mill-config.yaml` ikke allerede finnes)
3. Stager `mill-config.yaml` til main-branch (operatør committer manuelt — mill-setup driver ikke main-branch-commits)
4. Sletter `wiki/config.yaml` fra wiki og pusher

**Agents-migrering:**
1. Sjekker om `wiki/agents.yaml` finnes
2. Differ mot pluginens `${CLAUDE_PLUGIN_ROOT}/templates/mill-agents.yaml`
3. Hvis identisk → bare slett wiki-fila
4. Hvis forskjellig → dump diff til log, og spør operatør (eller la fila stå urørt i denne kjøringa, med stderr-warning som forklarer at unikt innhold må kopieres manuelt til `.millhouse/agents.local.yaml` før migrering kan fullføres)
5. Etter operatør-bekreftelse: slett `wiki/agents.yaml` og push

Hele fasen er idempotent — re-run etter fullført migrering er trygt (detekterer at wiki-filene er borte og hopper over).

---

## Scope

- `_review_common.load_config()` — implementer 3-lags overlay-logikk + validering; les fra `mill-config.yaml` (repo-rot) i stedet for `wiki/config.yaml`
- `_reviewers.load()` / `load_agents()` — implementer 2-lags overlay; primærkilde er pluginens template, lokal override valgfri
- `millpy-spawn.py` — ingen endring (config er commited, arves via git-worktree)
- `mill-setup` skill — ny migrasjonsfase (config + agents med diff-håndtering)
- `plugins/mill/templates/wiki-config.yaml` → omdøpt til `mill-config.yaml` (template for repo-rot-fila)
- `plugins/mill/templates/wiki-agents.yaml` → omdøpt til `mill-agents.yaml` (template for plugin-eid agent-katalog)
- `wiki/config.yaml` → migreres til `mill-config.yaml`, slettes fra wiki
- `wiki/agents.yaml` → diff-sjekkes mot template, slettes fra wiki (med operatør-confirm hvis ikke-identisk)
- Alle `millpy-*.py` som sender `wiki_path` til `load_config()` → oppdateres til å lese fra repo-rot
- `_paths.py` — ny helper `resolve_mill_config_path(repo_root) -> repo_root / "mill-config.yaml"`; eksisterende `.millhouse/`-helpere uendret
- `autonomous_mode` — fjernes fra config-skjema, legg til `.millhouse/autonomous.flag`-logikk i mill-autofix
