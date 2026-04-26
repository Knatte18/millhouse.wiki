# Plan: mill v2 housekeeping: fix, cleanup, and convenience

```yaml
task: mill v2 housekeeping: fix, cleanup, and convenience
slug: mill-polish
approved: false
started: 20260426-052530
parent: main
root: ""
verify: null
```

## Batch Index

```yaml
batches:
  - name: doc-polish
    file: 01-doc-polish.md
    depends-on: []
    verify: null
  - name: helper-modules
    file: 02-helper-modules.md
    depends-on: []
    verify: python plugins/mill/unit_tests/run-all.py
  - name: spawn-core
    file: 03-spawn-core.md
    depends-on: [helper-modules]
    verify: python plugins/mill/unit_tests/run-all.py
  - name: mill-claim-multiselect
    file: 04-mill-claim-multiselect.md
    depends-on: [spawn-core]
    verify: python plugins/mill/unit_tests/run-all.py
  - name: merge-abandon-inplace
    file: 05-merge-abandon-inplace.md
    depends-on: [mill-claim-multiselect]
    verify: python plugins/mill/unit_tests/run-all.py
  - name: repo-shortname-vscode-title
    file: 06-repo-shortname-vscode-title.md
    depends-on: [helper-modules, mill-claim-multiselect]
    verify: python plugins/mill/unit_tests/run-all.py
  - name: mill-setup-phases
    file: 07-mill-setup-phases.md
    depends-on: []
    verify: python plugins/mill/unit_tests/run-all.py
  - name: v1-entrypoints
    file: 08-v1-entrypoints.md
    depends-on: [helper-modules, repo-shortname-vscode-title]
    verify: python plugins/mill/unit_tests/run-all.py
  - name: skill-redesigns
    file: 09-skill-redesigns.md
    depends-on: []
    verify: null
```

## Shared Decisions

### Decision: Plugin-root path resolution

- **Decision:** every NEW or MODIFIED SKILL.md path-snippet uses `${env:CLAUDE_PLUGIN_ROOT}` (PowerShell) or `$CLAUDE_PLUGIN_ROOT` (bash). Source-tree paths like `plugins/mill/scripts/...` are forbidden in user-facing instructions.
- **Rationale:** see CLAUDE.md "Plugin scripts reference `${CLAUDE_PLUGIN_ROOT}`, never the source repo." A2 codifies the rule for mill-setup specifically; this Decision propagates the rule to every batch that touches a SKILL.md.
- **Applies to:** all batches touching SKILL.md (01, 06, 07, 09)

### Decision: Wiki writes go through `_wiki.write_commit_push`

- **Decision:** every wiki edit — Home.md, `_Sidebar.md`, `config.yaml`, `active/<slug>/...` — must go through `_wiki.write_commit_push` (with `_wiki.acquire_lock` for shared files Home.md / `_Sidebar.md`). No raw `Edit` / `Write` against wiki paths inside Python helpers or scripts. Tests use in-memory wiki fixtures (`tempfile.TemporaryDirectory` + `git init`) where wiki interaction is exercised.
- **Rationale:** A4 codifies this in `mill:workflow`. Implementer guidance must follow.
- **Applies to:** all batches that touch the wiki at runtime (03, 04, 05, 06)

### Decision: Numbered text lists for any user choice

- **Decision:** any new or rewritten interactive prompt (CLI `input()` or skill-driven) presents options as numbered text per `mill:conversation`. Format: `1) Label — short description`. Recommended option appended with `(Recommended)`. Free-text input remains free-text (e.g. slug entry, summary text). Approve/reject sentinels stay typed words.
- **Rationale:** A9 codifies this for skills; A11 / A8 / B2 each spawn a numbered prompt.
- **Applies to:** all batches that ship interactive prompts (04, 09)

### Decision: Path resolution always via `_paths`

- **Decision:** scripts resolve `git_root` and `wiki_path` via `_paths.resolve_git_root()` / `_paths.resolve_wiki_path()`. Junctions (`.millhouse/wiki`, `.active`) are convenience-only and never referenced as authoritative paths in code.
- **Rationale:** CLAUDE.md "Path invariants".
- **Applies to:** all batches that resolve filesystem paths (02, 03, 04, 05, 06, 07, 08)

### Decision: Tests beside helpers; flat layout; in-memory fixtures

- **Decision:** every new helper / entrypoint that lives in `plugins/mill/scripts/` ships a matching `plugins/mill/unit_tests/test-<name>.py`. Fixtures use `tempfile.TemporaryDirectory` + `git init` for any git-touching code. No real LLM, no real network, no real wiki remote in unit tests. Integration tests under `plugins/mill/integration_tests/` may use real `git` and `.scratch/test-<id>/` for the wiki sibling.
- **Rationale:** matches CLAUDE.md repo-layout pointers.
- **Applies to:** all code-bearing batches (02, 03, 04, 05, 06, 07, 08)

### Decision: Slug-file convention is `active.slug.md` (canonical, no leading dot)

- **Decision:** every reader of the marker file uses `_active.read_slug` / `_active.read_all`. Tests fixture `active.slug.md` only. Legacy `.<slug>.slug.md` is never written by NEW code. The temporary `.millhouse/.mill-polish.slug.md` workaround in this clone is removed by the implementer of Card 5 (Batch 02) as part of A13.
- **Rationale:** A13. Two conventions today; collapse to one.
- **Applies to:** all batches reading the slug marker (02 primarily; 03, 04, 05 inherit)

### Decision: Bootstrap path for THIS task is in-place

- **Decision:** the worktree running this plan IS the hub on branch `small_enchancements`. mill-merge will see no `<container>/worktrees/mill-polish/`; mill-merge's in-place path (delivered in Batch 05) handles the merge. Implementer must NOT add cleanup steps that assume a separate worktree directory exists.
- **Rationale:** A12.
- **Applies to:** Batch 05 specifically (test setup); all batches indirectly (no-op for code work itself).

## All Files Touched

- `.gitignore`
- `<WIKI_PATH>/Home.md` (one-shot live edit; Card 1)
- `<WIKI_PATH>/config.yaml` (one-shot live edit; Card 18)
- `plugins/mill/scripts/_review_common.py`
- `plugins/mill/scripts/_spawn_core.py`
- `plugins/mill/scripts/_tasks_md.py`
- `plugins/mill/scripts/_vscode.py`
- `plugins/mill/scripts/mill-abandon.py`
- `plugins/mill/scripts/mill-claim.py`
- `plugins/mill/scripts/mill-color.py`
- `plugins/mill/scripts/mill-fetch-issues.py`
- `plugins/mill/scripts/mill-spawn.py`
- `plugins/mill/scripts/mill-terminal.py`
- `plugins/mill/scripts/mill-vscode.py`
- `plugins/mill/scripts/mill-worktree.py`
- `plugins/mill/skills/conversation/SKILL.md`
- `plugins/mill/skills/mill-ghissues-to-tasks/SKILL.md`
- `plugins/mill/skills/mill-groom/SKILL.md`
- `plugins/mill/skills/mill-merge/SKILL.md`
- `plugins/mill/skills/mill-plan/SKILL.md`
- `plugins/mill/skills/mill-setup/SKILL.md`
- `plugins/mill/skills/workflow/SKILL.md`
- `plugins/mill/templates/Home.md`
- `plugins/mill/templates/plan-batch.md`
- `plugins/mill/templates/shortcut-wrapper.py`
- `plugins/mill/templates/wiki-config.yaml`
- `plugins/mill/unit_tests/test-review-common.py`
- `plugins/mill/unit_tests/test-spawn-core.py`
- `plugins/mill/unit_tests/test-tasks-md.py`
- `plugins/mill/unit_tests/test-vscode.py`
- `plugins/mill/unit_tests/test-mill-claim.py`
- `plugins/mill/unit_tests/test-mill-spawn.py`
- `plugins/mill/unit_tests/test-inplace.py`
- `plugins/mill/unit_tests/test-cleanup.py`
- `plugins/mill/unit_tests/test-mill-merge-inplace.py`
- `plugins/mill/unit_tests/test-mill-abandon.py`
- `plugins/mill/unit_tests/test-mill-fetch-issues.py`
- `plugins/mill/unit_tests/test-mill-color.py`
- `plugins/mill/unit_tests/test-mill-terminal.py`
- `plugins/mill/unit_tests/test-mill-vscode.py`
- `plugins/mill/unit_tests/test-mill-worktree.py`
- `plugins/mill/unit_tests/test-gitignore-phase.py`
- `plugins/mill/unit_tests/test-shortcut-wrapper.py`
