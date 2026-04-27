# Plan: (bug 1) Worktree context-fixes: parent.txt fallback + path resolution

```yaml
task: "(bug 1) Worktree context-fixes: parent.txt fallback + path resolution"
slug: mill-merge-parent-fallback
approved: false
started: 20260427-180037
parent: main
root: ""
verify: null
```

## Batch Index

_The fenced yaml block below is the authoritative DAG mill-go reads to schedule batches. Every batch lives at `NN-<batch-slug>.md` in this directory and is mirrored as one entry here._

```yaml
batches:
  - name: parent-storage-collapse
    file: 01-parent-storage-collapse.md
    depends-on: []
    verify: python plugins/mill/unit_tests/test-mill-worktree.py && python plugins/mill/unit_tests/test-cleanup.py
  - name: status-md-self-describing
    file: 02-status-md-self-describing.md
    depends-on: []
    verify: python plugins/mill/unit_tests/run-all.py
```

## Shared Decisions

### Decision: no-defensive-validation

- **Decision:** Read accessors handle exactly two shapes: file present with the field (return value), or file present without the field (fall back). No empty-value / multi-line / quoting / whitespace salvage logic. The renderer (`_status.render_initial`) is the only writer; if it produces invalid output, fix the renderer, not the readers.
- **Rationale:** Project convention (CLAUDE.md "Don't add error handling for scenarios that can't happen"); the user explicitly reinforced it during discussion. Defensive code in readers only masks writer bugs.
- **Applies to:** all batches

### Decision: read-with-fallback-on-old-status-md

- **Decision:** `_status.read_branch` falls back to `f"{cfg['spawn']['branch_prefix']}/{slug}"` (or bare `slug` when prefix is empty — matching the formula at `mill-spawn.py:152` and `mill-claim.py:210`) when `branch:` is absent, and emits a one-line `[_status] warning: deriving branch from cfg.spawn.branch_prefix for slug=<slug>` to stderr each call. `_status.read_slug` falls back to `status_path.parent.name` when `slug:` is absent (silent — fully redundant info).
- **Rationale:** In-flight `status.md` files predate the new fields and must keep working without abandon-and-respawn. Manual back-fill of this very task's status.md before merge is the only fix-up needed; future tasks get the fields automatically via `mill-spawn` / `mill-claim`. No automated migration script.
- **Applies to:** status-md-self-describing

### Decision: comment-discipline

- **Decision:** No "added for the parent.txt fix" / "supports cross-developer mill-resume" comments anywhere. No what-comments on the new template rows or on `read_slug` / `read_branch` (the names self-describe).
- **Rationale:** CLAUDE.md "Default to writing no comments." Field names + module docstring are sufficient.
- **Applies to:** all batches

### Decision: tdd-where-the-test-shape-is-clear

- **Decision:** New unit tests for `read_slug`, `read_branch`, and `render_initial`'s new fields are written first; the implementation makes them green. Mechanical caller updates (adding `slug=`, `branch=` keyword args to existing call sites) are batched together and run against `run-all.py` at batch verify.
- **Rationale:** TDD gives free coverage of the new helpers' contract (including the stderr warning in `read_branch`). Mechanical edits don't benefit from per-card test ceremony.
- **Applies to:** status-md-self-describing

## All Files Touched

- `plugins/mill/integration_tests/test-abandon.py`
- `plugins/mill/integration_tests/test-inspect.py`
- `plugins/mill/integration_tests/test-status.py`
- `plugins/mill/scripts/_spawn_core.py`
- `plugins/mill/scripts/_status.py`
- `plugins/mill/scripts/mill-claim.py`
- `plugins/mill/scripts/mill-cleanup.py`
- `plugins/mill/scripts/mill-spawn.py`
- `plugins/mill/scripts/mill-worktree.py`
- `plugins/mill/skills/mill-merge/SKILL.md`
- `plugins/mill/templates/status-discussing.md`
- `plugins/mill/unit_tests/test-abandon.py`
- `plugins/mill/unit_tests/test-cleanup.py`
- `plugins/mill/unit_tests/test-mill-claim.py`
- `plugins/mill/unit_tests/test-mill-spawn.py`
- `plugins/mill/unit_tests/test-mill-worktree.py`
- `plugins/mill/unit_tests/test-spawn-core.py`
- `plugins/mill/unit_tests/test-status.py`
