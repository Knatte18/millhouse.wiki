# Batch: status-md-self-describing

```yaml
task: "(bug 1) Worktree context-fixes: parent.txt fallback + path resolution"
batch: status-md-self-describing
cards: 6
verify: python plugins/mill/unit_tests/run-all.py
depends-on: []
```

## Batch Scope

Make `wiki/active/<slug>/status.md` self-describing: it gains a `slug:` row (today implicit in the directory name) and a `branch:` row (today derivable only via per-developer `cfg.spawn.branch_prefix`, which silently fails cross-developer). `mill-spawn` and `mill-claim` populate both at task-creation time; `_status` exposes new accessors with read-with-fallback semantics for old in-flight `status.md` files.

The signature change to `_status.render_initial` (two new required params: `slug`, `branch`) propagates through `_spawn_core.write_initial_status` and into every existing call site — both production scripts (`mill-spawn.py`, `mill-claim.py`) and every `unit_tests/` and `integration_tests/` file that ever called `render_initial(...)` or `write_initial_status(...)`. The mocked-call assertions in `test-mill-spawn.py` and `test-mill-claim.py` get a parallel `branch` assertion alongside their existing `slug` and `parent_branch` checks.

The batch is independent of `parent-storage-collapse` (no DAG dependency). Verify runs the full unit-test suite via `run-all.py` because the signature change touches enough files that any single targeted verify would be incomplete.

## Cards

### Card 5: status-discussing.md template — add slug + branch tokens

- **Reads:**
  - `plugins/mill/templates/status-discussing.md`
  - `plugins/mill/scripts/_status.py`
- **Modifies:**
  - `plugins/mill/templates/status-discussing.md`
- **Creates:** none
- **Requirements:** Add `slug: <SLUG>` and `branch: <BRANCH>` rows to the top fenced-yaml block. The new field order in the block is: `phase, slug, branch, parent, task, task_description` — slug/branch/parent grouped together for readability; the multi-line `task_description: |` block stays last. Also append `<SLUG>`, `<BRANCH>` to the comment header's `Tokens:` line (the comment is stripped by `_strip_leading_comment` at render time but must list every token the renderer expects).
- **Commit:** `feat(templates): status-discussing.md gains slug + branch rows`

### Card 6: _status.py — render_initial signature + read_slug + read_branch + Public API docstring

- **Reads:**
  - `plugins/mill/scripts/_status.py`
  - `plugins/mill/templates/status-discussing.md`
  - `plugins/mill/scripts/_config.py`
  - `plugins/mill/unit_tests/test-status.py`
- **Modifies:**
  - `plugins/mill/scripts/_status.py`
- **Creates:** none
- **Requirements:** Three changes in `_status.py`:
  1. **`render_initial` signature.** Add `slug: str` and `branch: str` keyword params (both required, no defaults). The token map gets `"SLUG": slug` and `"BRANCH": branch` alongside the existing four. The unresolved-token check at the end of the function still applies — a missing `<SLUG>` token in the template (or any other) keeps raising `KeyError` exactly as today.
  2. **New `read_slug(status_path: Path) -> str`.** Returns the `slug:` value from the top fenced-yaml block when present; falls back to `status_path.parent.name` when absent. Reuse `read_full(status_path)` to parse the yaml block (same pattern as `read_parent_branch`). No stderr warning on the fallback — the slug is fully derivable from the path, so the fallback is silent.
  3. **New `read_branch(status_path: Path, *, cfg: dict, slug: str) -> str`.** Returns the `branch:` value when present; falls back to `f"{cfg['spawn']['branch_prefix']}/{slug}"` when the prefix is non-empty, or bare `slug` when the prefix is empty (matches the formula at `mill-spawn.py:152` and `mill-claim.py:210`). On the fallback path, emit a one-line warning to stderr: `[_status] warning: deriving branch from cfg.spawn.branch_prefix for slug=<slug>`. Re-emit the warning on every call (no per-process deduplication — keeps the helper stateless and testable; the warning only fires for old in-flight tasks anyway).
  4. **Public API docstring.** Update the module-level `Public API:` block in the docstring to list `read_slug` and `read_branch` alongside the existing entries. Maintain the same one-line-per-symbol format used today.
  No malformed-input handling on either accessor: if `read_full` returns a dict and the key is present as a string, return it; if absent, fall back; nothing else. Do **not** strip whitespace, validate the branch exists in git, or guard against multi-line values — the renderer is the only writer and it produces well-formed output. The new functions go alongside `read_parent_branch` (after it) so related accessors cluster together.
- **Commit:** `feat(_status): render_initial gains slug+branch; new read_slug+read_branch accessors`

### Card 7: _spawn_core.write_initial_status — propagate branch param

- **Reads:**
  - `plugins/mill/scripts/_spawn_core.py`
  - `plugins/mill/scripts/_status.py`
- **Modifies:**
  - `plugins/mill/scripts/_spawn_core.py`
- **Creates:** none
- **Requirements:** Add a `branch: str` keyword param to `write_initial_status` (slug is already accepted). Pass both `slug=slug` and `branch=branch` through to the `_status.render_initial(...)` call inside the function body. Update the function's docstring Args block to describe the new `branch` param ("the task branch the worktree is on; recorded so the wiki state is self-describing without inferring from per-developer cfg.branch_prefix"). Also update the module-level `Public API:` line for `write_initial_status` (line 48) to reflect the new signature `write_initial_status(wiki_path, slug, title, ts, parent_branch, branch) -> Path`.
- **Commit:** `refactor(_spawn_core): write_initial_status accepts branch and forwards to render_initial`

### Card 8: mill-spawn + mill-claim production callers — pass branch_name

- **Reads:**
  - `plugins/mill/scripts/mill-spawn.py`
  - `plugins/mill/scripts/mill-claim.py`
  - `plugins/mill/scripts/_spawn_core.py`
- **Modifies:**
  - `plugins/mill/scripts/mill-spawn.py`
  - `plugins/mill/scripts/mill-claim.py`
- **Creates:** none
- **Requirements:** In both scripts, the `branch_name` variable is already computed earlier in the function (mill-spawn around line 152, mill-claim around line 210). Pass it as `branch=branch_name` to the `write_initial_status(...)` call. No other changes — the existing `slug=`, `title=`, `ts=`, `parent_branch=` keyword arguments are preserved.
- **Commit:** `feat(mill-spawn,mill-claim): pass branch_name into status.md writer`

### Card 9: New unit tests in test-status.py — read_slug, read_branch, render_initial new fields

- **Reads:**
  - `plugins/mill/unit_tests/test-status.py`
  - `plugins/mill/scripts/_status.py`
- **Modifies:**
  - `plugins/mill/unit_tests/test-status.py`
- **Creates:** none
- **Requirements:** Add three new test sections, each with `tempfile.TemporaryDirectory()` fixtures and `PASS:` lines following the existing file's pattern. The tests go inside the existing `def main() -> int:` body, after the `read_full` cases and before the final "All _status unit tests passed." print.
  1. **`render_initial` new fields.** Render with `slug="my-slug"`, `branch="hanf/my-slug"` (plus the existing required args). Assert the rendered text contains `slug: my-slug` and `branch: hanf/my-slug` rows. Assert `<SLUG>` and `<BRANCH>` tokens are absent from the output. Two `PASS:` lines (one per assertion bucket) or one combined.
  2. **`read_slug`.** Two cases. Case A: file contains `slug: foo` in the yaml block — `read_slug(sp)` returns `"foo"`. Case B: file omits the slug row — write a minimal status.md without `slug:` at `<tmp>/some-name/status.md`, call `read_slug(sp)`, assert it returns `"some-name"` (the parent dir name fallback). Assert no stderr is emitted on the fallback path (capture via `contextlib.redirect_stderr(io.StringIO())` and assert empty).
  3. **`read_branch`.** Three cases.
     - Case A: file contains `branch: hanf/foo` — `read_branch(sp, cfg={"spawn":{"branch_prefix":"hanf"}}, slug="foo")` returns `"hanf/foo"`. No stderr warning.
     - Case B: file omits `branch:` row — same call returns `"hanf/foo"` (derived). Capture stderr and assert it contains `[_status] warning` and `slug=foo`.
     - Case C: empty branch_prefix — file omits `branch:`, cfg is `{"spawn":{"branch_prefix":""}}`, slug `"foo"`. Returns bare `"foo"` (no `/` separator). Stderr warning is still emitted.
  Add the new function imports at the top of the file: `read_slug` and `read_branch` join the existing `_status` import block. Add `import contextlib`, `import io` at the top of the file (only if not already present — they likely aren't).
- **Commit:** `test(_status): cover read_slug, read_branch, render_initial new fields`

### Card 10: Update every existing render_initial / write_initial_status caller

- **Reads:**
  - `plugins/mill/unit_tests/test-status.py`
  - `plugins/mill/unit_tests/test-abandon.py`
  - `plugins/mill/unit_tests/test-spawn-core.py`
  - `plugins/mill/unit_tests/test-mill-spawn.py`
  - `plugins/mill/unit_tests/test-mill-claim.py`
  - `plugins/mill/integration_tests/test-abandon.py`
  - `plugins/mill/integration_tests/test-inspect.py`
  - `plugins/mill/integration_tests/test-status.py`
  - `plugins/mill/scripts/_status.py`
  - `plugins/mill/scripts/_spawn_core.py`
- **Modifies:**
  - `plugins/mill/unit_tests/test-status.py`
  - `plugins/mill/unit_tests/test-abandon.py`
  - `plugins/mill/unit_tests/test-spawn-core.py`
  - `plugins/mill/unit_tests/test-mill-spawn.py`
  - `plugins/mill/unit_tests/test-mill-claim.py`
  - `plugins/mill/integration_tests/test-abandon.py`
  - `plugins/mill/integration_tests/test-inspect.py`
  - `plugins/mill/integration_tests/test-status.py`
- **Creates:** none
- **Requirements:** Mechanical update — every call site that today invokes `render_initial(...)` or `write_initial_status(...)` gains the new `slug=...` and `branch=...` keyword arguments. Pick reasonable test values; reuse the existing `slug` variable where one exists, otherwise use a fixture string like `"my-slug"`. For `branch`, use a literal like `"hanf/my-slug"` or derive `f"hanf/{slug}"` consistent with the test's other fixtures. Specifics:
  - `unit_tests/test-status.py` — six existing direct `render_initial(...)` calls (lines 25, 98, 112, 125, 167, 184). All gain `slug=<slug>, branch=<branch>` kwargs. Use unique slug/branch strings per test where the existing test already varies the title; otherwise `slug="t-slug", branch="hanf/t-slug"` is fine.
  - `unit_tests/test-abandon.py` — one `_status.render_initial(...)` call (line 26). Same kwargs.
  - `unit_tests/test-spawn-core.py` — `write_initial_status(...)` call inside `test_write_initial_status` (line 372). Add `branch="main/task-one"` (matches the file's existing `slug="task-one"` style; use any non-empty value).
  - `unit_tests/test-mill-spawn.py` — the happy-path test (around line 211–219). Today asserts `status_call.kwargs.get("parent_branch") == "main"`. Add a parallel assertion: `status_call.kwargs.get("branch") == ...` matching whatever the mock pipeline produces (the mocked `write_initial_status` doesn't actually run, so the assertion shape is "was called with the right `branch=`"). Find the upstream code path that supplies `branch=` to `write_initial_status` after Card 8 lands and assert that value.
  - `unit_tests/test-mill-claim.py` — same shape as test-mill-spawn.py around line 230–234. Add the parallel `branch` assertion.
  - `integration_tests/test-abandon.py` (line 81), `integration_tests/test-inspect.py` (line 57), `integration_tests/test-status.py` (line 58) — direct `_status.render_initial(...)` calls, same kwargs treatment.
  Verify the batch by running `run-all.py` (the batch verify command) — every updated caller plus the new tests must pass green.
- **Commit:** `chore(tests): propagate render_initial slug+branch kwargs to all callers`

## Batch Tests

The batch's `verify:` is `python plugins/mill/unit_tests/run-all.py`, which discovers and runs every `test-*.py` in `unit_tests/`. After this batch lands, the suite must be green: the new tests in `test-status.py` (Card 9) cover the new `_status` accessors and `render_initial`'s new fields; every other test file (Card 10) is updated to pass the new required kwargs. Integration tests are not in the per-batch verify path (consistent with the project's unit-tests-only verify discipline) but are updated in Card 10 so they continue to be runnable manually under the developer's `integration_tests/` workflow.
