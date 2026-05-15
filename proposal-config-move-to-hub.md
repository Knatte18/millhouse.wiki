# Config out of wiki — background

## Rot-aarsak

Wiki er et eget git-repo som oppdateres kontinuerlig. To maskiner som kjorer parallelt kan begge skrive til wiki/config.yaml, noe som gir merge-konflikter. I tillegg har config.yaml endret syntax flere ganger, og eksisterende konfig-filer bryter stille naar plugin oppdateres.

---

## Beslutning: config ut av wiki, overlay-mønster

### 1. Config ut av wiki

`wiki/config.yaml` og `wiki/agents.yaml` flyttes ut. Wiki inneholder etter dette kun:
- `Home.md` (task-indeks)
- `proposal-*.md` (task-bakgrunn)

### 2. Overlay-mønster (tre lag)

I stedet for aa kopiere hele templaten og la brukeren redigere kopien, bruker `load_config()` tre lag:

```
1. Plugin-template  (${CLAUDE_PLUGIN_ROOT}/templates/mill-config.yaml)   — alle defaults
2. .millhouse/config.yaml                                                  — bruker-overrides (sparse, committed)
3. .millhouse/config.local.yaml                                            — per-maskin overrides (gitignored, som i dag)
```

Fordeler:
- Plugin-oppdatering legger til nye nøkler automatisk via templaten — bruker-configen trenger aldri touches for nye keys.
- Bruker-filen er minimal (kun det som avviker fra defaults).

### 3. Validering av ukjente nøkler

`load_config()` validerer bruker-overrides mot template-skjemaet og advarer (eller feiler) paa ukjente nøkler. Fanger opp stille syntaks-brudd som "du har `pipeline.implementer` men det heter naa `roles.implementer`".

### 4. `autonomous_mode` fjernes fra config

`pipeline.autonomous_mode` er ephemeral session-state, ikke konfigurasjon. Fjernes fra config.yaml. Erstattes med lokal fil `.millhouse/autonomous.flag` (gitignored, cleanup sletter den). All kode som leser `cfg["pipeline"]["autonomous_mode"]` oppdateres.

### 5. Mill-spawn kopierer config-snapshot

Mill-spawn kopierer `.millhouse/config.yaml` (og `.millhouse/agents.yaml`) fra hub til ny worktree. Worktreen jobber med sin lokale snapshot — uberort av endringer mens tasken kjorer.

---

## Scope

- `_review_common.load_config()` — implementer overlay-logikk + validering
- `_reviewers.load()` — les fra hub-path, ikke wiki-path
- `millpy-spawn.py` — kopier config-filer til ny worktree
- `mill-setup` skill — seed `.millhouse/config.yaml` fra template, ikke wiki/config.yaml
- `plugins/mill/templates/wiki-config.yaml` — omdøpt til `mill-config.yaml`
- `wiki/config.yaml` og `wiki/agents.yaml` — slettes fra wiki etter migrering
- Alle `millpy-*.py` som sender `wiki_path` til `load_config()` — oppdateres til hub-path
- `autonomous_mode`: fjernes fra config, legg til `.millhouse/autonomous.flag`-logikk i mill-autofix

## Apen sprorsmal

- Skal `.millhouse/config.yaml` vaere committed til main-branch?
  Ja — deles mellom maskiner via `git pull`, versjonert med koden.
  `.millhouse/config.local.yaml` forblir gitignored per-maskin (som i dag).
