# Plan: 2 — par-A — Audit & extend worktree-context fix to all _sibling.resolve_path callers

```yaml
task: 2 — par-A — Audit & extend worktree-context fix to all _sibling.resolve_path callers
slug: worktree-sibling-audit
approved: false
started: 20260428-085343
parent: main
root: ""
verify: null
```

## Batch Index

```yaml
batches:
  - name: walk-up-helpers
    file: 01-walk-up-helpers.md
    depends-on: []
    verify: python plugins/mill/unit_tests/run-all.py
  - name: integration-regression-test
    file: 02-integration-regression-test.md
    depends-on: [walk-up-helpers]
    verify: python plugins/mill/integration_tests/test-worktree-sibling-resolution.py
```

## Shared Decisions

### Decision: walk-up-mechanism-via-git-common-dir

- **Decision:** The walk-up from any worktree's `git_root` to the main worktree's root is implemented as `git rev-parse --git-common-dir` followed by `.parent` resolution. Relative output (`.git`) → resolve against `git_root` then `.parent`; absolute output → already correct, then `.parent`.
- **Rationale:** Verified semantics against this repo: from main worktree the command emits `.git` (relative); from a child worktree it emits the absolute path to the main worktree's `.git`. Both cases collapse to "main worktree root" after `.parent`. Documented in [discussion.md](../discussion.md#walk-up-implementation).
- **Applies to:** all batches.

### Decision: walk-up-applied-at-wrapper-layer

- **Decision:** The walk-up logic lives in `_paths.py` (mill) and `resolve.py` (codeguide), invoked from the wrappers (`resolve_wiki_path`, `resolve_worktrees_dir`, `_sibling_anchor_default`) **unconditionally at the top of the wrapper, before any branching**. Both the config-override branch and the sibling-default branch use the walked-up root as their anchor. `_sibling.py` (mill + codeguide identical-twin) is **not modified** — its public `resolve_path(role, repo_root) -> Path` remains a pure transform.
- **Rationale:** Keeps the identical-twin contract on `_sibling.py` trivial to enforce; concentrates the new behaviour in the wrapper layer where call sites already exist; one change covers all 13+ `resolve_wiki_path` and 6 `resolve_worktrees_dir` call sites without per-site edits.
- **Applies to:** all batches.

### Decision: codeguide-no-unit-tests

- **Decision:** The `codeguide` plugin has no unit-test scaffold (no `plugins/codeguide/unit_tests/` directory) and is intentionally NOT getting one in this task. Codeguide regression coverage is provided exclusively by the new mill integration test, which exercises `codeguide.resolve._sibling_anchor_default` against a real `git worktree` fixture.
- **Rationale:** Establishing a codeguide unit-test scaffold is out of scope. The integration test (real `git worktree`) already exercises the codeguide walk-up against the same bug class.
- **Applies to:** all batches.

### Decision: existing-tests-mock-the-walk-up

- **Decision:** Every existing `test-paths.py` test that calls `resolve_wiki_path(...)` or `resolve_worktrees_dir(...)` MUST be updated in the same batch as the production change (Batch 01) to patch `_paths.resolve_main_worktree_root` so the test stays pure and does not invoke a real `git` subprocess. The mock returns the input `git_root` so existing assertions still hold.
- **Rationale:** The wrapper now invokes `git rev-parse --git-common-dir` unconditionally. Existing tempfile-only fixtures (`tempfile.TemporaryDirectory()` + `mkdir`) are not real git repos, so the subprocess returns `returncode=1` and the wrapper raises `SystemExit`. Patching the walk-up at the test boundary keeps the unit suite fast and pure. New tests for `resolve_main_worktree_root` itself mock one level deeper (`_subprocess_util.run`).
- **Applies to:** Batch 01.

### Decision: tdd-only-for-the-walk-up-helper

- **Decision:** Test-first development (TDD) is required only for `_paths.resolve_main_worktree_root` (Card 1). Wrapper changes (Cards 2–4) are test-after; the integration test in Batch 02 is the durable cross-resolver regression guard.
- **Rationale:** The helper is a pure subprocess-driven function with deterministic outputs given mocked input — TDD-natural. Wrapper composition is simple delegation; writing tests first there yields little additional safety beyond what the integration test already provides.
- **Applies to:** all batches.

### Decision: error-handling-fail-loud

- **Decision:** `resolve_main_worktree_root` (mill) and `_resolve_main_worktree_root` (codeguide) raise `SystemExit` with a user-facing message including the failing `git_root` and the captured `stderr`. They do NOT return `None` or fall back to the input `git_root` on failure.
- **Rationale:** Silent fallback would silently restore the bug class. Real-world failures (e.g. `git_root` is not actually inside any git repo) are operator errors that deserve a hard stop. Matches the existing posture of `resolve_git_root()` in `_paths.py`.
- **Applies to:** all batches.

### Decision: identical-twin-sibling-untouched

- **Decision:** `plugins/mill/scripts/_sibling.py` and `plugins/codeguide/scripts/_sibling.py` are NOT edited in this task. Their byte-for-byte twin invariant is preserved.
- **Rationale:** The walk-up belongs at the wrapper layer (see `walk-up-applied-at-wrapper-layer`); pushing it into `_sibling.resolve_path` would couple the pure transform to subprocess invocation and break the twin-maintainability rule.
- **Applies to:** all batches.

## All Files Touched

- `plugins/codeguide/scripts/resolve.py`
- `plugins/mill/integration_tests/test-worktree-sibling-resolution.py`
- `plugins/mill/scripts/_paths.py`
- `plugins/mill/unit_tests/test-paths.py`
