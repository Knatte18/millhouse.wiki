# Batch: reviewer-interface-session-id

```yaml
task: 7 — par-B — Bug-rydding i review-subsystem
batch: reviewer-interface-session-id
cards: 4
verify: python plugins/mill/unit_tests/run-all.py
depends-on: [resolve-ref-paths-refactor]
```

## Batch Scope

Change the reviewer-module interface from `run(prompt_text: str) -> str` to `run(prompt_text: str, *, session_id: str | None = None, resume: bool = False) -> tuple[str, str]`. The new signature returns `(text, session_id)` so callers can resume the warm session on retry. Update both in-tree reviewer modules (`_reviewer_sonnetmax.py`, `_reviewer_sonnetmax_tool.py`), every call site (`_review_discussion.run`, `_review_plan._review_one_batch`, `_review_plan.run` holistic block, `_review_code.run`), and the unit tests in `test-reviewer-modules.py`. This batch is a prerequisite for the NEED_CONTEXT resume fallback (batch 05). It does not yet USE the captured session_id for retry — it only captures it.

External interface change consumed by later batches: every reviewer module's `run` now accepts `session_id` and `resume` keyword-args and returns a tuple. Callers store the session_id alongside the verdict for the resume retry that batch 05 adds.

## Cards

### Card 10: update `_reviewer_sonnetmax.py` to new interface

- **Reads:**
  - `plugins/mill/scripts/_reviewer_sonnetmax.py`
  - `plugins/mill/scripts/_llm_claude.py`
- **Modifies:**
  - `plugins/mill/scripts/_reviewer_sonnetmax.py`
- **Creates:** none
- **Requirements:** Replace the current `run(prompt_text: str) -> str` (currently lines 6–8) with:

  ```python
  def run(
      prompt_text: str,
      *,
      session_id: str | None = None,
      resume: bool = False,
  ) -> tuple[str, str]:
      return run_bulk(
          prompt_text,
          model="claude-sonnet-4-6",
          effort="max",
          session_id=session_id,
          resume=resume,
      )
  ```

  `run_bulk` already returns `(text, session_id)` — return its result directly. Add a one-line docstring describing the bulk-mode reviewer and the fact that it forwards session_id / resume to the LLM provider.

  Keep the `MODE = "bulk"` module-level constant unchanged.
- **Commit:** `feat(reviewer-sonnetmax): return (text, session_id); accept session_id/resume`

### Card 11: update `_reviewer_sonnetmax_tool.py` to new interface

- **Reads:**
  - `plugins/mill/scripts/_reviewer_sonnetmax_tool.py`
  - `plugins/mill/scripts/_reviewer_sonnetmax.py`
  - `plugins/mill/scripts/_llm_claude.py`
- **Modifies:**
  - `plugins/mill/scripts/_reviewer_sonnetmax_tool.py`
- **Creates:** none
- **Requirements:** Mirror Card 10's signature change for the tool-use reviewer. Use `run_tool_use` instead of `run_bulk`. The body:

  ```python
  def run(
      prompt_text: str,
      *,
      session_id: str | None = None,
      resume: bool = False,
  ) -> tuple[str, str]:
      return run_tool_use(
          prompt_text,
          model="claude-sonnet-4-6",
          effort="max",
          session_id=session_id,
          resume=resume,
      )
  ```

  Keep `MODE = "tool-use"` unchanged. Update the docstring accordingly.
- **Commit:** `feat(reviewer-sonnetmax-tool): return (text, session_id); accept session_id/resume`

### Card 12: capture session_id at every reviewer call site

- **Reads:**
  - `plugins/mill/scripts/_review_discussion.py`
  - `plugins/mill/scripts/_review_plan.py`
  - `plugins/mill/scripts/_review_code.py`
  - `plugins/mill/scripts/_reviewer_sonnetmax.py`
  - `plugins/mill/scripts/_reviewer_sonnetmax_tool.py`
- **Modifies:**
  - `plugins/mill/scripts/_review_discussion.py`
  - `plugins/mill/scripts/_review_plan.py`
  - `plugins/mill/scripts/_review_code.py`
- **Creates:** none
- **Requirements:** At every place a reviewer's `run()` is called, replace the old `raw = reviewer.run(prompt_text)` form with `raw, session_id = reviewer.run(prompt_text)`. The captured `session_id` is recorded on the returned reviews[] entry under key `"session_id"` so batch 05's resume retry can read it. (Even though discussion review never retries, the symmetry keeps the dict shape uniform.)

  Concrete edits:

  1. `_review_discussion.py` — currently line 102: `raw = reviewer.run(prompt_text)`. Change to `raw, session_id = reviewer.run(prompt_text)`. Add `"session_id": session_id` to the dict literal in the `ReviewResult.reviews` list (currently lines 119–125).

  2. `_review_plan._review_one_batch` — currently line 154: `raw = batch_reviewer.run(prompt_text)`. Change to `raw, session_id = batch_reviewer.run(prompt_text)`. Add `"session_id": session_id` to the success-case dict returned at line 171. Add `"session_id": None` to the LLMError-case dict at lines 156–161.

  3. `_review_plan.run` (holistic block) — currently line 304: `raw = holistic_reviewer.run(prompt_text)`. Change to `raw, session_id = holistic_reviewer.run(prompt_text)`. Add `"session_id": session_id` to the success-case dict at lines 321–325 and `"session_id": None` to the LLMError dict at lines 306–311.

  4. `_review_code.run` — currently line 210: `raw = reviewer.run(prompt_text)`. Change to `raw, session_id = reviewer.run(prompt_text)`. Add `"session_id": session_id` to the dict in the `reviews=[...]` list at lines 232–238.

  Notes:
  - Use a local variable name `session_id` inside each function. The variable is local to the call site and does not collide with anything else.
  - The dict-key name is `"session_id"` consistent across all three backends (matches the convention from `_llm_claude.py`).
  - Do NOT yet implement the resume retry — batch 05 handles that. This card only captures the value.
- **Commit:** `feat(review): capture reviewer session_id at every call site`

### Card 13: update `test-reviewer-modules.py` for new signature

- **Reads:**
  - `plugins/mill/scripts/_reviewer_sonnetmax.py`
  - `plugins/mill/scripts/_reviewer_sonnetmax_tool.py`
  - `plugins/mill/unit_tests/test-reviewer-modules.py`
- **Modifies:**
  - `plugins/mill/unit_tests/test-reviewer-modules.py`
- **Creates:** none
- **Requirements:** Update the existing assertions to match the new signatures. The current file (lines 22–44) checks `MODE` and `callable(run)` for each module; it does not invoke `run` (no live LLM cost). Add signature checks via `inspect.signature`:

  For `_reviewer_sonnetmax.run`:
  - `assert "session_id" in sig.parameters` and `sig.parameters["session_id"].default is None`.
  - `assert "resume" in sig.parameters` and `sig.parameters["resume"].default is False`.
  - `assert "prompt_text" in sig.parameters` (positional).
  - `assert sig.return_annotation == tuple[str, str]` — but `inspect.signature` returns the un-evaluated annotation when `__future__ annotations` is active in the module. Either compare via the string form (`str(sig.return_annotation) == "tuple[str, str]"`) or import `eval_str=True` (Python 3.10+). Pick the simpler: test via string comparison so the test is stable across Python versions.

  Same checks for `_reviewer_sonnetmax_tool.run`.

  Keep the existing `_implementer_sonnet` checks unchanged (its signature was not modified).

  Add a `print(f"PASS: _reviewer_<name> new signature with session_id/resume")` line per reviewer.

  Do NOT add `_reviewer_test_stub.py` checks here — that module is added in batch 06.
- **Commit:** `test(reviewer-modules): pin new (session_id, resume, tuple-return) signature`

## Batch Tests

`verify: python plugins/mill/unit_tests/run-all.py` runs the updated `test-reviewer-modules.py` plus the existing `test-review-common.py`. The reviewer-module signature changes are mechanical; the tests pin the new contract. No template, helper-logic, or template-prompt changes happen here — those are in batches 04+.

After this batch the codebase compiles, the unit tests pass, and every reviewer call site stores a `session_id` alongside its verdict. The mechanism for using that session_id (resume retry on NEED_CONTEXT) ships in batch 05.
