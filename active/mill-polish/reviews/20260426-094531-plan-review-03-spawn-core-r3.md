# Review: mill v2 housekeeping: fix, cleanup, and convenience — 03-spawn-core

```yaml
verdict: REQUEST_CHANGES
reviewer_model: sonnetmax
reviewed_file: 03-spawn-core
date: 2026-04-26
```

## Findings

### [BLOCKING] Card 9 omits call-site update for pick_task_single
**Step:** Card 9, Req 1  
**Issue:** Req 1 says "replace the local `pick_task` + `_prompt_numbered` definitions with imports from `_spawn_core`" but says nothing about updating `main()`'s call site. `pick_task(tasks)` returns `(mode, picked, candidates)` — a tuple. `pick_task_single(tasks, slug=None)` returns `Task` and raises `BacklogEmpty` / `ValueError`. The `--slug` inline block and the `mode, picked, candidates = pick_task(tasks)` call both need to collapse into `picked = _spawn_core.pick_task_single(tasks, slug=args.slug)`, with `except BacklogEmpty → return 0` and `except ValueError → print + return 1`. Without this, the refactored `mill-spawn.py` either calls a name that no longer exists or retains the old incompatible tuple-unpacking call.  
**Fix:** Add a Req (e.g. Req 1b) to Card 9 explicitly replacing both the `--slug` block and the `pick_task()` call in `main()` with `_spawn_core.pick_task_single(tasks, slug=args.slug)` and the two exception handlers.

### [NIT] _junction.remove already present; test ownership unclear
**Step:** Card 8, Req 9  
**Issue:** `_junction.py` (provided) already has a complete `remove` implementation. Req 9's conditional "add if absent" will resolve to no-op for code. The test Req 9 requests for `remove` should live in `test-junction.py`, but that file appears neither in Card 8's `Creates:` nor in the overview's "All Files Touched" list.  
**Fix:** Add `plugins/mill/unit_tests/test-junction.py` to Card 8's `Creates:` (or confirm it pre-exists and exclude the test from this batch).

## Verdict

REQUEST_CHANGES — one blocking gap in Card 9 that will produce broken `mill-spawn.py` post-refactor.