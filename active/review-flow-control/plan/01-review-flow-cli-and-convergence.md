# Batch: review-flow-cli-and-convergence

```yaml
task: 9 — par-C — Round-cap CLI + konvergensregel + pre-validator (conflicts with 10)
batch: review-flow-cli-and-convergence
cards: 10
verify: python plugins/mill/unit_tests/run-all.py
depends-on: []
```

## Batch Scope

This batch delivers every CLI flag, every backend kwarg, the skip-approved-batches optimisation, and every SKILL.md edit needed for the convergence rule to take effect. It is one batch because the changes are tightly coupled at the API surface (the CLI scripts, the backend `run()` signatures, and the JSON contract surfaced to mill-plan all change together) and splitting would force two intermediate states with broken signatures or stale skill prose.

The external interface batch 2 consumes from this batch: (a) `_load_root_from_overview` lives in `_review_common.py` (importable from any peer `_*.py`), (b) `millpy-review-plan.py` already supports the new kwargs and the JSON schema, so batch 2 only has to add `--skip-validate` and the validator import. The card numbering is global: cards 1–10 belong to this batch.

Batch-local decisions that differ from `## Shared Decisions` in the overview: none — every applicable decision in the overview is binding here.

## Cards

### Card 1: `_review_common.py` — relocate `_load_root_from_overview`, add `parse_blocking_count`, add `blocking_count` to `ReviewResult`

- **Reads:**
  - `plugins/mill/scripts/_review_common.py`
  - `plugins/mill/scripts/_review_plan.py`
  - `plugins/mill/scripts/_review_code.py`
  - `plugins/mill/unit_tests/test-review-common.py`
  - `plugins/mill/templates/review-output.schema.md`
  - `plugins/mill/templates/review-plan-batch.md`
  - `plugins/mill/templates/review-discussion.md`
- **Modifies:**
  - `plugins/mill/scripts/_review_common.py`
  - `plugins/mill/scripts/_review_plan.py`
  - `plugins/mill/scripts/_review_code.py`
  - `plugins/mill/unit_tests/test-review-common.py`
- **Creates:** none
- **Requirements:**
  1. **Relocate `_load_root_from_overview`.** Cut the function `_load_root_from_overview(overview_path: Path) -> str | None` (and any module-level `import yaml` line it relies on if not already present) from `_review_plan.py` and paste it into `_review_common.py`. Place it under the existing helper section after `resolve_existing_paths`. The signature, docstring, body, and behaviour are unchanged. In `_review_plan.py`, replace the function definition with `from _review_common import _load_root_from_overview` (added next to the other `_review_common` import) and remove the local definition. In `_review_code.py`, change the existing import line `from _review_plan import _load_root_from_overview` to `from _review_common import _load_root_from_overview`.
  2. **Add `parse_blocking_count`.** Add a new helper `parse_blocking_count(raw_output: str, *, severity: str) -> int` to `_review_common.py`. Place it directly after `parse_verdict`. Implementation: compile a regex `re.compile(r"^###\s+\[" + re.escape(severity) + r"\]\s+", re.MULTILINE)` and return `len(pattern.findall(raw_output))`. The keyword-only `severity` argument is required (no default). Add to the module docstring's public-API listing after `parse_verdict()` with a one-line description: `parse_blocking_count() — count "### [<severity>]" headings in review output`.
  3. **Add `blocking_count` field to `ReviewResult`.** Edit the `@dataclass` definition: add `blocking_count: int = 0` after the existing `reviews` field. Update `to_dict()` to include `"blocking_count": self.blocking_count`. Position the new key in the dict between `"verdict"` and `"reviews"` so the JSON output reads `type → round → verdict → blocking_count → reviews`.
  4. **Update `test-review-common.py`.** Add a new test block after the existing `parse_verdict` tests (or alongside them, mirroring the placement of `parse_verdict` in the source). Cases:
     - `parse_blocking_count("", severity="BLOCKING") == 0`
     - `parse_blocking_count("# Review\n\n## Findings\n\n### [BLOCKING] foo\n", severity="BLOCKING") == 1`
     - Two BLOCKINGs and one NIT: `### [BLOCKING] one\n### [BLOCKING] two\n### [NIT] three\n` → `severity="BLOCKING"` returns 2, `severity="NIT"` returns 1.
     - Discussion-style: `### [GAP] missing edge case\n### [NOTE] minor\n` with `severity="GAP"` returns 1.
     - Severity match is case-sensitive: `### [blocking] foo\n` with `severity="BLOCKING"` returns 0.
     - Heading at start of line only: a line `text ### [BLOCKING] foo\n` (the marker is mid-line) returns 0.
     - Add an `import_test` to confirm `_load_root_from_overview` is importable from `_review_common`: `from _review_common import _load_root_from_overview` works (no AttributeError); do NOT exercise its behaviour here — that stays covered by the existing `test-review-plan-flow.py` cases that read overview files indirectly.
  5. **Verify** by running `python plugins/mill/unit_tests/run-all.py`. All tests pass.
- **Commit:** `refactor(review-common): relocate _load_root_from_overview + add parse_blocking_count + ReviewResult.blocking_count`

### Card 2: `_review_discussion.py` — accept `max_rounds` kwarg + populate `blocking_count`

- **Reads:**
  - `plugins/mill/scripts/_review_discussion.py`
  - `plugins/mill/scripts/_review_common.py`
  - `plugins/mill/unit_tests/test-review-discussion-flow.py`
- **Modifies:**
  - `plugins/mill/scripts/_review_discussion.py`
  - `plugins/mill/unit_tests/test-review-discussion-flow.py`
- **Creates:** none
- **Requirements:**
  1. **Add `max_rounds` kwarg.** Change the `run` signature to `def run(cfg, slug, mill_dir, wiki_root, project_root, *, max_rounds: int | None = None) -> ReviewResult:`. The keyword-only marker `*,` matters — the call sites pass it by keyword. Inside `run`, replace the `max_rounds = cfg["review"]["discussion"]["rounds"]` line with `max_rounds = max_rounds if max_rounds is not None else cfg["review"]["discussion"]["rounds"]`. The cap-check downstream is unchanged.
  2. **Populate `blocking_count`.** Import `parse_blocking_count` from `_review_common`. After the verdict is parsed (`verdict = parse_verdict(raw)`), add `blocking_count = parse_blocking_count(raw, severity="GAP")`. Pass `blocking_count=blocking_count` to the `ReviewResult(...)` constructor at the end of the function.
  3. **Tests.** Extend `test-review-discussion-flow.py` with two new cases:
     - `max_rounds` override: build a fixture where `reviews_dir` already contains 2 discussion-review files. Without the kwarg, calling `run(cfg, ...)` with `cfg["review"]["discussion"]["rounds"] == 2` raises `ReviewError` ("Round 3 exceeds max 2 …"). With `max_rounds=5`, the same call succeeds (stub reviewer returns APPROVE) and writes a round-3 file.
     - `blocking_count` populated: stub reviewer returns a raw text with two `### [GAP]` headings. The returned `ReviewResult.blocking_count == 2`. Stub reviewer returns text with zero GAPs: `blocking_count == 0`.
     - Use the existing `_make_discussion_fixture` (or its equivalent) helper pattern; if no equivalent exists, add a small inline helper that writes a `discussion.md` and a `status.md` into the wiki fixture path.
  4. **Verify** by running `python plugins/mill/unit_tests/run-all.py`.
- **Commit:** `feat(review-discussion): max_rounds kwarg + populate blocking_count`

### Card 3: `_review_code.py` — accept `max_rounds` kwarg + populate `blocking_count`

- **Reads:**
  - `plugins/mill/scripts/_review_code.py`
  - `plugins/mill/scripts/_review_common.py`
  - `plugins/mill/unit_tests/test-review-code-flow.py`
- **Modifies:**
  - `plugins/mill/scripts/_review_code.py`
  - `plugins/mill/unit_tests/test-review-code-flow.py`
- **Creates:** none
- **Requirements:**
  1. **Add `max_rounds` kwarg.** Insert `max_rounds: int | None = None` into the `run` signature directly before the existing `batch_name=None, extra_files=None` keyword-only block (after the existing `*,` marker). Replace `max_rounds = cfg["review"]["code"]["rounds"]` with `max_rounds = max_rounds if max_rounds is not None else cfg["review"]["code"]["rounds"]`.
  2. **Populate `blocking_count`.** Import `parse_blocking_count` from `_review_common`. After the verdict is parsed (post-NEED_CONTEXT-retry handling — i.e., wherever the final `verdict = parse_verdict(raw)` sits before the `write_review_file` call), add `blocking_count = parse_blocking_count(raw, severity="BLOCKING")`. Pass `blocking_count=blocking_count` to the `ReviewResult(...)` constructor.
  3. **Tests.** Extend `test-review-code-flow.py` with two cases mirroring card 2:
     - `max_rounds` override: fixture with `reviews_dir` containing 3 code-review files for `batch_name="foo"`. With `cfg["review"]["code"]["rounds"] == 3`, `run(cfg, ..., batch_name="foo")` raises ReviewError on round 4. With `max_rounds=5`, the call succeeds.
     - `blocking_count` populated: stub reviewer returns text with three `### [BLOCKING]` headings → `ReviewResult.blocking_count == 3`. Zero BLOCKINGs → 0.
  4. **Verify** by running `python plugins/mill/unit_tests/run-all.py`.
- **Commit:** `feat(review-code): max_rounds kwarg + populate blocking_count`

### Card 4: `_review_plan.py` — skip-approved scan + carryforward synthesis

- **Reads:**
  - `plugins/mill/scripts/_review_plan.py`
  - `plugins/mill/scripts/_review_common.py`
  - `plugins/mill/unit_tests/test-review-plan-flow.py`
- **Modifies:**
  - `plugins/mill/scripts/_review_plan.py`
  - `plugins/mill/unit_tests/test-review-plan-flow.py`
- **Creates:** none
- **Requirements:**
  1. **Add `_scan_approved_batches` helper.** Add a private helper above `run` in `_review_plan.py`:

     ```python
     def _scan_approved_batches(reviews_dir: Path) -> dict[str, dict]:
         """Scan reviews_dir for plan-batch reviews; return {stem: carryforward_entry} for approved batches.

         For each unique batch stem found via RE_BATCH (with type=='plan'),
         find the file with the highest round number, parse its verdict, and
         if APPROVE, build a carryforward dict to splice into reviews[].
         RE_SIMPLE is checked first per file to avoid mis-attributing a plan-
         holistic review to a batch.
         """
     ```

     Implementation: if `reviews_dir` does not exist, return `{}`. Iterate `reviews_dir.iterdir()` filtering to files. For each file, check `RE_SIMPLE` first — if it matches, skip. Otherwise check `RE_BATCH`; if it matches with `m.group("type") == "plan"`, group by `m.group("batch")`. Within each batch group, pick the file with the highest `int(m.group("n"))`. Read the file (`raw = path.read_text(encoding="utf-8")`), parse the verdict via `parse_verdict(raw)` from `_review_common`. If verdict is `APPROVE`, build `{"scope": batch, "round": n, "verdict": "APPROVE", "file": str(path), "session_id": None}` and add to the result dict. If `parse_verdict` raises (malformed file), silently skip that batch (treat as "not yet approved" so the next round re-reviews; print a `[_review_plan] warn: could not parse verdict in {path.name}; will re-review` to stderr).
  2. **Wire the scan into `run`.** Inside `run`, immediately after computing `batch_files` and BEFORE the per-batch ThreadPoolExecutor block, call `approved_carry = _scan_approved_batches(reviews_dir)`. Filter `batch_files` to drop entries whose `stem` is in `approved_carry`: `batch_files_to_review = [b for b in batch_files if b.stem not in approved_carry]`. Print to stderr: `[_review_plan] skipping {len(approved_carry)} already-approved batch(es): {sorted(approved_carry.keys())}` whenever `approved_carry` is non-empty.
  3. **Use the filtered list.** Where the existing code submits to ThreadPoolExecutor `for batch_path in batch_files`, change to `for batch_path in batch_files_to_review`. Where the code re-sorts `reviews` by `order`, the `order` dict still uses the FULL `batch_files` (not the filtered list) so carryforward entries sort correctly into their canonical positions. After the executor block (and before the holistic block), append carryforward entries: `for stem, entry in approved_carry.items(): reviews.append(entry)` then re-sort `reviews` by the full-batch-list `order`.
  4. **Edge case — all batches approved.** If `batch_files_to_review` is empty (every per-batch already approved in a prior round), skip the ThreadPoolExecutor block entirely (do not submit zero futures — the existing `if batch_files:` guard already handles `batch_files == []` but now we need a similar guard on the filtered list). Holistic still runs every round per the existing flow.
  5. **Tests.** Extend `test-review-plan-flow.py` with three new cases. **Critical fixture detail:** review filenames embed the full batch stem (matching the real-world output of `write_review_file(..., scope=batch_path.stem)` and the regex `RE_BATCH`). For batch files `01-a.md`, `02-b.md`, `03-c.md` the prior-round review files are `<ts>-plan-review-01-a-r1.md`, `<ts>-plan-review-02-b-r1.md`, `<ts>-plan-review-03-c-r1.md`. `RE_BATCH.match(name).group("batch")` then yields `"01-a"` etc., matching `batch_path.stem`. Failing to use the full stem makes `approved_carry.keys()` disjoint from the stem set and the skip filter never hits — every test in this card silently regresses to a no-skip baseline.
     - **Skip-approved happy path:** fixture with three batches `01-a.md`, `02-b.md`, `03-c.md`. Pre-write to `reviews_dir`: `<ts>-plan-review-01-a-r1.md` (verdict=APPROVE), `<ts>-plan-review-02-b-r1.md` (verdict=REQUEST_CHANGES), `<ts>-plan-review-03-c-r1.md` (verdict=APPROVE). Stub reviewer is configured to return APPROVE. Run plan review. Assert: stub reviewer fired exactly twice (once for batch `02-b`, once for holistic — NOT for `01-a` or `03-c`). The returned `ReviewResult.reviews` has 4 entries: synthesized APPROVE for `01-a`, fresh APPROVE for `02-b`, synthesized APPROVE for `03-c`, fresh APPROVE for holistic. Carry entries have `session_id is None`; fresh entries have non-None session_ids from the stub.
     - **All approved + holistic re-runs:** all three batches approved in r1 (full-stem review filenames per above). Run again. Assert: stub reviewer fired exactly once (for holistic). Reviews has 4 entries (3 carry + 1 fresh holistic).
     - **Malformed prior review file:** pre-write `<ts>-plan-review-01-a-r1.md` with the literal text `not a yaml block at all`. The scan must NOT crash and must include batch `01-a` in the to-review list (treated as not-approved). Stub reviewer fires for `01-a`, `02-b`, `03-c`, and holistic.
     - Use `_reviewer_test_stub` for the stub reviewer; configure it via the existing pattern that the other plan-flow tests already use.
  6. **Verify** by running `python plugins/mill/unit_tests/run-all.py`.
- **Commit:** `feat(review-plan): skip already-approved batches across rounds with carryforward synthesis`

### Card 5: `_review_plan.py` — `max_rounds`, `holistic_only`, `no_holistic` kwargs + populate aggregate `blocking_count`

- **Reads:**
  - `plugins/mill/scripts/_review_plan.py`
  - `plugins/mill/scripts/_review_common.py`
  - `plugins/mill/unit_tests/test-review-plan-flow.py`
- **Modifies:**
  - `plugins/mill/scripts/_review_plan.py`
  - `plugins/mill/unit_tests/test-review-plan-flow.py`
- **Creates:** none
- **Requirements:**
  1. **Add three kwargs.** Change the `run` signature to:

     ```python
     def run(
         cfg, slug, mill_dir, wiki_root, project_root,
         *,
         max_rounds: int | None = None,
         holistic_only: bool = False,
         no_holistic: bool = False,
     ) -> ReviewResult:
     ```

     Validate: if `holistic_only and no_holistic`: raise `ReviewError("--holistic-only and --no-holistic are mutually exclusive")`. Replace `max_rounds = cfg["review"]["plan"]["rounds"]` with `max_rounds = max_rounds if max_rounds is not None else cfg["review"]["plan"]["rounds"]`. Pass `max_rounds` through to `_review_one_batch` exactly as before (the parameter name is already `max_rounds` in that function — no signature change needed there beyond the value source).
  2. **Implement `holistic_only` and `no_holistic` gating.**
     - When `holistic_only is True`: skip the ENTIRE per-batch ThreadPoolExecutor block (and the skip-approved scan that precedes it from card 4). `reviews` starts empty; only the holistic block contributes entries. The skip-approved scan is bypassed because the per-batch loop is bypassed — no need to compute it.
     - When `no_holistic is True`: skip the holistic block entirely. The per-batch ThreadPoolExecutor (with skip-approved logic) runs normally; carryforward entries are appended; the holistic block does NOT execute. Note: existing behaviour already skips the holistic block when `cfg["review"]["plan"].get("holistic") is None`; the new flag is an INVOCATION-LEVEL skip that overrides config.
     - When neither flag is set: existing flow (per-batch + holistic) runs as today, with the skip-approved scan from card 4.
  3. **Populate `blocking_count`.** Import `parse_blocking_count` from `_review_common`. Every call site that builds a review-entry dict computes `blocking_count = parse_blocking_count(raw, severity="BLOCKING")` from the final `raw` and adds `"blocking_count": blocking_count` to the dict. The exhaustive list of branches: (a) `_review_one_batch` success branch; (b) `_review_one_batch` NEED_CONTEXT-with-resolvable-paths retry branch; (c) holistic block success branch (verdict was APPROVE / REQUEST_CHANGES from first call); (d) holistic block NEED_CONTEXT-with-resolvable-paths retry branch (after second `parse_verdict(raw)`); (e) **holistic block NEED_CONTEXT-without-resolvable-paths branch (when `missing_paths` is empty list and the original NEED_CONTEXT verdict propagates)** — this branch was previously omitted from the spec but writes a review entry too and must include the key for consistency. Carryforward entries from card 4 set `blocking_count` to 0 (no findings this round). Error entries (`verdict: ERROR`, including the LLM-error retry-failure path) set `blocking_count` to 0 too.

     At the end of `run`, when constructing the `ReviewResult`, sum across `reviews`: `aggregate_blocking = sum(r.get("blocking_count", 0) for r in reviews)`. Pass `blocking_count=aggregate_blocking` to the `ReviewResult(...)` constructor.
  4. **Tests.** Extend `test-review-plan-flow.py` with three cases:
     - **`holistic_only=True`:** fixture with two batches; stub returns APPROVE. Call `run(..., holistic_only=True)`. Assert stub fired exactly once (holistic). `reviews` has 1 entry. No skip-approved scan happened (which is impossible to assert directly; satisfied by behaviour: the stub fires only for holistic).
     - **`no_holistic=True`:** fixture with two batches; stub returns APPROVE. Call `run(..., no_holistic=True)`. Assert stub fired twice (per-batch only). `reviews` has 2 entries.
     - **Mutual exclusion:** `run(..., holistic_only=True, no_holistic=True)` raises `ReviewError`.
     - **Aggregate `blocking_count`:** stub returns text with two `### [BLOCKING]` for batch a and one `### [BLOCKING]` for batch b and zero for holistic. `ReviewResult.blocking_count == 3`.
     - **`max_rounds` override:** mirror card 2/3's pattern but for plan: fixture with reviews_dir at round 3 of config max 3; without override `run` raises ReviewError; with `max_rounds=5` the call succeeds.
  5. **Verify** by running `python plugins/mill/unit_tests/run-all.py`.
- **Commit:** `feat(review-plan): max_rounds + holistic_only + no_holistic kwargs; aggregate blocking_count`

### Card 6: `millpy-review-discussion.py` — `--max-rounds` flag

- **Reads:**
  - `plugins/mill/scripts/millpy-review-discussion.py`
  - `plugins/mill/scripts/_review_discussion.py`
- **Modifies:**
  - `plugins/mill/scripts/millpy-review-discussion.py`
- **Creates:** none
- **Requirements:**
  1. **Add argparse flag.** In `main`, add `parser.add_argument("--max-rounds", type=int, default=None, help="Override review.discussion.rounds for this invocation. Default: use config value.")` before `parser.parse_args(argv)`. Capture the parsed result into `args = parser.parse_args(argv)`.
  2. **Pass to `run`.** Change the `run(cfg, slug, mill_dir, wiki_root, project_root)` call to `run(cfg, slug, mill_dir, wiki_root, project_root, max_rounds=args.max_rounds)`.
  3. **Update the module docstring** to document the new flag (alphabetical order in the `Flags:` section if one exists; if not, add a `Flags:` section modelled on `millpy-review-code.py`'s docstring).
  4. **Verify** by running `python plugins/mill/scripts/millpy-review-discussion.py --help` from a worktree shell — output lists `--max-rounds` with the help text. (No new unit test; behaviour is covered by card 2's `max_rounds` test on `run`.)
- **Commit:** `feat(millpy-review-discussion): --max-rounds CLI override`

### Card 7: `millpy-review-plan.py` — `--max-rounds`, `--holistic-only`, `--no-holistic` flags

- **Reads:**
  - `plugins/mill/scripts/millpy-review-plan.py`
  - `plugins/mill/scripts/_review_plan.py`
- **Modifies:**
  - `plugins/mill/scripts/millpy-review-plan.py`
- **Creates:** none
- **Requirements:**
  1. **Add `--max-rounds`.** Same pattern as card 6.
  2. **Add `--holistic-only` / `--no-holistic` as mutually exclusive group.** Use argparse's `add_mutually_exclusive_group()`:

     ```python
     scope_group = parser.add_mutually_exclusive_group()
     scope_group.add_argument("--holistic-only", action="store_true",
         help="Skip per-batch reviews; run only the holistic plan review.")
     scope_group.add_argument("--no-holistic", action="store_true",
         help="Skip the holistic plan review; run per-batch reviews only.")
     ```

     Argparse prints a usage error and exits 2 if both flags are supplied — that is the desired behaviour.
  3. **Pass to `run`.** Change the `run(...)` call to `run(cfg, slug, mill_dir, wiki_root, project_root, max_rounds=args.max_rounds, holistic_only=args.holistic_only, no_holistic=args.no_holistic)`.
  4. **Update the module docstring** to document all three new flags.
  5. **Verify** by running `python plugins/mill/scripts/millpy-review-plan.py --help` — output lists all three flags. No new unit test (covered by card 5's `holistic_only` / `no_holistic` / `max_rounds` tests on `run`).
- **Commit:** `feat(millpy-review-plan): --max-rounds + --holistic-only/--no-holistic CLI flags`

### Card 8: `millpy-review-code.py` — `--max-rounds` flag

- **Reads:**
  - `plugins/mill/scripts/millpy-review-code.py`
  - `plugins/mill/scripts/_review_code.py`
- **Modifies:**
  - `plugins/mill/scripts/millpy-review-code.py`
- **Creates:** none
- **Requirements:**
  1. **Add `--max-rounds`.** Same pattern as card 6. Insert the new argument after the existing `--extra-file` argument so flags are grouped logically (existing flags, then the round-cap override).
  2. **Pass to `run`.** Add `max_rounds=args.max_rounds` to the existing keyword-only block in the `run(...)` call (alongside `batch_name=args.batch, extra_files=extra_files`).
  3. **Update the module docstring** `Flags:` section.
  4. **Verify** by running `python plugins/mill/scripts/millpy-review-code.py --help`.
- **Commit:** `feat(millpy-review-code): --max-rounds CLI override`

### Card 9: `mill-plan/SKILL.md` — convergence rule + non-progress check fix

- **Reads:**
  - `plugins/mill/skills/mill-plan/SKILL.md`
  - `plugins/mill/skills/mill-receiving-review/SKILL.md`
- **Modifies:**
  - `plugins/mill/skills/mill-plan/SKILL.md`
- **Creates:** none
- **Requirements:**
  1. **Update step 4 (`On APPROVE`)** to include the convergence-rule equivalent path. Replace the existing step 4 block with the following structure (preserving the existing code-fence style and indentation):

     - **4a.** On `APPROVE` (verdict from JSON): set overview frontmatter `approved: true`, append `plan-review-r{N}` to status timeline, commit+push, break loop → Handoff.
     - **4b.** On `REQUEST_CHANGES` AND `blocking_count == 0` (the JSON's top-level field): the round produced only NITs. Apply NIT fixes per the `mill-receiving-review` Decision Tree (no different from regular fix-pass), write the fixer report at `<WIKI_PATH>/active/<slug>/reviews/<YYYYMMDD-HHMMSS>-plan-fix-r<N>.md`, append `plan-fix-r{N}` to status timeline, set overview frontmatter `approved: true`, commit+push (single commit covering plan + reviews + status), break loop → Handoff. Do NOT run round N+1. **Rationale comment in the SKILL.md (one line):** "0-BLOCKING means the planner and reviewer have converged; further rounds only churn cosmetic NITs."
  2. **Renumber the existing step 5 (`On REQUEST_CHANGES`) as step 4c** — it handles the case where `verdict == REQUEST_CHANGES` AND `blocking_count > 0`. The body is unchanged from today's step 5.
  3. **Update step 6 (Non-progress check).** Insert at the start of the existing prose: "**Skip this check when the latest round's `## Pushed Back` section is empty.** Empty Pushed Back means the planner addressed every finding cleanly — that is convergence, not non-progress. The check only fires when both rounds have a non-empty Pushed Back AND the title set is identical." Keep the existing prose about halting with `BLOCKED: Plan review non-progress round {N}`.
  4. **Update step 7 (Max-rounds escape) compute-prompt.** Replace `{M} BLOCKING findings remain unresolved` with `{M} BLOCKING findings remain unresolved (blocking_count from latest round's review JSON)`. Confirm `{M}` source: it is `result["blocking_count"]` from the most recent CLI invocation, NOT a manually re-counted value. Update the recommendation logic in the SKILL.md prose: "if `blocking_count` was 0 in the latest round, this prompt should not have fired — verify step 4b logic before recommending."
  5. **Verify** by reading the file end-to-end and confirming the renumbering is consistent (no stale `step 5 → step 6 → step 7` references in surrounding prose). Run `python plugins/mill/unit_tests/run-all.py` (no test changes here, but the existing suite must still pass — there are no SKILL.md-content unit tests).
- **Commit:** `docs(mill-plan): 0-BLOCKING convergence rule + non-progress empty-Pushed-Back fix`

### Card 10: `mill-receiving-review/SKILL.md` — NIT-not-optional + `mill-start/SKILL.md` — drop `--slug`/`--round` flags

- **Reads:**
  - `plugins/mill/skills/mill-receiving-review/SKILL.md`
  - `plugins/mill/skills/mill-start/SKILL.md`
- **Modifies:**
  - `plugins/mill/skills/mill-receiving-review/SKILL.md`
  - `plugins/mill/skills/mill-start/SKILL.md`
- **Creates:** none
- **Requirements:**
  1. **`mill-receiving-review/SKILL.md`** — append a new bullet to the "Forbidden Dismissals" list. The existing list ends with `- "Future task will handle this"`. Insert the new bullet at the END of the list:

     `- **NITs are not optional.** A finding marked \`[NIT]\` is fixed under the default rule. The only escape is the same Decision Tree (factually wrong / breaks existing functionality / conflicts with documented design / destabilizes other work).`

     Use literal markdown bold + backticks as shown. Do NOT change any other section of the file.
  2. **`mill-start/SKILL.md`** — locate the `### Phase: Discussion Review` block. Inside the bash invocation example (currently `python plugins/mill/scripts/millpy-review-discussion.py \\\n    --slug <slug> \\\n    --round <N>`), drop the two `\` continuation lines and the `--slug <slug>` / `--round <N>` arguments. The result is a single line: `python plugins/mill/scripts/millpy-review-discussion.py`. Match the bash code-block formatting used elsewhere in the file (no trailing whitespace inside the fence).

     Below the bash block, the prose `The script writes the review file under …` is unchanged. The phrase `The script writes the review file under <WIKI_PATH>/active/<slug>/reviews/` already implies auto-discovery; no extra prose is needed here. Update the JSON-shape description to match the actual `ReviewResult.to_dict()` envelope (which has `reviews[0].file`, NOT a top-level `review_file` key — the existing prose used a simplified-but-incorrect shape that this card corrects in addition to adding the new field). Replace the existing `prints a one-line JSON summary: ...` line with: `prints a one-line JSON summary: \`{"type": "discussion", "round": <int>, "verdict": "APPROVE" | "GAPS_FOUND", "blocking_count": <int>, "reviews": [{"scope": "holistic", "verdict": ..., "file": "<abs-path>", "session_id": "<id>"}]}\`.` This is the literal shape `ReviewResult.to_dict()` emits as of card 1 (with `blocking_count` added). Do NOT use the simplified `review_file` shape — there is no top-level `review_file` key in any envelope the CLIs emit.
  3. **Verify** by reading both files end-to-end and running `python plugins/mill/unit_tests/run-all.py`.
- **Commit:** `docs(skills): NITs-not-optional in mill-receiving-review; drop --slug/--round from mill-start prose`

## Batch Tests

`verify: python plugins/mill/unit_tests/run-all.py` runs every `test-*.py` under `plugins/mill/unit_tests/`. The new and extended tests for this batch live in `test-review-common.py` (parse_blocking_count cases, _load_root_from_overview import sanity), `test-review-discussion-flow.py` (max_rounds override + blocking_count populated), `test-review-code-flow.py` (max_rounds override + blocking_count populated), and `test-review-plan-flow.py` (skip-approved + carryforward + holistic_only + no_holistic + max_rounds + aggregate blocking_count). The batch passes when every test passes; any regression in any unit test halts the implementer until fixed.

CLI smoke (manual, not part of `verify`): after card 6/7/8 land, the implementer should run `python plugins/mill/scripts/millpy-review-{discussion,plan,code}.py --help` once each and confirm the new flags appear with sensible help text. This is documentation hygiene, not a test gate.
