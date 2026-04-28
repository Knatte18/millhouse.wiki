# Batch: stub-reviewer-and-flow-tests

```yaml
task: 7 — par-B — Bug-rydding i review-subsystem
batch: stub-reviewer-and-flow-tests
cards: 4
verify: python plugins/mill/unit_tests/run-all.py
depends-on: [need-context-resume-fallback]
```

## Batch Scope

Add a deterministic in-process stub reviewer (`_reviewer_test_stub.py`) used by new flow tests under `plugins/mill/unit_tests/`. The stub reads its scripted response from a thread-local queue seeded by each test, mirroring the live-reviewer interface (`MODE = "bulk"`, `run(prompt_text, *, session_id=None, resume=False) -> tuple[str, str]`). Add two new test files (`test-review-code-flow.py`, `test-review-plan-flow.py`) that wire the stub into `_review_code.run` and `_review_plan.run` via config override, set up multi-batch wiki/plan fixtures in `tempfile.TemporaryDirectory()`, and assert end-to-end behaviour: per-scope round-counter on re-invocation, manifest presence in the captured prompt, `creates_union` suppression, hard-fail on a genuinely missing ref, and NEED_CONTEXT resume fallback (1 retry → APPROVE).

The new tests run under `python plugins/mill/unit_tests/run-all.py` so verify is unchanged. Existing `integration_tests/test-review-code.py` (real claude) is not modified.

## Cards

### Card 24: introduce `_reviewer_test_stub` module

- **Reads:**
  - `plugins/mill/scripts/_reviewer_sonnetmax.py`
  - `plugins/mill/scripts/_reviewer_sonnetmax_tool.py`
  - `plugins/mill/scripts/_review_common.py`
- **Modifies:** none
- **Creates:**
  - `plugins/mill/scripts/_reviewer_test_stub.py`
- **Requirements:** New module `_reviewer_test_stub.py` with the same shape as the live reviewers but driven by an in-memory queue. Module body:

  ```python
  """In-process stub reviewer used by unit-test flow harnesses.

  The stub does not call any LLM. Tests seed a module-level queue with
  `(text, session_id)` tuples via `seed(...)`; each call to `run(...)`
  pops the next tuple and returns it. The optional `prompt_observer`
  callback receives every prompt the backend sends, letting tests
  assert on prompt shape (manifest presence, re-attached section,
  etc).
  """
  from __future__ import annotations

  import threading
  from collections import deque
  from typing import Callable

  MODE = "bulk"

  # Module-level state — shared across threads so ThreadPoolExecutor
  # workers spawned by `_review_plan.run` see the same seeded queue
  # as the test thread. `deque.popleft()` is atomic under the GIL, so
  # the hot path needs no lock; mutations from `seed()` and
  # `captured_prompts()` are guarded by `_lock` to avoid races during
  # test setup/teardown.
  _queue: deque[tuple[str, str]] = deque()
  _prompts: list[tuple[str, dict]] = []
  _observer: Callable[[str, dict], None] | None = None
  _lock = threading.Lock()


  def seed(responses: list[tuple[str, str]]) -> None:
      """Seed the response queue. Call before invoking the backend.

      Each response is `(verdict_text, session_id)`. The stub returns
      them in order. Subsequent `run` calls past the queue length raise
      RuntimeError so a test mistake (under-seeded queue) is loud.
      Also clears the captured-prompts log so each test starts fresh.
      """
      with _lock:
          _queue.clear()
          _queue.extend(responses)
          _prompts.clear()


  def set_prompt_observer(cb: Callable[[str, dict], None] | None) -> None:
      """Attach a callback fired with `(prompt_text, kwargs)` per run call."""
      global _observer
      with _lock:
          _observer = cb


  def captured_prompts() -> list[tuple[str, dict]]:
      """Return all `(prompt_text, kwargs)` tuples captured this run."""
      with _lock:
          return list(_prompts)


  def run(
      prompt_text: str,
      *,
      session_id: str | None = None,
      resume: bool = False,
  ) -> tuple[str, str]:
      kwargs = {"session_id": session_id, "resume": resume}
      with _lock:
          _prompts.append((prompt_text, kwargs))
          observer = _observer
      if observer is not None:
          observer(prompt_text, kwargs)
      try:
          return _queue.popleft()  # GIL-atomic
      except IndexError:
          raise RuntimeError(
              "_reviewer_test_stub queue empty — test did not seed enough responses"
          )
  ```

  Notes:
  - Module-level state (NOT `threading.local()`) is required so `ThreadPoolExecutor` workers spawned by `_review_plan.run` see the same queue the test seeded from the main thread. `threading.local()` gives each worker thread its own isolated namespace, which would defeat the harness.
  - `deque.popleft()` is atomic under Python's GIL, so the hot path doesn't need the lock. The lock guards the test-setup paths (seeding, observer registration, captured-prompts snapshot) where the test thread and worker threads can race.
  - The stub deliberately matches the live `_reviewer_<>.run` signature exactly so config-driven dispatch (`load_reviewer("test_stub")`) Just Works.
  - File name: `_reviewer_test_stub.py` (snake_case to match the loader's `_reviewer_<name>` lookup pattern; `name="test_stub"`).
- **Commit:** `feat(reviewer-test-stub): in-process stub reviewer for flow tests`

### Card 25: `test-review-code-flow.py` — per-scope round + manifest + creates_union + hard-fail + NEED_CONTEXT resume

- **Reads:**
  - `plugins/mill/scripts/_review_common.py`
  - `plugins/mill/scripts/_review_code.py`
  - `plugins/mill/scripts/_reviewer_test_stub.py`
  - `plugins/mill/scripts/_review_plan.py`
  - `plugins/mill/scripts/_active.py`
  - `plugins/mill/templates/plan-overview.md`
  - `plugins/mill/templates/plan-batch.md`
- **Modifies:** none
- **Creates:**
  - `plugins/mill/unit_tests/test-review-code-flow.py`
- **Requirements:** New file `plugins/mill/unit_tests/test-review-code-flow.py`. Structure mirrors the existing `test-review-common.py` (header docstring, sys.path setup, `def main()`, exit codes).

  Common test-helper section at the top:
  - Helper `_make_fixture(tmp_path: Path)` that builds a minimal three-batch plan inside `tmp_path`:
    - `tmp_path/wiki/active/test-slug/plan/00-overview.md` — fenced yaml `batches: ...` listing three batches: `alpha`, `beta`, `gamma` with files `01-alpha.md`, `02-beta.md`, `03-gamma.md`. Set `root: ""`.
    - For each batch file: minimal frontmatter (`task: ...`, `batch: ...`, `cards: 1`, `verify: null`, `depends-on: []`) + a single Card with `Reads:`, `Modifies:`, `Creates: none`. Use `Reads:` paths that EXIST in `tmp_path/project/` (create them as empty files so the resolver doesn't hard-fail).
    - `tmp_path/project/.millhouse/active.slug.md` (call `_active.write` to seed it).
    - Build a config dict matching the structure expected by `_review_code.run`:
      ```python
      cfg = {
          "paths": {
              "discussion_file": "active/<SLUG>/discussion.md",
              "plan_dir":        "active/<SLUG>/plan/",
              "reviews_dir":     "active/<SLUG>/reviews/",
          },
          "review": {
              "code": {"rounds": 3, "reviewer": "test_stub", "self_fix_rounds": 0, "holistic": True},
          },
      }
      ```
  - Helper `_seed_approve(n: int)` that seeds `n` `(approve_text, fake_sid)` tuples on the stub. Use `approve_text` of the form `"# Review: ...\n\n```yaml\nverdict: APPROVE\n```\n"` (minimal valid review body).

  Tests:

  Test 1 — per-scope round counter on per-batch sequential invocations:
  - Build fixture. Seed three approve responses on the stub.
  - Call `_review_code.run(cfg, "test-slug", mill_dir, wiki_root, project_root, batch_name="alpha")`. Assert verdict APPROVE, round 1, file matches `*-code-review-alpha-r1.md`.
  - Call again `batch_name="alpha"` (after seeding one more approve). Assert round 2, file matches `*-code-review-alpha-r2.md`.
  - Call `batch_name="beta"` (seed another approve). Assert round 1, file matches `*-code-review-beta-r1.md` (FRESH per-scope counter).
  - Call holistic `batch_name=None` (seed another approve). Assert round 1, file matches `*-code-review-r1.md` (NOT `r3.md`). This is the regression for #21/#62/#63.

  Test 2 — manifest present in prompt:
  - Build fresh fixture, seed one approve, call holistic.
  - From `_reviewer_test_stub.captured_prompts()`, take the first prompt.
  - Assert `"## Files included (N=" in prompt`.
  - Assert at least one path ends with `00-overview.md`.

  Test 3 — `creates_union` suppression:
  - Build fixture where Batch 2 (beta) has `Reads: [\`generated/by_alpha.py\`]` and Batch 1 (alpha) has `Creates: [\`generated/by_alpha.py\`]`. Do NOT create the file on disk.
  - Seed one approve. Call `batch_name="beta"`.
  - Assert no exception raised (the resolver suppressed via creates_union); verdict APPROVE; review file written.

  Test 4 — hard-fail on missing path not in creates_union:
  - Build fixture where a batch's `Reads:` lists `\`nonexistent/path.py\`` AND no batch creates it AND it's not on disk.
  - Seed one approve. Call `batch_name="alpha"` (or whichever batch carries the bad ref).
  - Assert `ReviewError` raised with `"referenced path not found"` in the message AND `"nonexistent/path.py"` in the message.

  Test 5 — NEED_CONTEXT resume fallback:
  - Build fixture with one batch.
  - Seed two responses: first NEED_CONTEXT with one missing path bullet (where the path EXISTS on disk under project_root, so `resolve_existing_paths` returns it); second APPROVE. Use distinct fake session ids (`"sid-1"`, `"sid-2"`).
  - Call `_review_code.run` with `batch_name="alpha"`.
  - Assert final verdict APPROVE, NOT NEED_CONTEXT.
  - From captured prompts, assert there are exactly 2 prompts (first call + retry).
  - Second prompt's kwargs should be `{"session_id": "sid-1", "resume": True}` (resume from first session).
  - Second prompt should start with `## Re-attached files (you said these were missing)` block.
  - Reviews[0]["session_id"] should equal `"sid-2"` (post-retry session).

  Test 6 — NEED_CONTEXT propagated when retry also fails:
  - Same as test 5 but seed two NEED_CONTEXT responses (no APPROVE).
  - Assert verdict NEED_CONTEXT (propagated to caller).
  - Assert exactly 2 prompts captured (no third retry).

  Each test uses a fresh `tempfile.TemporaryDirectory()` and a fresh stub seed. After the last test, return 0 from `main()`. On any AssertionError, increment errors and continue with the next test (matches existing test-review-common.py pattern); print summary at end.
- **Commit:** `test(review-code-flow): per-scope rounds, manifest, creates_union, hard-fail, NEED_CONTEXT retry`

### Card 26: `test-review-plan-flow.py` — per-scope round + creates_union + hard-fail + NEED_CONTEXT resume (per-batch + holistic)

- **Reads:**
  - `plugins/mill/scripts/_review_common.py`
  - `plugins/mill/scripts/_review_plan.py`
  - `plugins/mill/scripts/_reviewer_test_stub.py`
  - `plugins/mill/scripts/_active.py`
  - `plugins/mill/templates/plan-overview.md`
  - `plugins/mill/templates/plan-batch.md`
- **Modifies:** none
- **Creates:**
  - `plugins/mill/unit_tests/test-review-plan-flow.py`
- **Requirements:** New file `plugins/mill/unit_tests/test-review-plan-flow.py`. Mirror `test-review-code-flow.py`'s structure but exercise `_review_plan.run` (one call, parallel per-batch + optional holistic).

  Use:
  ```python
  cfg = {
      "paths": {
          "discussion_file": "active/<SLUG>/discussion.md",
          "plan_dir":        "active/<SLUG>/plan/",
          "reviews_dir":     "active/<SLUG>/reviews/",
      },
      "review": {
          "plan": {"rounds": 3, "batch": "test_stub", "holistic": "test_stub"},
      },
  }
  ```
  `rounds: 3` accommodates the multi-round re-invocation tests below (any value ≥ 2 works).

  Tests:

  Test 1 — per-scope round counter on re-invocation:
  - Build three-batch fixture. Seed N+1 approve responses where N = number of batches that need review (3 batches × 1 round + 1 holistic = 4 responses).
  - Call `_review_plan.run(cfg, ...)`. Assert verdict APPROVE; reviews list has 4 entries (3 per-batch + 1 holistic); each batch's file matches `*-plan-review-<batch>-r1.md`; holistic file matches `*-plan-review-r1.md`.
  - Re-seed 4 approves. Call `_review_plan.run(cfg, ...)` again. Assert each batch's file matches `*-plan-review-<batch>-r2.md`; holistic file `*-plan-review-r2.md` (each scope incremented independently).

  Test 2 — partial re-invocation (only one batch's file present):
  - Build fresh fixture. Pre-create `<reviews_dir>/<ts>-plan-review-alpha-r1.md` (any content). Don't pre-create files for beta/gamma/holistic.
  - Seed 4 approves. Call `_review_plan.run`.
  - Assert: alpha's new file is `*-plan-review-alpha-r2.md`; beta and gamma get `r1`; holistic gets `r1`. Each scope's counter is independent.

  Test 3 — creates_union suppression in per-batch parallel section:
  - Build fixture where beta `Reads:` includes a file alpha `Creates:` (file not on disk).
  - Seed 4 approves. Call `_review_plan.run`.
  - Assert no exception; all 4 verdicts APPROVE.

  Test 4 — hard-fail surfaces as ERROR per-batch entry, NOT as full-run failure:
  - Build fixture where beta `Reads:` has `\`nonexistent/path.py\`` (not on disk, not in any creates_union).
  - **Important:** the holistic block calls `resolve_ref_paths` over the union of every batch's refs (including beta's bad path). To keep this test focused on the per-batch error-conversion path, use a fixture variant that ONLY has one batch (beta) with the bad ref and disable holistic for this test (`cfg["review"]["plan"]["holistic"] = None`). That way the per-batch ERROR conversion is exercised in isolation; the holistic hard-fail path is covered separately in Test 5.
  - Seed 0 approves (beta will hard-fail before its reviewer runs; no other batches).
  - Call `_review_plan.run`.
  - Assert: aggregate verdict REQUEST_CHANGES (since beta entry has verdict ERROR).
  - Assert: beta's reviews entry has `verdict: "ERROR"` and `error` contains `"referenced path not found"`.

  Test 5 — hard-fail in holistic block surfaces as ReviewError:
  - Build fixture where beta has a Reads: path NOT in creates_union and NOT on disk; alpha and gamma are clean. Holistic enabled (`cfg["review"]["plan"]["holistic"] = "test_stub"`).
  - **Expected execution:** beta's `_review_one_batch` catches `ReviewError` and converts to an ERROR entry without consuming a stub response; alpha and gamma consume one approve each (2 of the seeded responses). The holistic block then iterates the same union of refs (including beta's bad path) and the holistic resolver call hard-fails — which is NOT wrapped in try/except per batch 02 Card 8 step 7, so the `ReviewError` propagates to `_review_plan.run` and out to the CLI.
  - Seed 3 approves (alpha + gamma + a never-consumed slot for holistic). Yes, only 2 are actually consumed; the third never executes because the holistic resolver fails before its reviewer call.
  - Call `_review_plan.run`.
  - Assert: `ReviewError` raised. Message contains `"referenced path not found"` AND the missing path (`"nonexistent/path.py"`).
  - Assert: stub's `captured_prompts()` length is 2 (alpha + gamma; holistic reviewer never invoked).

  Test 6 — NEED_CONTEXT resume fallback in per-batch:
  - Single-batch fixture (only alpha). Seed `[NEED_CONTEXT response with one missing-path bullet pointing at an existing file, then APPROVE]` for alpha + 1 APPROVE for holistic.
  - Total seeded: 3 responses.
  - Call `_review_plan.run`.
  - Assert: aggregate APPROVE; alpha entry `verdict: "APPROVE"`; alpha's reviewer was called twice (captured prompts include both first call and retry).
  - Assert: retry prompt starts with `## Re-attached files`.

  Test 7 — NEED_CONTEXT resume fallback in holistic block:
  - Single-batch fixture. Seed `[APPROVE for alpha, NEED_CONTEXT for holistic with one missing-path bullet pointing at an existing file, APPROVE for holistic retry]`.
  - Total seeded: 3 responses.
  - Call `_review_plan.run`.
  - Assert aggregate APPROVE; holistic entry verdict APPROVE; holistic's reviewer was called twice.

  Each test uses a fresh fixture and stub seed.
- **Commit:** `test(review-plan-flow): per-scope rounds, creates_union, hard-fail, NEED_CONTEXT retry (per-batch + holistic)`

### Card 27: discussion-flow smoke test

- **Reads:**
  - `plugins/mill/scripts/_review_discussion.py`
  - `plugins/mill/scripts/_reviewer_test_stub.py`
  - `plugins/mill/scripts/_active.py`
- **Modifies:** none
- **Creates:**
  - `plugins/mill/unit_tests/test-review-discussion-flow.py`
- **Requirements:** New file mirroring the structure of Cards 25 and 26. Single test:

  - Build a minimal fixture: `tmp_path/wiki/active/test-slug/discussion.md` with arbitrary content; `tmp_path/project/.millhouse/active.slug.md` written via `_active.write`.
  - Seed one APPROVE.
  - Build cfg:
    ```python
    cfg = {
        "paths": {
            "discussion_file": "active/<SLUG>/discussion.md",
            "plan_dir":        "active/<SLUG>/plan/",
            "reviews_dir":     "active/<SLUG>/reviews/",
        },
        "review": {
            "discussion": {"rounds": 2, "holistic": "test_stub"},
        },
    }
    ```
  - Call `_review_discussion.run(cfg, "test-slug", mill_dir, wiki_root, project_root)`.
  - Assert: verdict APPROVE, round 1, file matches `*-discussion-review-r1.md`. Reviews[0] has scope `"holistic"` and `session_id` equal to whatever was seeded.
  - Re-seed and re-invoke. Assert round 2 (per-scope counter increments).
  - Confirm `discover_round` is called with `scope="holistic"` (indirect: round numbers behave correctly).

  No NEED_CONTEXT retry test for discussion (per discussion.md decision: discussion is exempt from the resume-fallback path).
- **Commit:** `test(review-discussion-flow): per-scope round counter for holistic`

## Batch Tests

`verify: python plugins/mill/unit_tests/run-all.py` runs all unit-test files including the three new flow files. The stub reviewer is in-process and deterministic — no real claude, no network, runs in milliseconds.

After this batch:
- `_reviewer_test_stub.py` is available as a config-loadable reviewer for tests.
- Three new flow-test files cover end-to-end behaviour for code, plan, and discussion review backends.
- The bug fixes shipped in batches 01–05 are all regression-pinned by tests:
  - Per-scope round counter (#21/#62/#63) — tests 1+2 in code-flow, tests 1+2 in plan-flow, test in discussion-flow.
  - Manifest presence in prompts (#5/#7 prevention) — test 2 in code-flow.
  - `creates_union` suppression (#60) — test 3 in code-flow, test 3 in plan-flow.
  - Hard-fail on missing refs (#41/#43) — test 4 in code-flow, tests 4+5 in plan-flow.
  - NEED_CONTEXT resume fallback (#5/#7 recovery) — tests 5+6 in code-flow, tests 6+7 in plan-flow.
- Existing `integration_tests/test-review-*.py` (real claude) are untouched and continue to be operator-driven smoke tests.

The plan as a whole closes issues #5, #7, #11, #20 (duplicate of #7), #21, #29, #41, #43, #50, #60, #62, #63.
