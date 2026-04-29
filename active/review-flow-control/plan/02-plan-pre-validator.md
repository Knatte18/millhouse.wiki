# Batch: plan-pre-validator

```yaml
task: 9 — par-C — Round-cap CLI + konvergensregel + pre-validator (conflicts with 10)
batch: plan-pre-validator
cards: 4
verify: python plugins/mill/unit_tests/run-all.py
depends-on: [review-flow-cli-and-convergence]
```

## Batch Scope

This batch delivers the static pre-review validator for plan files. A new helper module `_plan_validate.py` exposes `run(plan_dir, project_root, *, root=None, wiki_root=None) -> list[dict]` that returns a sorted list of error dicts, one per finding, for the seven checks (1–6 + 8) from issue #10. A new CLI script `millpy-validate-plan.py` is the standalone entry point. `millpy-review-plan.py` (which batch 1 already touched for `--max-rounds`/`--holistic-only`/`--no-holistic`) gets the validator integration: a `--skip-validate` flag and an auto-run gate that imports `_plan_validate.run` directly, prints the JSON envelope on stdout, and exits 1 on findings BEFORE the LLM is invoked. `mill-plan/SKILL.md` gets the new step 1.5 with the auto-fix mapping table and the two-pass cap.

This batch depends on batch 1 because: (a) `_load_root_from_overview` lives in `_review_common.py` (relocated by batch 1, card 1); (b) `millpy-review-plan.py`'s argparse structure is the one batch 1 left after card 7, and the `--skip-validate` flag is a fourth flag added to that same parser. Splitting batch 1 and batch 2 across separate worktrees would race on `millpy-review-plan.py`.

External interface this batch publishes: `_plan_validate.run` returns `list[dict]` with each dict having keys `{check, batch, card, path, message}`. The CLI envelope is `{"errors": [...], "summary": "<n> finding(s) across <m> batch(es)"}` with `summary == "no findings"` when the list is empty.

Card numbering continues from batch 1: cards 11–14 belong to this batch.

## Cards

### Card 11: TDD `_plan_validate.py` — implement checks 1–6 + 8 with per-check tests

- **Reads:**
  - `plugins/mill/scripts/_review_common.py`
  - `plugins/mill/scripts/_review_plan.py`
  - `plugins/mill/scripts/_plan_dag.py`
  - `plugins/mill/scripts/_render.py`
  - `plugins/mill/templates/plan-overview.md`
  - `plugins/mill/templates/plan-batch.md`
  - `plugins/mill/unit_tests/test-review-plan-flow.py`
- **Modifies:** none
- **Creates:**
  - `plugins/mill/scripts/_plan_validate.py`
  - `plugins/mill/unit_tests/test-plan-validate.py`
- **Requirements:**

  Implementation order: **write `test-plan-validate.py` FIRST with one test function per check (clean + dirty fixture), confirm tests fail (no module to import), THEN implement `_plan_validate.py` until every test passes**. The TDD signal is: every check has a "clean plan returns []" assertion and a "dirty plan returns 1 error dict with the right shape" assertion.

  1. **Module API.** `_plan_validate.run(plan_dir: Path, project_root: Path, *, root: str | None = None, wiki_root: Path | None = None) -> list[dict]`. The module's docstring lists the seven checks (1, 2, 3, 4, 5, 6, 8) by `check` key:
     - `check="non-existent-path"` (issue #10 check 1)
     - `check="card-missing-field"` (#10 check 2)
     - `check="card-numbering"` (#10 check 3)
     - `check="depends-on-unknown"` (#10 check 4)
     - `check="parallel-modifies-overlap"` (#10 check 5)
     - `check="reads-not-backtick-path"` (#10 check 6)
     - `check="all-files-touched-mismatch"` (#10 check 8)

     Each error dict shape: `{"check": str, "batch": str | None, "card": int | None, "path": str | None, "message": str}`. Return value is sorted by `(batch or "", card or 0, check)` for deterministic output.
  2. **Top-level orchestration.** Inside `run`:
     - Locate `overview_path = plan_dir / "00-overview.md"`. If missing, return one error dict `{check: "missing-overview", batch: None, card: None, path: str(overview_path), message: "00-overview.md not found"}` and skip the rest.
     - `root_from_overview = _load_root_from_overview(overview_path)` (imported from `_review_common`); use `root` param if supplied, else `root_from_overview`, else empty string.
     - `batch_files = sorted(p for p in plan_dir.glob("??-*.md") if p.name != "00-overview.md")`.
     - Run each check function in order; concatenate findings; sort and return.
  3. **Check 1 — `non-existent-path` (`Reads:`/`Modifies:`/`Creates:`).**
     - Compute `creates_union = compute_creates_union(plan_dir)` (`_review_common`).
     - For each batch file, parse refs via `parse_batch_refs(batch_file)` (`_review_common`).
     - For each ref string `t`: skip if `t.lower() == "none"` (already filtered by `parse_batch_refs`, but defensive).
     - Resolve via `resolve_existing_paths([t], project_root, root, wiki_root=wiki_root)` (`_review_common`). If the result list is empty AND `t` is not in `creates_union`, emit one error dict: `{check: "non-existent-path", batch: <stem>, card: None, path: t, message: f"path '{t}' does not exist on disk and is not a Creates: target in any batch"}`. Card-number is None because `parse_batch_refs` does not surface card grouping.
  4. **Check 2 — `card-missing-field`.**
     - Parse each batch file's `### Card N:` blocks. A card block starts at a line matching `r"^###\s+Card\s+(\d+)\s*:"` and continues until the next `### ` heading or end-of-file. Inside a card block, look for the bullet labels `- **Reads:**`, `- **Modifies:**`, `- **Creates:**`, `- **Requirements:**`, `- **Commit:**`. Each label may be followed inline (single-line form) or by a sub-bullet block (multi-line form).
     - For each card, the five labels MUST all be present. For each missing label, emit `{check: "card-missing-field", batch: <stem>, card: <N>, path: None, message: f"card {N} missing required field: {label}"}`.
  5. **Check 3 — `card-numbering`.**
     - Walk every batch file in `batch_files` order. Collect `(batch_stem, card_number)` pairs from every `### Card N:` heading.
     - Within each batch: card numbers must be sequential (no gaps, no duplicates). For each anomaly, emit `{check: "card-numbering", batch: <stem>, card: <N>, path: None, message: f"card {N} breaks sequential numbering within batch {stem}"}`.
     - Across the plan: card numbers must be globally unique. For each duplicate (a card number that appears in two different batches), emit one error dict per duplicate occurrence (so a card-7 in both batch-a and batch-b emits two findings, attributed to each batch).
  6. **Check 4 — `depends-on-unknown`.**
     - Parse the overview's Batch Index via `_plan_dag.extract_batch_index(overview_text)` (raises `PlanDAGError` on malformed input — translate to one error dict: `{check: "batch-index-parse", batch: None, card: None, path: str(overview_path), message: f"batch index unparseable: {exc}"}` and skip check 4).
     - Compute `known_names = {entry["name"] for entry in batches}`.
     - For each entry, for each name in `entry["depends-on"]`: if `name not in known_names`, emit `{check: "depends-on-unknown", batch: <entry-name>, card: None, path: None, message: f"depends-on references unknown batch '{name}'"}`.
  7. **Check 5 — `parallel-modifies-overlap`.**
     - Call `extract_batch_index(overview_text)` independently inside this check (do not rely on the call inside check 4 — these are separate functions for testability). Wrap the call in `try/except PlanDAGError` and return `[]` on exception: check 4 has already recorded the parse error via the `batch-index-parse` finding; emitting a duplicate from check 5 would double-report.
     - Use the parsed batch-index DAG to compute the transitive-ancestor closure for each batch. Two batches A and B are "parallel-eligible" iff B is NOT in transitive-ancestors(A) AND A is NOT in transitive-ancestors(B). Build this via repeated relaxation (small DAG, O(n²) is fine).
     - For each batch, parse `Modifies:` paths via `parse_batch_refs(batch_file)` filtered to entries that explicitly came from `Modifies:` blocks. **Caveat:** `parse_batch_refs` returns the union of Reads + Modifies + Creates without distinguishing field. Add a private helper `_parse_modifies_only(batch_path: Path) -> set[str]` to `_plan_validate.py` that walks the same single-line / multi-line bullet logic as `parse_batch_refs` but ONLY keeps tokens under a `- **Modifies:**` label. Filter `none` (case-insensitive) per the existing convention.
     - For each pair (A, B) of parallel-eligible batches, intersect their `Modifies:` sets. For each path in the intersection, emit `{check: "parallel-modifies-overlap", batch: <A's stem>, card: None, path: <p>, message: f"path '{p}' in Modifies: of parallel-eligible batches '{A_name}' and '{B_name}'"}`. Emit ONE finding per (path, sorted-pair) — do not double-emit (A,B) and (B,A); use `if A_name < B_name: emit`.
  8. **Check 6 — `reads-not-backtick-path` (A14 invariant).**
     - For each batch file, walk every `- **Reads:**` / `- **Modifies:**` / `- **Creates:**` block. The single-line form must contain ONLY `` `path` `` tokens separated by `, ` — UNLESS the inline content (post-strip) equals `none` case-insensitively, which is the canonical empty-field sentinel from `plan-batch.md` and must be exempted. The multi-line form must have each sub-bullet match `r"^\s+-\s+\`[^`]+\`\s*$"` (one backticked path per sub-bullet, no trailing prose).
     - Anomalies to catch (after the `none` exemption):
       - Inline prose alongside a backtick path (e.g. `` `path/a` (used by foo)``).
       - Path with a line-range suffix in backticks (e.g. `` `path/a:55-65` ``).
       - Sub-bullet without backticks (e.g. `  - path/a`).
       - Sub-bullet with multiple backticked paths.
     - For each anomaly emit `{check: "reads-not-backtick-path", batch: <stem>, card: <N or None>, path: <offending text excerpt>, message: <one-line description>}`. Card number is the enclosing `### Card N:` if the bullet sits inside one; None if it sits outside (which is itself a structural error caught by check 2).
     - Tests must include a clean-fixture case for the `none` exemption: a card with `- **Reads:** none` returns `[]` for check 6.
  9. **Check 8 — `all-files-touched-mismatch`.**
     - Look for an `## All Files Touched` heading in the overview. If absent, return no findings for this check (silent skip — the section is optional per the template).
     - If present: parse the bullet list under the heading. Each bullet must be `- \`<path>\``. Build `overview_set: set[str]`.
     - Compute the union of every batch card's `Modifies:` + `Creates:` (use the same helpers — `compute_creates_union` for the Creates side, the new `_parse_modifies_only` from check 5 for the Modifies side; concatenate). Build `cards_set: set[str]`.
     - For each path in `overview_set - cards_set`: emit `{check: "all-files-touched-mismatch", batch: None, card: None, path: <p>, message: f"path '{p}' listed in overview's All Files Touched but not in any card's Modifies: or Creates:"}`.
     - For each path in `cards_set - overview_set`: emit `{check: "all-files-touched-mismatch", batch: None, card: None, path: <p>, message: f"path '{p}' in card Modifies:/Creates: but missing from overview's All Files Touched"}`.
 10. **Tests.** Create `plugins/mill/unit_tests/test-plan-validate.py`. Cases (one test function per check):
     - `test_check_non_existent_path_clean`: build a fixture plan in `tempfile.TemporaryDirectory()` with one batch whose Reads:/Modifies:/Creates: all point at files that exist on disk OR are in `creates_union`. `_plan_validate.run(plan_dir, project_root)` returns `[]`.
     - `test_check_non_existent_path_dirty`: one batch's Reads has `` `nonexistent/path.py` ``. Run returns one error dict with `check="non-existent-path"` and `path="nonexistent/path.py"`.
     - `test_check_card_missing_field_*`: same clean/dirty pattern. Dirty fixture: card omits `Modifies:`. Returns one error with `check="card-missing-field"` and `card=<N>`, `message` mentions "Modifies".
     - `test_check_card_numbering_*`: dirty fixture has cards `[1, 2, 4]` in one batch. Returns one error for the gap at card 4 (or at card 3, depending on framing; test asserts the relevant card numbers and message). Separately: dirty fixture has card 1 in batch a AND card 1 in batch b. Returns two errors with `check="card-numbering"`, attributed to each batch.
     - `test_check_depends_on_unknown_*`: dirty fixture's overview has `depends-on: [non-existent-batch-name]`. Returns one error with `check="depends-on-unknown"`.
     - `test_check_parallel_modifies_overlap_*`: dirty fixture has batches a and b, both with `depends-on: []`, both with `Modifies: \`shared/file.py\``. Returns one error with `check="parallel-modifies-overlap"` and `path="shared/file.py"`. Clean: same shape but b has `depends-on: [a]`, so they are not parallel-eligible — returns `[]`.
     - `test_check_reads_not_backtick_path_*`: dirty fixture has a Reads: bullet `- \`path/a\` (used by foo)`. Returns one error with `check="reads-not-backtick-path"`. Clean: backtick-only bullets — returns `[]`.
     - `test_check_all_files_touched_mismatch_*`: dirty fixture's overview lists `path/extra.py` not in any card's Modifies:/Creates:. Returns one error. Clean: overview omits the section entirely — returns `[]` for this check.
     - `test_run_returns_sorted`: a fixture with errors from multiple checks across multiple batches. Assert the returned list is sorted by `(batch or "", card or 0, check)`.
     - `test_run_no_overview`: empty `plan_dir` (no overview). Returns one error with `check="missing-overview"`.

     Use `_make_overview` and `_make_batch_file` helpers if they exist in `test-review-plan-flow.py`; otherwise add equivalents to `test-plan-validate.py` (do not import private helpers from another test file). Each test creates an isolated tempdir.
 11. **Verify** by running `python plugins/mill/unit_tests/run-all.py`. The new test file is discovered automatically by `run-all.py`'s glob.
- **Commit:** `feat(plan-validate): static plan validator (#10 checks 1-6 + 8) with per-check unit tests`

### Card 12: `millpy-validate-plan.py` — standalone CLI for the validator

- **Reads:**
  - `plugins/mill/scripts/_plan_validate.py`
  - `plugins/mill/scripts/_review_common.py`
  - `plugins/mill/scripts/_paths.py`
  - `plugins/mill/scripts/_active.py`
  - `plugins/mill/scripts/millpy-review-plan.py`
  - `CLAUDE.md`
- **Modifies:** none
- **Creates:**
  - `plugins/mill/scripts/millpy-validate-plan.py`
- **Requirements:**
  1. **Layout.** Match the existing `millpy-review-*.py` shape: module docstring, `from __future__ import annotations`, imports at top of `main`, argparse setup, path resolution, call to backend, JSON output, return code.
  2. **Argparse.** No flags. The CLI auto-discovers slug + plan_dir + project_root from the active task.
  3. **Path resolution.** Resolve the wiki path via `_paths.resolve_wiki_path(_paths.resolve_git_root())` — NOT via the `.millhouse/wiki` junction. CLAUDE.md path invariants are unambiguous: "Scripts MUST resolve to the real wiki repo via `_paths.resolve_wiki_path(git_toplevel)`, never by treating `.millhouse/wiki` (or any junction) as a path." The pre-existing review CLIs (`millpy-review-discussion.py`, `millpy-review-plan.py`, `millpy-review-code.py`) use the junction — that is a pre-existing violation NOT in scope for this task; do not propagate it to a new file. Concretely:

     ```python
     from _paths import resolve_git_root, resolve_wiki_path
     project_root = Path.cwd()
     mill_dir = project_root / ".millhouse"
     wiki_root = resolve_wiki_path(resolve_git_root())
     ```

     Load config via `load_config(wiki_root, mill_dir)` from `_review_common`. Find slug via `find_active_slug(mill_dir)` (`_review_common`). Compute `plan_dir = resolve_path(cfg["paths"]["plan_dir"], slug, wiki_root)` (`_review_common`).
  4. **Invoke backend.** `errors = _plan_validate.run(plan_dir, project_root, wiki_root=wiki_root)`. (No `root` kwarg — let the backend extract it from the overview.)
  5. **JSON envelope on stdout.** Build `summary`: if `errors == []`, summary is `"no findings"`. Else, count unique `batch` values: `n = len(errors); m = len({e["batch"] for e in errors if e["batch"]}); summary = f"{n} finding(s) across {m} batch(es)"` (handle the edge case where every error has `batch is None` — then `m=0` and summary uses that count). Print `json.dumps({"errors": errors, "summary": summary})` on a single line. Return `0` if `errors == []`, else `1`.
  6. **ReviewError handling.** `load_config`, `find_active_slug`, and `_plan_validate.run` all may raise `ReviewError` (from `_review_common`). Wrap ALL THREE in a single `try/except ReviewError` block: on exception, print the message to stderr and return 1. Path resolution (`resolve_git_root`, `resolve_wiki_path`) is allowed to raise its own exception types and should propagate untrapped — those are programmer errors, not user-facing failures the CLI should mask.
  7. **`if __name__ == "__main__":`** block at the bottom invokes `sys.exit(main())`. Mirror the existing review CLIs.
  8. **Verify** by running the CLI from the worktree shell against the current plan dir (`python plugins/mill/scripts/millpy-validate-plan.py`). Expect exit 0 with `{"errors": [], "summary": "no findings"}` (the plan we are running against IS the plan-pre-validator plan; if any genuine finding surfaces it will be a real bug to fix). Then artificially break the plan (e.g., add a bogus path to one card's Reads:) and re-run; expect exit 1 with one error dict; revert the test edit. (No automated unit test for the CLI itself; backend coverage in card 11 is sufficient.)
- **Commit:** `feat(millpy-validate-plan): standalone CLI for the plan pre-validator`

### Card 13: `millpy-review-plan.py` — `--skip-validate` flag + auto-run validator gate

- **Reads:**
  - `plugins/mill/scripts/millpy-review-plan.py`
  - `plugins/mill/scripts/_plan_validate.py`
  - `plugins/mill/scripts/_review_common.py`
- **Modifies:**
  - `plugins/mill/scripts/millpy-review-plan.py`
- **Creates:** none
- **Requirements:**
  1. **Add `--skip-validate` flag.** In `main`, after the existing argparse setup that batch 1 created (with `--max-rounds`, `--holistic-only`, `--no-holistic`), add `parser.add_argument("--skip-validate", action="store_true", help="Bypass the auto pre-review validator. Use only when you know the validator is false-positive on a finding.")`. The flag is independent of the holistic mutually-exclusive group.
  2. **Wire the validator gate.** AFTER path resolution (`project_root`, `mill_dir`, `wiki_root`, `cfg`, `slug`), and BEFORE the existing `try / result = run(...) / print(json) / return 0` block, insert:

     ```python
     if not args.skip_validate:
         from _plan_validate import run as validate_run
         plan_dir = resolve_path(cfg["paths"]["plan_dir"], slug, wiki_root)
         errors = validate_run(plan_dir, project_root, wiki_root=wiki_root)
         if errors:
             n = len(errors)
             m = len({e["batch"] for e in errors if e["batch"]})
             summary = f"{n} finding(s) across {m} batch(es)"
             print(json.dumps({"errors": errors, "summary": summary}))
             return 1
     ```

     Import `resolve_path` from `_review_common` at the top of the file (or keep the existing in-function import block — match whatever style card 1 / batch 1's edits left in place). The `_plan_validate` import stays inside the `if not args.skip_validate:` branch so the LLM-only path does not pay the import cost when the user explicitly skipped validation.
  3. **Update the module docstring** `Flags:` section (or add one if missing) to document `--skip-validate` alongside the batch-1 flags.
  4. **Verify** end-to-end: run `python plugins/mill/scripts/millpy-review-plan.py --help` and confirm `--skip-validate` appears. Run with the current plan dir intact: validator passes, LLM is invoked, JSON-on-stdout matches the existing review-plan envelope. Run with an artificially broken plan (one bogus Reads: path): validator finding emitted, exit 1, no LLM call (verifiable by stub-reviewer call counter or by absence of a new file under reviews_dir). Revert the test edit. Rerun the unit-test suite: `python plugins/mill/unit_tests/run-all.py` — must pass (no test changes here, but the existing suite must remain green).
- **Commit:** `feat(millpy-review-plan): --skip-validate + auto-run pre-validator before LLM`

### Card 14: `mill-plan/SKILL.md` — step 1.5 (validator) with auto-fix mapping + two-pass cap

- **Reads:**
  - `plugins/mill/skills/mill-plan/SKILL.md`
  - `plugins/mill/scripts/_plan_validate.py`
  - `plugins/mill/scripts/millpy-review-plan.py`
- **Modifies:**
  - `plugins/mill/skills/mill-plan/SKILL.md`
- **Creates:** none
- **Requirements:**
  1. **Insert step 1.5** between the existing step 1 (Report) and step 2 (Invoke CLI) in the Phase: Plan Review block. The new step is named `**Step 1.5: pre-review validator gate (auto-run, no round consumed)**`. Body:

     - The CLI auto-runs `_plan_validate` before invoking the LLM. If the validator finds anything, the CLI exits 1 with a JSON envelope on stdout (`{"errors": [...], "summary": "<n> finding(s) across <m> batch(es)"}`). No review file is written; no LLM token is spent; no review round is consumed.
     - On validator-failure exit, mill-plan parses the JSON and applies one mechanical fix per error dict, per the mapping table below. After fixes, mill-plan re-runs `python plugins/mill/scripts/millpy-review-plan.py` (still no round consumed — the validator gate is pre-LLM).
     - **Two-pass cap:** if the validator fails again on the second pass, mill-plan halts with `BLOCKED: plan-validate non-progress` and writes the unresolved errors to the user. Do NOT auto-retry beyond the second pass. The two-pass cap matches the `review.code.self_fix_rounds` self-fix pattern.
     - If `pipeline.skip_validate: true` ever appears in config (currently it does not; this is a future hook), pass `--skip-validate` to the CLI and skip step 1.5 entirely. As of today, mill-plan never passes `--skip-validate`.

  2. **Mapping table.** Inside step 1.5, immediately after the prose, include this table verbatim (markdown table format, exact rendering):

     ```
     | check                          | mechanical fix                                                                                                  |
     | ------------------------------ | ----------------------------------------------------------------------------------------------------------- |
     | non-existent-path              | If the path is a typo of an existing file, correct it. If it is meant to be a Creates: target in this plan, move it from Reads:/Modifies: to Creates: in the appropriate card. If neither applies, the planner intended to read a file that does not exist — halt; this is not mechanically fixable. |
     | card-missing-field             | Add the missing field with a sensible default: Reads: → list the file(s) the requirement names; Modifies: → none if the card creates a new file only; Creates: → none if the card edits an existing file only; Requirements: → restate the card title as a one-sentence requirement; Commit: → derive from the card title using the existing conventional-commit prefix pattern. |
     | card-numbering                 | Renumber cards within the affected batch sequentially starting at the lowest existing number; if the conflict is across batches, re-number the later-batch's cards to start above the earlier batch's max. Update every "card N" reference inside the plan. |
     | depends-on-unknown             | Compare the unknown name against the Batch Index. If it is a typo of an existing entry, correct it. If the dependency genuinely needs a new batch, halt — adding a batch is not a mechanical fix.                          |
     | parallel-modifies-overlap      | If one batch logically depends on the other, add the missing edge to the dependent's depends-on list. If the two batches truly need to write to the same file in parallel, the plan is structurally wrong — halt.        |
     | reads-not-backtick-path        | Re-format the bullet to backtick-only paths; move any inline parenthetical commentary to the card's Requirements: prose. Strip any line-range suffix (e.g. `:55-65`) from the path.                                       |
     | all-files-touched-mismatch     | Update the overview's All Files Touched to match the union of every card's Modifies: + Creates:. (The overview list is derivative; the cards are the source of truth.)                                                |
     | missing-overview               | Halt — the plan is structurally broken, not mechanically fixable.                                                                                                                                                       |
     | batch-index-parse              | Halt — the overview's fenced-yaml block is unparseable; not mechanically fixable.                                                                                                                                        |
     ```

  3. **Note on "halt" rows.** Rows where the fix is "halt" are deliberate: those errors signal a structural planning bug that auto-fixing would mask. The two-pass cap fires for these too (the second pass will produce the same error and trigger halt).
  4. **Re-run after fix.** After applying mechanical fixes for every error in the JSON, mill-plan commits the fix(es) to plan files via `_wiki.write_commit_push(wiki_path, [f"active/{slug}/plan/"], f"mill-plan: validator-fix pass for {slug}")` and re-runs the CLI. The commit message uses `validator-fix` to distinguish it from `plan-fix-r{N}` commits (which are LLM-fix-pass commits).
  5. **Verify** by reading the SKILL.md end-to-end. Confirm that step 1 (report), step 1.5 (validator), step 2 (invoke CLI) read coherently. Confirm step 4a / 4b / 4c (from batch 1, card 9) still reference step 2's JSON-output format unchanged. Run `python plugins/mill/unit_tests/run-all.py` (no new test changes, but the suite must stay green).
- **Commit:** `docs(mill-plan): step 1.5 pre-validator with auto-fix mapping + two-pass cap`

## Batch Tests

`verify: python plugins/mill/unit_tests/run-all.py` runs the full unit test suite, including the new `test-plan-validate.py` from card 11. The batch passes when every test in every test-`<name>`.py file passes.

CLI smoke: after card 12 lands, run `python plugins/mill/scripts/millpy-validate-plan.py` against the active plan dir and confirm it returns `{"errors": [], "summary": "no findings"}` exit 0 (the plan as-shipped should validate cleanly). After card 13 lands, run `python plugins/mill/scripts/millpy-review-plan.py --help` and confirm `--skip-validate` appears alongside the flags batch 1 added. After card 14 lands, read `mill-plan/SKILL.md` end-to-end and confirm the renumbering across step 1 → step 1.5 → step 2 → step 4a/4b/4c reads cleanly.

End-to-end smoke (manual, off the test suite): run `python plugins/mill/scripts/millpy-review-plan.py` against the current plan dir. Validator passes (clean plan), LLM is invoked, the existing review flow runs to completion. Then artificially break the plan (e.g., add `` `nonexistent/file.py` `` to one card's Reads:), re-run the same command. Validator fires, exits 1 with the JSON envelope, the LLM is NOT invoked (no new review file under `reviews_dir`). Revert the test edit. This smoke loop covers the full integration path the unit tests cannot exercise.
