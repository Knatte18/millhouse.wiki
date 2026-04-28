# Batch: discover-round-per-scope

```yaml
task: 7 — par-B — Bug-rydding i review-subsystem
batch: discover-round-per-scope
cards: 4
verify: python plugins/mill/unit_tests/run-all.py
depends-on: []
```

## Batch Scope

Change `_review_common.discover_round` from a slug-global counter to a per-scope counter keyed by `(review_type, scope)` where `scope ∈ {batch_name, "holistic"}`. Update every caller (`_review_discussion`, `_review_plan`, `_review_code`) to pass the scope, and update the rounds-cap check at each call site to use the per-scope round number. Update the unit tests in `test-review-common.py` to the new signature and add coverage for per-scope isolation across all five (review_type, scope) combinations.

This batch is the architectural pivot the rest of the plan depends on. After this batch, per-batch and holistic reviews each get their own round-1 bucket; the cap-overflow on holistic disappears; mill-go's existing `*-code-review-{batch_name}-r{N}.md` crash-recovery glob aligns with the CLI's filename emission. No template, reviewer-module, or `resolve_ref_paths` changes happen here — those are isolated in later batches.

External interface change consumed by later batches: `discover_round` now takes a third positional `scope: str` argument with no default. Any downstream code that imports it (today, only the four review backends and the unit-test file) must pass scope.

## Cards

### Card 1: change `discover_round` signature to take per-scope key

- **Reads:**
  - `plugins/mill/scripts/_review_common.py`
- **Modifies:**
  - `plugins/mill/scripts/_review_common.py`
- **Creates:** none
- **Requirements:** Edit `discover_round` (currently at lines 154–185) to the new signature `discover_round(reviews_dir: Path, review_type: str, scope: str) -> int`. `scope` is required, no default. The matcher logic:
  1. If `not reviews_dir.exists()`: return 1 (unchanged behaviour).
  2. Iterate `reviews_dir.iterdir()`, filter to files only.
  3. If `scope == "holistic"`: count files where `RE_SIMPLE.match(name)` succeeds AND `m.group("type") == review_type`. Ignore RE_BATCH matches entirely.
  4. Else (per-batch scope): count files where `RE_SIMPLE` does NOT match AND `RE_BATCH.match(name)` succeeds AND `m.group("type") == review_type` AND `m.group("batch") == scope`. The RE_SIMPLE-first ordering matches the existing pattern (RE_SIMPLE excluded files are skipped from RE_BATCH inspection).
  5. Return `max(found) + 1 if found else 1`.

  Update the docstring to document the new third parameter and the scope-key semantics. Keep the existing module-level comment about RE_SIMPLE checked first for plan-holistic disambiguation. Do NOT change `RE_SIMPLE` or `RE_BATCH`.
- **Commit:** `fix(review-common): scope discover_round by (review_type, batch | holistic)`

### Card 2: update three review backends to pass scope

- **Reads:**
  - `plugins/mill/scripts/_review_common.py`
  - `plugins/mill/scripts/_review_discussion.py`
  - `plugins/mill/scripts/_review_plan.py`
  - `plugins/mill/scripts/_review_code.py`
- **Modifies:**
  - `plugins/mill/scripts/_review_discussion.py`
  - `plugins/mill/scripts/_review_plan.py`
  - `plugins/mill/scripts/_review_code.py`
- **Creates:** none
- **Requirements:** Update each backend's call to `discover_round`:

  In `_review_discussion.py` (currently `discover_round(reviews_dir, "discussion")` at line 56): change to `discover_round(reviews_dir, "discussion", "holistic")`.

  In `_review_code.py` (currently `discover_round(reviews_dir, "code")` at line 142): change to `discover_round(reviews_dir, "code", batch_name or "holistic")`. The variable `scope_label` defined two lines below is `batch_name or "holistic"` — reuse the same expression, or compute `scope_label` first and pass it. Same `round_n > max_rounds` cap-check logic, but now the round number is per-scope so the cap is enforced per scope (the user-visible behaviour change: holistic gets its own r1 even after per-batch r3).

  In `_review_plan.py`: there are two `discover_round` callers that need restructuring.
  1. Delete the existing `round_n = discover_round(reviews_dir, "plan")` call in `run()` (currently line 194). Move the rounds-cap check (currently lines 195–199) inside `_review_one_batch` and the holistic block, after each computes its own round number.
  2. Inside `_review_one_batch`: at the top of the function (before any reviewer call), compute `round_n = discover_round(reviews_dir, "plan", batch_path.stem)`. Then `if round_n > max_rounds: raise ReviewError(f"Round {round_n} exceeds max {max_rounds} for plan review (batch={batch_path.stem})")`. Pass `max_rounds` into the worker's signature so it has access. Use `round_n` for the rest of the function (template render, write_review_file scope=batch_path.stem).
  3. Inside the holistic block (currently starts ~line 264 with `if holistic_reviewer is not None:`): compute `round_n = discover_round(reviews_dir, "plan", "holistic")` at the top of the block, then the same cap check.
  4. Where the function uses `round_n` for the early `[_review_plan] slug=... round=...` log line in `run()` (line 201–204), replace with a single log line that doesn't claim a global round (e.g., `[_review_plan] slug={slug!r} plan_dir={plan_dir} max_rounds={max_rounds}`).
  5. The aggregate `ReviewResult.round` returned at end of `run()` no longer has a single global round to report. Use `max((r.get("round_n") for r in reviews if r.get("round_n") is not None), default=0)` — or simpler: each reviews[] entry already has `round_n` per scope; the aggregate `round` field becomes `max(per-scope rounds, default=0)`. The reviews[] entries should each carry `round` as part of the dict so callers can see the per-scope number. Add `"round_n"` (or just `"round"`) to the dict returned by `_review_one_batch` and the holistic block, and have `run()` compute the aggregate as `max(r["round"] for r in reviews) if reviews else 0`.

  In each backend, the `round_n > max_rounds` check stays per-scope: a single batch hitting r{max+1} fails its own scope without affecting other batches.
- **Commit:** `fix(review): pass per-scope round to discover_round in all 3 backends`

### Card 3: update `test-review-common.py` `discover_round` tests for new signature

- **Reads:**
  - `plugins/mill/scripts/_review_common.py`
  - `plugins/mill/unit_tests/test-review-common.py`
- **Modifies:**
  - `plugins/mill/unit_tests/test-review-common.py`
- **Creates:** none
- **Requirements:** Update existing `discover_round` test calls (currently lines 36–57) to the new 3-arg signature.

  1. Line 37: `discover_round(Path("/tmp/__nx_reviews__"), "discussion")` → `discover_round(Path("/tmp/__nx_reviews__"), "discussion", "holistic")`. Expected return: 1.
  2. Lines 49–57 (cross-type isolation block): the existing fixture writes `20260418-001200-plan-review-01-setup-r2.md`. Update assertions:
     - `discover_round(reviews, "discussion", "holistic") == 1` (no discussion files).
     - `discover_round(reviews, "plan", "01-setup") == 3` (one batch file at r2 → next is r3).
     - Add: `discover_round(reviews, "plan", "holistic") == 1` (no plan-holistic files).
     - Add: `discover_round(reviews, "plan", "other-batch") == 1` (no other-batch files).

  Then add a new dedicated test block that sets up a richer fixture and verifies all five-axis isolation. Inside one `tempfile.TemporaryDirectory()`:
  - Write `20260418-001200-discussion-review-r1.md`, `20260418-001300-discussion-review-r2.md`.
  - Write `20260418-001400-plan-review-r1.md` (plan holistic).
  - Write `20260418-001500-plan-review-batch-a-r1.md`, `20260418-001600-plan-review-batch-a-r2.md` (plan batch-a, two rounds).
  - Write `20260418-001700-plan-review-batch-b-r1.md` (plan batch-b, one round).
  - Write `20260418-001800-code-review-r1.md` (code holistic).
  - Write `20260418-001900-code-review-batch-a-r1.md` (code batch-a).
  - Then assert:
    - `discover_round(reviews, "discussion", "holistic") == 3`.
    - `discover_round(reviews, "plan", "holistic") == 2`.
    - `discover_round(reviews, "plan", "batch-a") == 3`.
    - `discover_round(reviews, "plan", "batch-b") == 2`.
    - `discover_round(reviews, "plan", "batch-c") == 1` (absent batch).
    - `discover_round(reviews, "code", "holistic") == 2`.
    - `discover_round(reviews, "code", "batch-a") == 2`.
    - `discover_round(reviews, "code", "batch-b") == 1` (absent for code).

  Each assertion gets a `print(f"PASS: discover_round per-scope {label}: {result}")` line on success.
- **Commit:** `test(review-common): per-scope discover_round across review_type × scope matrix`

### Card 4: smoke-check the integration path with a multi-batch dummy fixture

- **Reads:**
  - `plugins/mill/scripts/_review_common.py`
  - `plugins/mill/scripts/_review_code.py`
  - `plugins/mill/scripts/_review_plan.py`
  - `plugins/mill/unit_tests/test-review-common.py`
- **Modifies:**
  - `plugins/mill/unit_tests/test-review-common.py`
- **Creates:** none
- **Requirements:** Add one more test block to `test-review-common.py` after the per-scope isolation block from Card 3. This test exercises the cap-check logic at the call-site level (without invoking the actual review backends) by simulating the kind of filename progression mill-go produces.

  Inside one `tempfile.TemporaryDirectory()` (separate from Card 3's fixture):
  - Write `<ts>-code-review-helper-modules-r1.md`.
  - Assert: `discover_round(reviews, "code", "helper-modules") == 2`.
  - Assert: `discover_round(reviews, "code", "spawn-core") == 1` (different batch, fresh count).
  - Write `<ts>-code-review-r1.md`.
  - Assert: `discover_round(reviews, "code", "holistic") == 2` (holistic counter independent).
  - Assert: `discover_round(reviews, "code", "helper-modules") == 2` (still independent of holistic).

  Document the test purpose in a header comment line above the block: `# Per-scope counters survive interleaved per-batch + holistic writes (regression for #21, #62, #63)`.

  Run `python plugins/mill/unit_tests/run-all.py` after editing and confirm all tests pass (verify command does this in mill-go).
- **Commit:** `test(review-common): regression for slug-global round-counter (#21,#62,#63)`

## Batch Tests

`verify: python plugins/mill/unit_tests/run-all.py` runs every `test-*.py` under `plugins/mill/unit_tests/`. The new tests in cards 3 and 4 cover the per-scope round-counter behaviour directly. Existing tests in `test-review-common.py` (parse_batch_refs, resolve_ref_paths, parse_verdict, etc.) must continue to pass after the discover_round signature change — only `discover_round` calls need updating, the others are unaffected. `test-reviewer-modules.py` and other unit-test files do not import `discover_round` and are unaffected.
