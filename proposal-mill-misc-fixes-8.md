# Small infra fixes batch 8 — background

Runtime- og API-feil fra issues #295–#312, rapportert fra `Solgt/py`- og millhouse-kjøringer mai 2026. Ingen av rettelsene er avhengig av hverandre; batch kan løses i én pass.

---

## #295 — `_status`: mangler `read()`

**Problem:** `_status.py` eksponerer `update_field`, `append_phase`, `set_blocked` men ingen `read()`. Sessioner som trenger nåværende fase (f.eks. mill-plan's entry-branch) prøver `_status.read(status_path)` og treffer `AttributeError`. Workaround er inline YAML-parsing som burde vært i modulen.

**Fix:**
1. Legg til `read(status_path: Path) -> dict` i `_status.py`. Parser den fensede yaml-blokken og returnerer dict.
2. Legg til `signature: _status.read(status_path: Path) -> dict` inline i mill-plan's SKILL.md ved steget som leser `_mill/status.md`.

---

## #296 — `_paths.resolve_git_root`: tar ingen args men callere forventer optional start path

**Problem:** `_paths.resolve_git_root()` leser cwd og tar ingen argumenter. Callere skriver naturlig `resolve_git_root(some_path)` og treffer `TypeError: takes 0 positional arguments but 1 was given`.

**Fix:**
1. Legg til `start: Path | None = None` argument. Når `None`, bruk eksisterende cwd-adferd.
2. Legg til `signature:`-linjer i mill-plan og mill-start SKILL.md for `resolve_git_root` og `resolve_wiki_path`.

---

## #297 og #302 — `slug_from_branch`: crash + hard-fail på prefix-mismatch

**Problem (#297):** `_marker.slug_from_branch()` raises `MarkerError` ved prefix-mismatch; `millpy-review-discussion.py` og `millpy-review-plan.py` kaller dette ved oppstart og eksiterer 1 uten JSON. Brancher uten konfigurert prefix (f.eks. `avm-cuda-migration`) kan ikke reviewes.

**Problem (#302):** `slug_from_branch` hard-failer selv om branch-navnet (uten prefix) matcher en eksisterende slug i Home.md. mill-plan tolererer samme branch; mill-go gjør det ikke — inkonsistens.

**Fix:**
1. Ved prefix-mismatch: prøv rå branch-navn som slug-oppslag mot Home.md. Hvis hit — accept og warn, ikke halt.
2. Strukturert JSON-feil hvis prefix-mismatch IKKE kan resolves via Home.md, slik at orchestrator får en `verdict: ERROR` å håndtere i stedet for blank exit.

---

## #298 — mill-plan: ingen handler for review-subprocess som eksiterer uten JSON

**Problem:** Når `millpy-review-plan.py` feiler FØR den emitter JSON (f.eks. på grunn av #297), finner mill-plan's log-poll `[mill-bg] EXIT` men ingen JSON-summarylinje. Step 4.5 (ERROR-retry) krever et JSON-envelope — det eksisterer ikke. Ingen dokumentert code path; operatøren må manuelt skippe.

**Fix:** Review-scripts skal emitte minimal strukturert JSON ved startup-feil:

```json
{"type": "plan", "round": 1, "verdict": "ERROR", "blocking_count": 0,
 "reviews": [{"scope": "holistic", "verdict": "ERROR",
               "error": "slug resolution failed: ..."}]}
```

Alternativt: dokumenter eksplisitt exit-1-uten-JSON-handling i mill-plan SKILL.md step 4.5.

---

## #300 — mill-go: holistic review EXIT 1 + ingen JSON har ingen handling-branch

**Problem:** mill-go's per-batch implement-seksjon sier "Only treat exit 1 as unrecoverable when JSON line is absent". Holistic review-seksjonen mangler tilsvarende branch — sier bare "poll til EXIT, ekstraher JSON".

**Fix:** Legg til eksplisitt branch i holistic review-seksjonen av mill-go SKILL.md: "Hvis EXIT er non-zero og ingen JSON-summarylinje finnes — treat as pre-launch error: surface siste stderr-linje og halt."

---

## #301 — millpy-implement: push bruker stale branch fra status.md etter rename

**Problem:** `millpy-implement.py` leser branch-navn fra `status.md` (`_status.read_branch`) og pusher via `git push origin <branch>`. Hvis lokal branch ble omdøpt ETTER at status.md ble skrevet, feiler push med `error: src refspec <old-name> does not match any`.

Symptom: mill-go's log mangler JSON-summary (pre-launch-feil). Lokal repo har en dangling `mill-go: start batch`-commit med `state: running`.

**Fix:** Enten (a) les branch-navn fra `git branch --show-current` ved push-tid (status.md advisory-only), eller (b) verifiser at `status.md`-branch og `git branch --show-current` matcher FØR noen state-mutasjon og emit strukturert stuck-JSON ved mismatch.

---

## #303 — `_plan_validate`: mangler per-batch depends-on cross-check mot overview DAG

**Problem:** `plan-batch.md`-template har `depends-on: []` som default. mill-plan's SKILL sier ikke eksplisitt at per-batch `depends-on` MÅ matche overview DAG. `_plan_validate` sjekker `depends-on-unknown`, `parallel-modifies-overlap` etc., men ikke at per-batch header stemmer med overview for samme batch.

Planleggeren (Opus) lot batch 3 og 4 beholde `depends-on: []` mens overview-DAG korrekt hadde `depends-on: [1, 2]` og `[3]`. Validator fanga det ikke; plan-review LLM fanga det som NIT.

**Fix:** Legg til cross-check i `_plan_validate`: for hvert batch-N, verifiser at per-batch frontmatter `depends-on` matcher overview-DAG's `depends-on` for batch-N. Emit BLOCKING-funn ved mismatch.

---

## #304 — millpy-claim.py: extra slash i branch_name

**Problem:** `millpy-claim.py:212`:
```python
branch_name = f"{branch_prefix}/{slug}"
```
`millpy-spawn.py:156`:
```python
branch_name = f"{branch_prefix}{slug}"
```
`spawn.branch_prefix` er dokumentert til å inkludere separator (f.eks. `"hanf/"`). mill-spawn matcher kontrakten; mill-claim gjør ikke — produserer `hanf//hardware-assumptions-audit`.

**Fix:** Endre linje 212 til `f"{branch_prefix}{slug}"`.

---

## #305 — test-vscode-processes.py: posix_parser_basic feiler på Windows

**Problem:** Testen patcher `_vscode_processes.os.name` til `"posix"` og mocker subprocess-output til posix-stil. Forventer 2-element set; returnerer 0. `os.path`-atferd på Windows avviker selv med monkey-patched `os.name`.

**Fix:** Enten patch `os.path`-funksjonene i tillegg til `os.name`, eller kjør posix-stien i en separat branch som guards på `sys.platform` slik at testen skippes på Windows.

---

## #306 — millpy-review-discussion: skriver til git_root i stedet for hub_path

**Problem:** I subdirectory-hub-oppsett (hub er submappe under git_root, f.eks. `projects/piprocessing`) skriver `millpy-review-discussion.py` review-fil til `<git_root>/_mill/reviews/` i stedet for `<hub_path>/_mill/reviews/`. mill-start bruker `hub_path` konsistent; review-scriptet er inkonsistent.

**Fix:** Bruk `_paths.resolve_active_hub(...)` for å bestemme `reviews_dir`-base i `millpy-review-discussion.py`, identisk med mill-start's konvensjon.

---

## #307 — directory-source marketplace peker CLAUDE_PLUGIN_ROOT på dev-repo

**Problem:** Med `source: directory`-marketplace peker `CLAUDE_PLUGIN_ROOT` på dev-tree (`C:\Code\millhouse\wts\millhouse`) i stedet for installert cache (`~/.claude/plugins/cache/.../mill/2.0.0/`). SKILL.md-kommandoer og `.venv` kjører mot dev-tree, ikke releasen.

**Fix:** Undersøk `known_marketplaces.json`-entry for `millhouse` og `installLocation`-feltet. mill-setup eller update-plugins.ps1 må sette `installLocation` til cache-stien, ikke source-stien. Oppdater dokumentasjon om hva som er "authoritative" i directory-source-modus.

---

## #308 — review bulker inkluderer rå `.ipynb` med output-celler

**Problem:** `_review_common.py` `bulk_files` / `bulk_files_with_diff` leser rå `.ipynb` som UTF-8 tekst. Notebook-output (base64 images, DataFrame-renders) dominerer filen: `new_avm_train.ipynb` er 1.6 MB på disk, men bare 19 KB er kildekode. Plan-review prompt nådde 1.73 M chars (~433 k tokens) og ble avvist med API 413 "Prompt is too long".

**Fix:** Legg til `.ipynb`-aware reader i `_review_common.py` som bare inkluderer `cell.source` fra code/markdown-celler:

```python
def _read_for_bulk(p: Path) -> str:
    if p.suffix == ".ipynb":
        nb = json.loads(p.read_text(encoding="utf-8", errors="replace"))
        sources = [
            "".join(cell.get("source", []))
            for cell in nb.get("cells", [])
            if cell.get("cell_type") in ("code", "markdown")
        ]
        return "\n\n".join(sources)
    return p.read_text(encoding="utf-8", errors="replace")
```

Brukes av både `bulk_files` og `bulk_files_with_diff`.

---

## #309 — mill-start: GAPS_FOUND-grenen commiter ikke reviewfilene

**Problem:** Discussion Review steg 5 (GAPS_FOUND-branch) commiter bare `<discussion_path>`. Reviewfilen skrevet av `millpy-review-discussion` til `<reviews_dir>/<timestamp>-discussion-review-rN.md` forblir untracked. APPROVE-med-NOTE-grenen (steg 4b) commiter eksplisitt `<reviews_dir>/` — GAPS_FOUND-grenen bør gjøre det samme.

**Fix:** Endre git-add i GAPS_FOUND-grenen til `git -C <worktree> add <discussion_path> <reviews_dir>/`. Fil: `plugins/mill/skills/mill-start/SKILL.md`.

---

## #311 — mill-go SKILL.md: kontradiktorisk mill-receiving-review-instruksjon i Builder-flow

**Problem:** mill-go SKILL.md sier Builder skal laste `mill-receiving-review` "before reading any review file" (Execute steg 3 sub-steg 3, Holistic steg 5). Principles-seksjonen sier det motsatte: "Builder passes a pointer to the review file; implementer's warm session loads mill-receiving-review and applies findings." Builder leser aldri review-filer — bare JSON-envelope-verdict. Kontradiktorisk instruksjon fikk Builder til å laste skill unødvendig.

**Fix:** Fjern/omformuler load-instruksjonen i Builder-flow til: "the implementer you dispatch will load mill-receiving-review."

---

## #312 — mill-plan: bash cwd-mismatch feiler stille første millpy-bg-launch

**Problem:** I Windows VS Code-sesjon med session-cwd = task-worktree, kan den første Bash-terminalen ha PWD = main-worktree. `millpy-bg`'s inner script resolver git-root fra Bash PWD, leser branch `main`, sammenligner mot `branch_prefix: hanf/`, og eksiterer 1 uten JSON. Operatøren må prepende `cd <task-worktree> &&` og re-launche.

**Fix (to deler):**
1. Legg til prelude-steg i mill-plan SKILL.md: "Verifiser at `pwd` i Bash-terminalen matcher task-worktree FØR du launcher noen subprocess. Hvis ikke — kjør `cd <worktree>` først."
2. `millpy-bg.py`: ved startup, verifiser at cwd matcher slug's canonical worktree (via `_paths.resolve_active_worktree`). Emit tydelig feil med forslag ved mismatch.

---

## Scope-sammendrag

| # | Fil(er) |
|---|---|
| #295 | `_status.py`, mill-plan SKILL.md |
| #296 | `_paths.py`, mill-plan SKILL.md, mill-start SKILL.md |
| #297, #302 | `_marker.py` (`slug_from_branch`) |
| #298 | `millpy-review-plan.py` (+ `millpy-review-discussion.py`, `millpy-review-code.py`) |
| #300 | mill-go SKILL.md (holistic-seksjon) |
| #301 | `millpy-implement.py` |
| #303 | `_plan_validate.py` |
| #304 | `millpy-claim.py:212` |
| #305 | `plugins/mill/unit_tests/test-vscode-processes.py` |
| #306 | `millpy-review-discussion.py` |
| #307 | Undersøk `mill-setup` / update-plugins.ps1 / docs |
| #308 | `_review_common.py` |
| #309 | mill-start SKILL.md (GAPS_FOUND-branch) |
| #311 | mill-go SKILL.md (Builder-flow) |
| #312 | mill-plan SKILL.md (prelude), `millpy-bg.py` |
