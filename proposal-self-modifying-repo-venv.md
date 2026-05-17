# mill-go: self-modifying repo + absent worktree venv silently uses stale scripts — background

> **Avhengighet:** Berører mill-go SKILL.md (Step 0). Ingen konflikter med andre Layer A-tasks.

## Hva skjedde (to instanser)

### Instans 1 — `implementer-model-config` (#299)

Tasken omdøpte `reviewers.yaml` → `agents.yaml` i `_reviewers.py`. Task-worktree hadde ingen `.venv`. mill-go's Step 0 self-modifying-repo check logget:

```
SKIP: self-modifying repo but worktree venv absent -- using cache
```

Den cachedé `_reviewers.py` lette fortsatt etter `reviewers.yaml`. Holistic review-CLI eksiterte 1 med ingen JSON og feil:

```
Missing registry at C:\Code\millhouse\wiki\reviewers.yaml
```

Wiki hadde bare `agents.yaml`. Operatøren måtte manuelt kjøre `uv sync --project plugins/mill` i task-worktree, oppdatere PLUGIN_ROOT/MILL_PYTHON til worktree-stier, og retry.

### Instans 2 — `config-env-interpolation` (#313)

Implementer la til `extends:`-resolusjon til `_reviewers.py` OG rewrote `wiki/agents.yaml` til å bruke `extends:`-syntaksen i samme branch. mill-go spawnet `millpy-review-code.py` fra PARENT worktrees PLUGIN_ROOT (fordi task-worktree venv manglet). Den gamle `_reviewers.py` (uten `extends:`-resolusjon) så `agents.yaml`-entries med bare `extends:` og ingen `type:`, og failet med:

```
Reviewer 'sonnethigh': unknown type None
```

Exit 1, ingen JSON-envelope, bare stderr. Ny `uv sync` manuelt påkrevd.

## Rotårsak

mill-go's Step 0 SKIP-branch skriver ut en hint og **fortsetter med stale kode**. Dette er verst mulig outcome: ingen feil, men feil kode kjører. Feilen vises bare indirekte gjennom at holistic review eksiterer 1 uten JSON, noe som igjen ikke har en eksplisitt håndteringsgren i mill-go (se issue #300 — dekkes av `mill-misc-fixes-8`).

## Løsning

mill-go Step 0's SKIP-branch skal auto-kjøre `uv sync --project plugins/mill` i task-worktree når venv-mappen finnes (`plugins/mill/.venv`) men er tom/mangler Python-binary. Dette er idempotent og tar typisk 5–15 sek. Etter sync oppdateres MILL_PYTHON til task-worktree venv.

```bash
# Step 0 SKIP-branch i mill-go: i stedet for:
echo "SKIP: self-modifying repo but worktree venv absent -- using cache. Run 'uv sync ...' to enable."

# ... kjør:
uv sync --project plugins/mill  # fra task-worktree root
MILL_PYTHON="${WORKTREE}/plugins/mill/.venv/Scripts/python.exe"
```

Alternativet (mill-spawn pre-creates venv) er dyrere og krever at spawn vet om tasken vil editere plugin-scripts. Auto-sync i mill-go er bedre: den er Just-In-Time og betaler kun kostnaden når det er aktuelt.

## Scope

- `plugins/mill/skills/mill-go/SKILL.md` — Step 0 SKIP-branch: erstatt hint-print med `uv sync` + oppdater MILL_PYTHON
- Mulig: `plugins/mill/scripts/_worktree.py` eller ny helper for "ensure worktree venv exists" hvis logikken er kompleks nok å isolere

## Out of scope

- Endringer i `millpy-spawn.py` (pre-create-venv alternativ)
- Endringer i `millpy-review-code.py` for worktree-local plugin detection
- Optimering av sync-tid (uv er allerede rask nok)
