# Review: 7 — par-B — Bug-rydding i review-subsystem — 06-stub-reviewer-and-flow-tests

```yaml
verdict: REQUEST_CHANGES
reviewer_model: sonnetmax
reviewed_file: 06-stub-reviewer-and-flow-tests
date: 2026-04-28
```

## Findings

### [BLOCKING] Thread-local state makes plan-flow tests fail at runtime
**Step:** Card 24 — `_reviewer_test_stub.py` module body
**Issue:** `_state = threading.local()` gives each thread its own isolated storage. Worker threads spawned by `ThreadPoolExecutor` in `_review_plan.run()` each enter `_ensure_state()` and get a fresh, empty `_state.queue`; the queue seeded by the test thread is invisible to them. The note in Card 24 is internally contradictory: "Thread-local state lets parallel batches each see the same queue" is false by definition — thread-local is not shared. Every Card 26 test that calls `_review_plan.run()` would raise `RuntimeError: _reviewer_test_stub queue empty` on the very first worker thread that reaches `run()`.
**Fix:** Replace `_state = threading.local()` and the three `_state.*` attributes with plain module-level variables (`_queue: deque = deque()`, `_prompts: list = []`, `_observer = None`). `deque.popleft()` is atomic under the GIL, so concurrent worker threads safely pop from the shared queue without any additional locking.

### [NIT] Card 27 cfg missing `paths.discussion_file` and `paths.reviews_dir`
**Step:** Card 27 — `test-review-discussion-flow.py` requirements
**Issue:** Requirements name only `cfg["review"]["discussion"]["holistic"]` and `cfg["review"]["discussion"]["rounds"]`. `_review_discussion.run()` accesses `cfg["paths"]["discussion_file"]` on its first substantive line and `cfg["paths"]["reviews_dir"]` immediately after; both raise `KeyError` if absent.
**Fix:** Add `cfg["paths"]["discussion_file"] = "active/<SLUG>/discussion.md"` and `cfg["paths"]["reviews_dir"] = "active/<SLUG>/reviews/"` to the cfg construction specified in Card 27's requirements.

### [NIT] Card 26 cfg missing `plan.rounds`
**Step:** Card 26 — `test-review-plan-flow.py` requirements
**Issue:** Only `cfg["review"]["plan"]["batch"]` and `cfg["review"]["plan"]["holistic"]` are specified; `_review_plan.run()` also reads `cfg["review"]["plan"]["rounds"]` and raises `KeyError` if it is absent.
**Fix:** Add `cfg["review"]["plan"]["rounds"] = 3` (or any value ≥ 2 to accommodate the two-call tests) to the cfg specification in Card 26's requirements.

## Verdict

REQUEST_CHANGES
Thread-local state in the stub makes every plan-flow test fail; must be module-level.