# Review: mill v2 housekeeping: fix, cleanup, and convenience — 04-mill-claim-multiselect

```yaml
verdict: APPROVE
reviewer_model: sonnetmax
reviewed_file: 04-mill-claim-multiselect
date: 2026-04-26
```

## Findings

### [NIT] Dead `pick_task`/`_prompt_numbered` after Card 12
**Step:** Card 12 — Multi-select integration in mill-spawn
**Issue:** Card 12 modifies `mill-spawn.py` to call `pick_task_single_or_multi`, but the two local functions `pick_task` and `_prompt_numbered` that exist in the source are not listed for removal.
**Fix:** Add an explicit removal note in Card 12's Modifies section so the implementer deletes the now-superseded functions from `mill-spawn.py`.

### [NIT] `mill_dir` variable purpose unstated in Card 11 Req 4
**Step:** Card 11, Req 4
**Issue:** `mill_dir = git_root / ".millhouse"` is defined but no requirement says where it is passed (e.g. as argument to `_active.write` or `recreate_active_junction`).
**Fix:** Annotate Req 4 with its call site, e.g. `_active.write(mill_dir, slug=..., ...)`, matching the `mill-spawn.py` pattern, or fold it into the relevant Req.

### [NIT] `monkeypatch` fixture syntax in Card 12 test spec
**Step:** Card 12, Req 5
**Issue:** `monkeypatch.setattr("sys.stdin", io.StringIO(...))` is a pytest-fixture signature; if the suite uses `unittest`, the fixture is unavailable and the test will error on collection.
**Fix:** State `unittest.mock.patch("sys.stdin", new=io.StringIO(...))` as the method, or confirm pytest is the runner in the suite.

## Verdict

APPROVE — no blocking issues; three minor nits.