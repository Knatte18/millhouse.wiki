# Review: mill v2 housekeeping: fix, cleanup, and convenience — 03-spawn-core

```yaml
verdict: REQUEST_CHANGES
reviewer_model: sonnetmax
reviewed_file: 03-spawn-core
date: 2026-04-26
```

## Findings

### [BLOCKING] Card 9 omits exception-handling translation for `pick_task_single`
**Step:** Card 9 — Refactor `mill-spawn.py` to delegate to `_spawn_core`
**Issue:** Card 8 introduces two new exception types (`ValueError` on bad slug, `BacklogEmpty` on empty backlog) that replace the current `if picked is None: return 1` and `if mode == "empty": return 0` branches. Card 9's requirements list (steps 1–8) never instructs the implementer to wrap `pick_task_single` in `main()` with `try/except`, so both failure paths would produce uncaught tracebacks instead of clean messages + exit codes.
**Fix:** Add to Card 9: "Catch `BacklogEmpty` → print the existing empty-backlog message and `return 0`; catch `ValueError` → print the `[spawn] --slug … not found` message and `return 1`." Also add error-path cases to the `test-mill-spawn.py` spec (mock `pick_task_single` to raise each exception; assert the return code).

### [NIT] `write_initial_status` interface silently drops `task_description`
**Step:** Card 8 — Batch Scope / Requirements §1
**Issue:** `_status.render_initial` requires both `task_title` and `task_description`; the proposed `write_initial_status(wiki_path, slug, title, ts, parent_branch)` has no `task_description` parameter. Mill-spawn passes `task_description=picked.title`, but this convention is not stated in the interface spec — the implementer must reverse-engineer it from the source.
**Fix:** Add `task_description: str | None = None` to the signature (defaulting to `title` when `None`), or document explicitly in the requirements: "pass `title` as `task_description` to match mill-spawn's current behaviour."

### [NIT] Empty-backlog test assertion is inconsistently specified
**Step:** Card 8 — Requirements §3 (test for `pick_task_single(slug=None)` with empty backlog)
**Issue:** The requirement first says "returns sentinel (`None`) with an 'empty' mode signal", then offers `BacklogEmpty(Exception)` as the recommendation, but leaves the test assertion form open ("Pick one"). A test written against a return-value sentinel passes or fails for a different reason than one checking `pytest.raises(BacklogEmpty)`.
**Fix:** Commit to the `BacklogEmpty` recommendation in the test bullet: "assert `BacklogEmpty` is raised; do not check return value."

## Verdict

REQUEST_CHANGES — one BLOCKING: Card 9 leaves `ValueError`/`BacklogEmpty` from `pick_task_single` uncaught in `main()`, breaking the existing error-exit contract.