# Batch: resolve-ref-paths-refactor

```yaml
task: 7 — par-B — Bug-rydding i review-subsystem
batch: resolve-ref-paths-refactor
cards: 5
verify: python plugins/mill/unit_tests/run-all.py
depends-on: [discover-round-per-scope]
```

## Batch Scope

Refactor path-reference resolution into a single hard-failing helper. Replaces silent skip + warning behaviour (#41) with raise-`ReviewError` on genuinely missing refs. Adds suppression for plan-internal Creates and cross-batch Reads via a `creates_union` set computed once per `run()` (#60). Adds wiki-path prefix resolution against `wiki_root` (#43). Strengthens the `none`-token filter to be case-insensitive in `parse_batch_refs`, and adds a defensive None+lower-case-none filter in `resolve_ref_paths` (#29 regression-guard). Deletes the shadow `_review_plan.resolve_ref_paths` and routes both `_review_plan` and `_review_code` through the canonical helper using a `caller_label` keyword for the warning prefix.

External interface change consumed by later batches: `resolve_ref_paths` gains three keyword-args (`creates_union`, `wiki_root`, `caller_label`) and a new behaviour (raise instead of warn on unresolved refs). Adds `compute_creates_union(plan_dir: Path) -> set[str]` to `_review_common`. The signature change is breaking for any caller, but only `_review_plan` and `_review_code` call it inside the codebase today.

## Cards

### Card 5: add `compute_creates_union` helper to `_review_common`

- **Reads:**
  - `plugins/mill/scripts/_review_common.py`
  - `plugins/mill/templates/plan-batch.md`
- **Modifies:**
  - `plugins/mill/scripts/_review_common.py`
- **Creates:** none
- **Requirements:** Add a new public helper `compute_creates_union(plan_dir: Path) -> set[str]` to `_review_common.py`. Implementation:

  1. Iterate every `??-*.md` under `plan_dir` except `00-overview.md` (use the same glob+filter the backends already use).
  2. For each batch file, run a Creates-only variant of the existing `parse_batch_refs` extraction. Use the existing module-level `_RE_REFS_HEADER` / `_RE_REFS_SUB` constants directly (do NOT redefine them locally) and reuse the same inner loop, but only collect tokens when the header's matched group is `"Creates"`. Keep token-extraction identical (backtick paths, comma-split fallback, sub-bullet form).
  3. Apply the same case-insensitive `none` filter (`t.lower() != "none"`) to drop literal `none`/`None`/`NONE` tokens.
  4. Return the union as a `set[str]` of raw token strings (NOT resolved Paths). Order does not matter; downstream callers do membership checks.
  5. Tolerate missing or empty `plan_dir`: return an empty set if `plan_dir` doesn't exist or is empty.

  Add the helper to the module's public-API docstring at the top of the file. Place the function after `parse_batch_refs` and before `resolve_ref_paths` so the dependency order reads top-to-bottom. The helper does NOT call `resolve_ref_paths` — it only extracts tokens.

  Add it to the import block in any module that already imports from `_review_common` if (and only if) that module needs it. (No callers updated in this card; cards 7 and 8 wire it into `_review_plan` / `_review_code`.)
- **Commit:** `feat(review-common): add compute_creates_union helper (#60)`

### Card 6: case-insensitive `none` filter in `parse_batch_refs`

- **Reads:**
  - `plugins/mill/scripts/_review_common.py`
- **Modifies:**
  - `plugins/mill/scripts/_review_common.py`
- **Creates:** none
- **Requirements:** Change the existing `parse_batch_refs` filter (currently `if t != "none":` at line 232) to case-insensitive: `if t.lower() != "none":`. Update the function's docstring to say "Filters tokens whose lowercase form equals `'none'` (case-insensitive)." instead of the current "Filters the literal token 'none'."

  Update the module-level public-API docstring entry for `parse_batch_refs` accordingly.

  Apply the SAME filter inside `compute_creates_union` (Card 5) — both helpers must agree on `none`-handling. If Card 5 already implemented this, leave it; otherwise sync them.
- **Commit:** `fix(review-common): case-insensitive none-token filter in parse_batch_refs (#29)`

### Card 7: refactor `resolve_ref_paths` (signature + hard-fail + wiki + creates_union + caller_label + defensive filter)

- **Reads:**
  - `plugins/mill/scripts/_review_common.py`
  - `plugins/mill/scripts/_paths.py`
  - `CLAUDE.md`
- **Modifies:**
  - `plugins/mill/scripts/_review_common.py`
- **Creates:** none
- **Requirements:** Rewrite `resolve_ref_paths` (currently lines 239–266) to the new signature and behaviour:

  ```python
  def resolve_ref_paths(
      raw_paths: list[str],
      project_root: Path,
      root: str | None,
      *,
      creates_union: set[str] | None = None,
      wiki_root: Path | None = None,
      caller_label: str = "resolve_ref_paths",
  ) -> list[Path]:
  ```

  Body:
  1. Initialise `creates = creates_union or set()`. Initialise `resolved: list[Path] = []`.
  2. For each `raw` in `raw_paths`:
     - **Defensive None/none filter (first):** if `raw is None` or `(isinstance(raw, str) and raw.lower() == "none")`: skip silently — these are placeholder tokens that should never reach here, but the guard prevents `<hub>/none`-style noise (#29 regression-guard).
     - **Wiki-path resolution:** if `raw.startswith("wiki/")`:
       - If `wiki_root is None`: raise `ReviewError(f"[{caller_label}] wiki-prefixed ref {raw!r} but no wiki_root provided")`.
       - Set `candidate = wiki_root / raw[len("wiki/"):]` (strip the prefix).
     - **Standard resolution:** else:
       - If `root`: `candidate = project_root / root / raw`.
       - Else: `candidate = project_root / raw`.
     - **Hit on disk:** if `candidate.exists()`: `resolved.append(candidate)`; continue.
     - **Suppression via creates_union:** elif `raw in creates`: continue silently — file will exist after the creating batch runs (#60).
     - **Hard-fail:** else: raise `ReviewError(f"[{caller_label}] referenced path not found: {raw!r}; not in plan creates_union, not on disk; resolved candidate: {candidate}")`.
  3. Return `resolved`.

  Notes:
  - The hard-fail message uses an f-string with `raw!r` (so `'foo'`-quoted) for unambiguity, and surfaces `candidate` so the operator can spot wrong root/wiki resolutions immediately.
  - The defensive None/none filter must run BEFORE wiki-prefix detection or any other branching — `raw.startswith` would crash on None.
  - `creates_union` membership is checked against the RAW token string (e.g., `"plugins/mill/scripts/_x.py"`) not the resolved Path. This matches what `compute_creates_union` returns and what `parse_batch_refs` extracts.
  - Keep the existing module-level docstring entry for `resolve_ref_paths` in sync — list the new keyword args and the hard-fail behaviour.
  - Remove the existing `print(...)` warning entirely; raise replaces it.
- **Commit:** `refactor(review-common): resolve_ref_paths hard-fails with wiki-path + creates_union + caller_label`

### Card 8: delete shadow `_review_plan.resolve_ref_paths`; wire creates_union and wiki_root into `_review_plan`

- **Reads:**
  - `plugins/mill/scripts/_review_common.py`
  - `plugins/mill/scripts/_review_plan.py`
  - `plugins/mill/scripts/_paths.py`
  - `plugins/mill/scripts/millpy-review-plan.py`
- **Modifies:**
  - `plugins/mill/scripts/_review_plan.py`
- **Creates:** none
- **Requirements:**
  1. Delete the local `def resolve_ref_paths(...)` definition in `_review_plan.py` (currently lines 82–106). The import from `_review_common` (line 34) already brings in the canonical version; the local def was shadowing it.
  2. Add `compute_creates_union` to the imports from `_review_common`.
  3. In `_review_plan.run`: after `plan_dir = resolve_path(...)` and before the per-batch parallel section, compute `creates_union = compute_creates_union(plan_dir)`. Add `creates_union` AND `wiki_root` to `_review_one_batch`'s parameter list (both are new positional arguments) and forward them from the `ex.submit(...)` call site inside the parallel section. Both also remain available to the holistic block via local closure on `run()`.
  4. Pass `wiki_root` into `_review_plan.run` from the CLI. Update the `millpy-review-plan.py` invocation to forward `wiki_root` if it isn't already passed (it currently is — `wiki_root = (mill_dir / "wiki").resolve()`). Update `_review_plan.run`'s signature to accept `wiki_root: Path` (it already does — line 174). Verify nothing changes in the public signature.
  5. Inside `_review_one_batch`: replace the existing `resolve_ref_paths(raw_refs, project_root, root)` call (currently line 123) with `resolve_ref_paths(raw_refs, project_root, root, creates_union=creates_union, wiki_root=wiki_root, caller_label="_review_plan")`. (The `creates_union` and `wiki_root` parameters added in step 3 are now in scope.)
  6. Inside the holistic block: replace the existing `resolve_ref_paths(list(all_raw_refs.keys()), project_root, root)` call (currently line 273) with the same new-kwargs form.
  7. Wrap the body of `_review_one_batch` in `try/except ReviewError as exc:` to convert hard-fail errors to an ERROR verdict entry (one bad batch must not kill the parallel section). The conversion mirrors the existing LLMError handling pattern: return `{"scope": batch_path.stem, "verdict": "ERROR", "file": None, "error": str(exc)}`. Do NOT wrap the holistic block — a hard-fail there must bubble up to `_review_plan.run` so the orchestrator gets a clear error and can fix the plan. Note: the full-body wrap also catches `ReviewError` raised by `parse_verdict` (e.g., broken reviewer output) — this is intentional; a malformed review should not kill the parallel section, and the error is preserved in the `"error"` field for operator inspection. Also note: after this change, remove the existing comment `# propagates ReviewError from parse_verdict` at the `future.result()` call in `run()` — ReviewError is now caught inside `_review_one_batch` and turned into an ERROR entry, not propagated outward.

  Update the module's docstring at the top of `_review_plan.py` if it claims a local `resolve_ref_paths` — replace with reference to the canonical version.
- **Commit:** `refactor(review-plan): delete shadow resolve_ref_paths; wire creates_union + wiki_root`

### Card 9: wire creates_union and wiki_root into `_review_code`; update unit tests

- **Reads:**
  - `plugins/mill/scripts/_review_common.py`
  - `plugins/mill/scripts/_review_code.py`
  - `plugins/mill/scripts/_review_plan.py`
  - `plugins/mill/scripts/millpy-review-code.py`
  - `plugins/mill/unit_tests/test-review-common.py`
- **Modifies:**
  - `plugins/mill/scripts/_review_code.py`
  - `plugins/mill/unit_tests/test-review-common.py`
- **Creates:** none
- **Requirements:**

  Part A — `_review_code` callsite:
  1. Add `compute_creates_union` to the imports from `_review_common`.
  2. In `_review_code.run`: after `plan_dir = resolve_path(...)` and before the `referenced = resolve_ref_paths(...)` call, compute `creates_union = compute_creates_union(plan_dir)`.
  3. Replace the existing `resolve_ref_paths(list(all_raw_refs.keys()), project_root, root)` call (currently line 168) with `resolve_ref_paths(list(all_raw_refs.keys()), project_root, root, creates_union=creates_union, wiki_root=wiki_root)`. The default `caller_label="resolve_ref_paths"` is fine for code review.
  4. `wiki_root` is already a parameter of `_review_code.run` (line 127). No CLI change needed.
  5. Hard-fail propagation: ReviewError raised from `resolve_ref_paths` propagates up through `_review_code.run` to the CLI's `try/except ReviewError` (millpy-review-code.py:80), which prints the message to stderr and exits 1. This is the desired behaviour — a code review with a typo'd `Reads:` should hard-fail at the CLI boundary, not silently approve with missing context.

  Part B — unit tests in `test-review-common.py`:
  1. Update the import block (currently lines 13–30) to include `compute_creates_union` and `resolve_ref_paths` and to remove anything that no longer exists.
  2. Existing `parse_batch_refs` test for `'none' token filtered` — keep, but ADD coverage for case variants:
     - Block A: `- **Creates:** None\n` → `parse_batch_refs` returns `[]`.
     - Block B: `- **Modifies:** NONE\n` → `[]`.
     - Block C: multi-line bullet with `- \`None\`` sub-bullet → `[]`.
     - Block D: `- **Reads:** \`a\`, none\n` (mixed token + lowercase none in inline) → backticks already win, so `["a"]` — this is existing behaviour, just a regression-pin assertion.
  3. Add tests for `resolve_ref_paths` (the function may or may not have existing tests — check the file; if absent, add). At minimum:
     - **Hit on disk:** create a temp file, call `resolve_ref_paths([str(temp_file.name)], temp_dir, root=None)` → returns `[<resolved temp_file>]`.
     - **Suppression via creates_union:** call `resolve_ref_paths(["nonexistent.py"], temp_dir, root=None, creates_union={"nonexistent.py"})` → returns `[]` (no error, no return).
     - **Hard-fail unresolved:** call without creates_union → expect `ReviewError`. Assert message contains `"referenced path not found"` and `"nonexistent.py"`.
     - **Wiki path resolved:** pre-create `tmp_wiki/active/x/discussion.md`. Call `resolve_ref_paths(["wiki/active/x/discussion.md"], tmp_project, root=None, wiki_root=tmp_wiki)` → returns `[<resolved wiki path>]`.
     - **Wiki path missing wiki_root:** call `resolve_ref_paths(["wiki/foo"], tmp_project, root=None)` (no wiki_root) → expect `ReviewError` with `"no wiki_root provided"`.
     - **Wiki path hard-fail:** create wiki_root but path doesn't exist there and not in creates_union → expect `ReviewError`.
     - **caller_label in error:** call with `caller_label="_review_plan"` and an unresolved path → assert error message starts with `[_review_plan]`.
     - **Defensive None filter:** call with `[None, "real-path"]` (where real-path exists) → returns `[<resolved real-path>]`, no error from `None`.
     - **Defensive lowercase 'none' filter:** call with `["none", "real-path"]` → returns `[<resolved real-path>]`, no error.
     - **Defensive 'None' filter:** call with `["None", "real-path"]` → returns `[<resolved real-path>]`, no error.
  4. Add tests for `compute_creates_union`:
     - Empty plan dir → empty set.
     - One batch with `- **Creates:** \`a\`, \`b\`` → `{"a", "b"}`.
     - One batch with `- **Creates:** none` → empty set (filtered).
     - Two batches, each with sub-bullet form Creates → union of both.
     - Plan dir with `00-overview.md` → overview is excluded.
     - Case-variant: `- **Creates:** None` → empty set.

  Each new assertion gets a `print(f"PASS: ...")` line on success.
- **Commit:** `refactor(review-code): wire creates_union + wiki_root; tests for resolve_ref_paths`

## Batch Tests

`verify: python plugins/mill/unit_tests/run-all.py` runs all unit tests including the new `resolve_ref_paths` and `compute_creates_union` blocks. After this batch:

- The shadow `_review_plan.resolve_ref_paths` is gone.
- Both backends use the canonical helper.
- Hard-fail surfaces real planning errors (missing path NOT in creates_union and NOT on disk).
- `wiki/`-prefixed refs resolve correctly.
- `none`/`None`/`NONE` tokens are filtered at parse and resolve layers.
- The unit-test suite is green.

The `<hub>/none` regression case from #29 is now impossible because:
1. `parse_batch_refs` filters case-insensitively at the parse boundary.
2. `resolve_ref_paths` defensively filters None and lowercase-none at the resolve boundary.
3. Any unfiltered token that reaches the resolver hard-fails with a clear message.
