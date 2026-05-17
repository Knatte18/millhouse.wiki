# Small infra fixes batch 8 — background

Diverse runtime- og API-bugs som ikke tilhører review-pipeline-fixes eller branch-slug-fixes. Inkluderer helper-API-shape, SKILL.md-feil, test-bug, marketplace-config, og merge-in conflict resolver.

---

## #295 — `_status`: mangler `read()`

**Problem:** `_status.py` eksponerer `update_field`, `append_phase`, `set_blocked` men ingen `read()`. Sessioner som trenger nåværende fase prøver `_status.read(status_path)` og treffer `AttributeError`. Workaround er inline YAML-parsing.

**Fix:**
1. Legg til `read(status_path: Path) -> dict` i `_status.py`. Parser fensed yaml-blokk og returnerer dict.
2. Legg til `signature: _status.read(status_path: Path) -> dict` inline i mill-plan's SKILL.md.

---

## #296 — `_paths.resolve_git_root`: tar ingen args men callere forventer optional start path

**Problem:** `_paths.resolve_git_root()` tar ingen argumenter. Callere skriver `resolve_git_root(some_path)` og treffer `TypeError: takes 0 positional arguments but 1 was given`.

**Fix:**
1. Legg til `start: Path | None = None` argument. Når `None`, bruk eksisterende cwd-adferd.
2. Legg til `signature:`-linjer i mill-plan og mill-start SKILL.md for `resolve_git_root` og `resolve_wiki_path`.

---

## #303 — `_plan_validate`: mangler per-batch depends-on cross-check mot overview DAG

**Problem:** `plan-batch.md`-template har `depends-on: []` som default. `_plan_validate` sjekker `depends-on-unknown` og `parallel-modifies-overlap`, men ikke at per-batch header matcher overview DAG for samme batch. Planner lot batch 3 og 4 beholde `depends-on: []` mens overview korrekt hadde `[1, 2]` og `[3]`. Validator fanga det ikke.

**Fix:** Legg til cross-check i `_plan_validate`: for hvert batch-N, verifiser at per-batch frontmatter `depends-on` matcher overview-DAG's `depends-on`. Emit BLOCKING-funn ved mismatch.

---

## #305 — test-vscode-processes.py: posix_parser_basic feiler på Windows

**Problem:** Testen patcher `_vscode_processes.os.name` til `"posix"` og mocker subprocess-output. Forventer 2-element set; returnerer 0. `os.path`-adferd på Windows avviker selv med monkey-patched `os.name`.

**Fix:** Patch `os.path`-funksjonene i tillegg til `os.name`, eller guard testen med `@unittest.skipIf(sys.platform == "win32", ...)` og flytt til CI-only.

---

## #307 — directory-source marketplace peker CLAUDE_PLUGIN_ROOT på dev-repo

**Problem:** Med `source: directory`-marketplace peker `CLAUDE_PLUGIN_ROOT` på dev-tree (`C:\Code\millhouse\wts\millhouse`) i stedet for installert cache (`~/.claude/plugins/cache/.../mill/2.0.0/`). SKILL.md-kommandoer og `.venv` kjører mot dev-tree.

**Fix:** Undersøk `known_marketplaces.json`-entry for `millhouse` og `installLocation`-feltet. mill-setup eller `update-plugins.ps1` må sette `installLocation` til cache-stien, ikke source-stien.

---

## #309 — mill-start: GAPS_FOUND-grenen commiter ikke reviewfilene

**Problem:** Discussion Review steg 5 (GAPS_FOUND-branch) commiter bare `<discussion_path>`. Reviewfilen til `<reviews_dir>/<timestamp>-discussion-review-rN.md` forblir untracked. APPROVE-med-NOTE-grenen (steg 4b) commiter `<reviews_dir>/` eksplisitt.

**Fix:** Endre git-add i GAPS_FOUND-grenen til `git -C <worktree> add <discussion_path> <reviews_dir>/`. Fil: `plugins/mill/skills/mill-start/SKILL.md`.

---

## #311 — mill-go SKILL.md: kontradiktorisk mill-receiving-review-instruksjon i Builder-flow

**Problem:** mill-go SKILL.md sier Builder skal laste `mill-receiving-review` "before reading any review file". Principles-seksjonen sier det motsatte: implementer laster skill, ikke Builder. Kontradiktorisk instruksjon fikk Builder til å laste skill unødvendig.

**Fix:** Fjern/omformuler load-instruksjonen i Builder-flow til: "the implementer you dispatch will load mill-receiving-review."

---

## #314 — millpy-merge-in-subagent: naive conflict resolver ignorerer task intent på modify/delete

**Problem:** Conflict-subagenten konsulterer ikke task intent (plan/discussion) ved modify/delete (DU) konflikter. Observert: tasken slettet eksplisitt `plugins/mill/templates/reviewers.yaml` som del av en planlagt migrasjon. Resolver så modifisert innhold på main-siden og re-introduserte filen — stillegående angret en planlagt sletting. Operatøren måtte manuelt `git rm -f`.

**Fix:** To alternativer: (a) inkluder relevante batch-plan-entries som nevner den slettede filen i subagent-promptet, slik at modellen kan gjenkjenne "dette delete var poenget med tasken"; (b) surface DU-konflikter til operatøren i stedet for å auto-resolve — de er sjeldne og load-bearing nok til at automatisering uten kontekst er farlig.

---

## #318 — `_setup.create_hub_links`: bruker cwd-basert git_root for config-oppslag

**Problem:** `_setup.create_hub_links(target_root, wiki_path, tokens)` kalte `_paths.resolve_git_root()` (cwd-basert) for å resolve hub_root for `_wiki.read_junctions`/`read_hardlinks`. Unit-tester med tempdir `target_root` leste caller's mill-config.yaml i stedet for fixture's. **Allerede fikset i config-move-to-hub squash** — filed for å dokumentere designprinsippen: en helper som tar path-argument skal IKKE konsultere cwd for config.

**Fix (allerede i main):** `_wiki.read_junctions`/`read_hardlinks` aksepterer nå optional `wiki_path`-argument; `create_hub_links` bruker `target_root` som `hub_root` og sender `wiki_path` gjennom.

---

## Scope

| # | Fil(er) |
|---|---|
| #295 | `_status.py`, mill-plan SKILL.md |
| #296 | `_paths.py`, mill-plan SKILL.md, mill-start SKILL.md |
| #303 | `_plan_validate.py` |
| #305 | `plugins/mill/unit_tests/test-vscode-processes.py` |
| #307 | Undersøk `mill-setup` / `update-plugins.ps1` / docs |
| #309 | mill-start SKILL.md (GAPS_FOUND-branch) |
| #311 | mill-go SKILL.md (Builder-flow) |
| #314 | `millpy-merge-in-subagent.py` (DU-konflikt-håndtering) |
| #318 | Allerede fikset — ingen ytterligere kode-endringer nødvendig |
