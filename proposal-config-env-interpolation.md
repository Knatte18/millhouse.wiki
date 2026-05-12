# Config refactor: roles.yaml split + env interpolation — background

## Why

`config.yaml` blander infrastruktur-settings (timeouts, pipeline, paths, wiki:, verify:)
med reviewer-roles (hvilken modell for hvilken rolle). Roller endres per maskin og per
worktree; infrastruktur-settings er sjelden rørt. Å blande dem i én fil gir tunge
templates og gjør per-worktree reviewer-overrides uklare.

## Target design

**To separate config-filer med ulikt scope:**

```
wiki/config.yaml           ← infrastruktur-settings (delte, git-tracked i wiki)
wiki/roles.yaml            ← reviewer-role defaults (delte, git-tracked i wiki)
                              bruker ${VAR:-default} for machine-overridable keys
.millhouse/config.local.yaml  ← per-worktree infra-overrides (gitignorert)
                                 kun hub_relative_path, wiki:, verify:
.millhouse/roles.local.yaml         ← per-worktree role-overrides (gitignorert)
                                 identisk format som wiki/roles.yaml
```

**Machine-level overrides:** env var i `.bashrc`/`.profile` → wiki/roles.yaml
bruker `${VAR:-default}` på aktuelle keys. Ingen `~/.millhouse/roles.local.yaml` nødvendig.

Eksempel i `wiki/roles.yaml`:

```yaml
roles:
  code-review:
    holistic:
      reviewer: ${MILL_CODE_REVIEWER:-sonnetmedium}
      rounds: 3
```

Cluster-maskin setter `export MILL_CODE_REVIEWER=g25flash_cluster` i `.bashrc`.
Alle andre maskiner får defaulten. Per-worktree: legg inn ønsket reviewer i
`.millhouse/roles.local.yaml` — ingen env var nødvendig.

## Merge-rekkefølge

```
wiki/config.yaml  →  .millhouse/config.local.yaml   (config-stack, 2 lag)
wiki/roles.yaml   →  .millhouse/roles.local.yaml           (roles-stack, 2 lag)
```

Env-interpolasjon kjøres etter merge av roles-stacken.

## Hva som må gjøres

1. **Splitt `wiki/config.yaml`** — flytt `roles:` blokken til ny `wiki/roles.yaml`.
2. **`_config.py`:** last roles separat (`_roles.load_config()`?) — merge
   `wiki/roles.yaml` + `.millhouse/roles.local.yaml`, kjør env-interpolasjon, slå sammen
   med config-resultatet.
3. **Ny mal `plugins/mill/templates/roles.yaml`** — brukes for både `wiki/roles.yaml`
   og `.millhouse/roles.local.yaml` (identisk format).
4. **Slanke `plugins/mill/templates/config.local.yaml`** til kun `hub_relative_path`,
   `wiki:`, og `verify.skip_known_broken`.
5. **Fjern `_machine.py`** og machine-layer fra `_config.py`.
6. **Fjern `plugins/mill/templates/config.machine.yaml`.**
7. **Oppdater `test-machine.py`** → env-interpolasjonstester i `test-config.py`.
8. **Oppdater mill-setup** til å slutte å probe `~/.millhouse/config.machine.yaml`
   (Phase 4.95), og opprette `.millhouse/roles.local.yaml` (tomt, med kommentert mal) ved
   spawn/setup.

## Strand B — reviewers.yaml inheritance (uendret)

Refactor `wiki/reviewers.yaml` so entries can declare `extends: <other-entry>` and
inherit provider/model/effort/tooluse fields. Parser changes in `_reviewers.py` with
cycle detection. Defer until variant count grows past ~10 entries.

## Open questions

- Skal `_config.py` og `_roles.py` være separate moduler, eller håndterer `_config.py`
  begge stack-ene?
- Env-interpolasjon: kun i roles-stacken, eller også i config-stacken (f.eks. for
  timeouts)?
