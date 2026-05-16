# Config out of wiki — background

## Rot-aarsak

Wiki er et eget git-repo som oppdateres kontinuerlig. To maskiner som kjorer parallelt kan begge skrive til wiki/config.yaml, noe som gir merge-konflikter. I tillegg har config.yaml endret syntax flere ganger, og eksisterende konfig-filer bryter stille naar plugin oppdateres.

---

## Beslutning: config ut av wiki, overlay-mønster

### 1. Config ut av wiki

`wiki/config.yaml` og `wiki/agents.yaml` flyttes ut. Wiki inneholder etter dette kun:
- `Home.md` (task-indeks)
- `proposal-*.md` (task-bakgrunn)

### 2. To kataloger: `mill/` (tracked) og `.millhouse/` (local)

Delt config og lokal state separeres i to ulike kataloger for å unngå gitignore-carve-outs:

```
<repo>/
  mill/                          ← tracked (committed til main-branch)
    config.yaml                  ← delt, sparse (kun overrides av template)
    agents.yaml                  ← delt
  .millhouse/                    ← gitignored (uendret semantikk)
    config.local.yaml            ← per-maskin overrides
    millpy-*.ps1                 ← genererte PS-wrappere fra mill-setup
    autonomous.flag              ← ephemeral session-state (se §5)
```

Dot-prefiks signaliserer "lokalt verktøystate" konsistent med `.cache/`, `.idea/`, `.vscode/`-konvensjonen. Ingen carve-outs i `.gitignore`. `**/.millhouse/` står som i dag.

`mill/` er den eneste menneskeredigerte delte mappa i repoet — operator finner den naturlig på linje med `docs/`, `config/`, `plugins/`.

### 3. Overlay-mønster (tre lag)

`load_config()` bruker tre lag i prioritetsrekkefølge (sist vinner):

```
1. Plugin-template  (${CLAUDE_PLUGIN_ROOT}/templates/mill-config.yaml)   — alle defaults
2. mill/config.yaml                                                       — repo-overrides (sparse, committed)
3. .millhouse/config.local.yaml                                           — per-maskin overrides (gitignored)
```

Fordeler:
- Plugin-oppdatering legger til nye nøkler automatisk via templaten — `mill/config.yaml` trenger aldri touches for nye keys.
- `mill/config.yaml` er minimal (kun det som avviker fra defaults).

### 4. Validering av ukjente nøkler

`load_config()` validerer overrides mot template-skjemaet og advarer (eller feiler) paa ukjente nøkler. Fanger opp stille syntaks-brudd som "du har `pipeline.implementer` men det heter naa `roles.implementer`".

### 5. `autonomous_mode` fjernes fra config

`pipeline.autonomous_mode` er ephemeral session-state, ikke konfigurasjon. Fjernes fra config.yaml. Erstattes med lokal fil `.millhouse/autonomous.flag` (gitignored, cleanup sletter den). All kode som leser `cfg["pipeline"]["autonomous_mode"]` oppdateres.

### 6. Mill-spawn kopierer config-snapshot

Mill-spawn kopierer `mill/config.yaml` og `mill/agents.yaml` fra hub til ny worktree. Worktreen jobber med sin lokale snapshot — uberort av endringer mens tasken kjorer. (Strengt tatt unødvendig hvis worktreen er en ekte git-worktree med egen branch, men sikrer at parallelle tasks ikke ser hverandres uncommittede config-edits.)

---

### 7. Mill-setup migrerer eksisterende hubs

Eksisterende hubs har `wiki/config.yaml` og `wiki/agents.yaml`. Mill-setup faar en ny migrasjonsfase som kjorer automatisk ved re-run:

1. Sjekker om `wiki/config.yaml` finnes
2. Oppretter `mill/`-katalogen hvis den mangler
3. Kopierer innholdet til `mill/config.yaml` (kun hvis `mill/config.yaml` ikke allerede finnes)
4. Gjor tilsvarende for `wiki/agents.yaml` → `mill/agents.yaml`
5. Sletter `wiki/config.yaml` og `wiki/agents.yaml` fra wiki og pusher
6. Stager `mill/config.yaml` og `mill/agents.yaml` til main-branch (operator committer manuelt — mill-setup driver ikke main-branch-commits)
7. Logger hva som ble gjort

Fasen er idempotent — re-run etter fullfort migrering er trygt (detekterer at wiki-filene er borte og hopper over).

---

## Scope

- `_review_common.load_config()` — implementer overlay-logikk + validering
- `_reviewers.load()` — les fra `mill/`-path, ikke wiki-path
- `millpy-spawn.py` — kopier `mill/config.yaml` + `mill/agents.yaml` til ny worktree ved spawn
- `mill-setup` skill — ny migrasjonsfase + seed `mill/config.yaml` fra template (ikke wiki)
- `plugins/mill/templates/wiki-config.yaml` — omdøpt til `mill-config.yaml`
- `wiki/config.yaml` og `wiki/agents.yaml` — migreres til `mill/` og slettes fra wiki av mill-setup
- Alle `millpy-*.py` som sender `wiki_path` til `load_config()` — oppdateres til `mill/`-path
- `_paths.py` — ny helper `resolve_shared_config_dir(repo_root) -> repo_root / "mill"`; eksisterende `.millhouse/`-helpere uendret
- `autonomous_mode`: fjernes fra config, legg til `.millhouse/autonomous.flag`-logikk i mill-autofix
