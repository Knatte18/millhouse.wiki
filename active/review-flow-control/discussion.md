# Discussion: 9 — par-C — Round-cap CLI + konvergensregel + pre-validator (conflicts with 10)

```yaml
task: 9 — par-C — Round-cap CLI + konvergensregel + pre-validator (conflicts with 10)
slug: review-flow-control
status: discussing
parent: main
```

## Problem

The plan-review flow has three operational frictions that compound across runs. **Round-cap is config-only** (#4, #59, #64): once `review.discussion.rounds` / `review.plan.rounds` is hit, the only way to run another round is to edit `.millhouse/config.local.yaml` and revert. **The review loop has no convergence rule** (#6): when a round produces only NITs (no BLOCKINGs) the frontend keeps looping until the cap, accumulating cosmetic noise as later rounds re-classify previously-fixed bullets. The concrete `merge-abandon-inplace` run cited in the issue burned ~1,939s across 4 rounds where round 1 already had 0 BLOCKINGs after fix. **There is no pre-review validator** (#10): every mechanical NIT (missing field, broken `depends-on`, non-existent backtick path) costs 5–10 minutes of LLM time per round. There are also two satellite issues: the non-progress check in `mill-plan/SKILL.md` mis-fires when both rounds have empty `## Pushed Back` (#66 — empty-set equality is a "we fixed everything" signal, not a "we are stuck" signal), and `_review_plan.run()` re-reviews already-APPROVE'd batches every round (2026-04-28 finding — N×R reviews scaling linearly with rounds even when most batches converged early). The proposal explicitly bundles these because they all touch the same surface (`_review_plan.run`, `_review_common.py`, mill-plan SKILL.md) and serial round-trips would force three separate plans and three separate reviews on the same code path.

The mill-start SKILL.md prescribes `--slug <slug>` and `--round <N>` flags on `millpy-review-discussion.py` that the CLI's argparse rejects (#59 was the third sighting; #64 the fourth). Every operator hits this on first use. Same fix-shape lives in this task.

## Scope

**In:**

- New `--max-rounds N` CLI flag on `millpy-review-discussion.py`, `millpy-review-plan.py`, `millpy-review-code.py` — overrides `review.<type>.rounds` for a single invocation. Threaded into each backend's `run()` as an explicit `max_rounds: int | None = None` kwarg.
- New `--holistic-only` and `--no-holistic` CLI flags on `millpy-review-plan.py` (mutually exclusive). Threaded into `_review_plan.run()` as kwargs.
- New `--skip-validate` CLI flag on `millpy-review-plan.py` — bypass the auto-validator for a single invocation.
- New `parse_blocking_count(raw_output: str) -> int` in `_review_common.py`. Counts `### [BLOCKING]` headings in plan/code review output and `### [GAP]` headings in discussion review output (single function, scope-aware on heading label).
- New `blocking_count: int` field on `ReviewResult` (sum across `reviews[]` for plan; single value for discussion/code).
- Skip-already-approved logic in `_review_plan.run()`: scan `reviews_dir`, find the highest-numbered review file per batch stem, parse its verdict via `parse_verdict`. Per-batch reviews fire only for stems whose last verdict was not `APPROVE`. Holistic always runs each round.
- 0-BLOCKING convergence rule documented in `mill-plan/SKILL.md` Phase: Plan Review.
- Non-progress check fix in `mill-plan/SKILL.md`: skip the identical-Pushed-Back check when the latest round's Pushed Back is empty.
- Strengthened `mill-receiving-review/SKILL.md`: explicit "NITs are not optional" entry under Forbidden Dismissals.
- Pre-review validator: new `_plan_validate.py` helper + new `millpy-validate-plan.py` CLI. Validator covers checks #1–#6 + #8 from issue #10. Auto-runs from `millpy-review-plan.py` before the LLM is invoked; validator findings short-circuit the LLM call and exit non-zero with a JSON report.
- Fix `mill-start/SKILL.md` Phase: Discussion Review — drop the `--slug <slug>` and `--round <N>` lines that argparse rejects.
- Unit tests for every new helper, every new CLI flag, the skip-approved scan, and per-check validator coverage.

**Out:**

- No `--slug`/`--round` flags added to the CLI scripts (auto-discovery is correct; SKILL.md is the documentation bug).
- No mtime / checksum tracking for skip-approved (accepted trade-off: cross-batch ripple effects can miss approved batches; flagged as a known limitation in the design).
- No skip-approved logic in `_review_code.run()` — code review is invoked once per (batch, round) by mill-go, the orchestrator already decides not to re-fire approved batches.
- No `--no-holistic` / `--holistic-only` flags on `millpy-review-code.py` — the existing `--batch <name>` already serves the same purpose for code review.
- No "test coverage" check (#10 issue list item #7) — too judgement-heavy to mechanize; the LLM reviewer is the right place for that.
- No retroactive recompute of blocking_count from old review files — only forward-going.
- No new state file in `plan_dir/.review-state.json`. Skip-approved is purely filesystem-derived from existing review files.
- No changes to `_reviewer_*.py` modules or LLM-provider wrappers (the reviewer's verdict semantics are unchanged; only the frontend's interpretation is enriched).
- No changes to existing review templates (`review-plan-batch.md`, etc.) — the `### [BLOCKING]` heading convention is already there.

## Decisions

### `--max-rounds` passthrough mechanism

- Decision: Each `run()` function in `_review_discussion.py`, `_review_plan.py`, `_review_code.py` gains an explicit `max_rounds: int | None = None` kwarg. When `None`, fall back to `cfg["review"][type]["rounds"]`. The CLI scripts pass the parsed `--max-rounds` value (or `None` if the flag wasn't supplied) directly.
- Rationale: Mutating `cfg` in the CLI entry point would ripple through `cfg["review"][type]["rounds"]` for any downstream code that reads it within `run()`, making test isolation harder and the contract implicit. An explicit kwarg is testable in isolation and self-documenting.
- Rejected: Mutating `cfg["review"][type]["rounds"]` in the CLI script before calling `run()` (implicit, harder to test, mutates shared state).

### Skip-approved batches: filesystem scan, no state file

- Decision: In `_review_plan.run()`, before launching per-batch reviews, scan `reviews_dir` for files matching `RE_BATCH` with `m.group("type") == "plan"`. For each batch stem, find the file with the highest round number, read it, and call `parse_verdict()`. If the verdict is `APPROVE`, skip the per-batch review for that stem this round. The prior APPROVE entry is synthesized into the new round's `reviews[]` using fields derived from the highest-round review file: `{"scope": <batch-stem>, "round": <prior-round-int>, "verdict": "APPROVE", "file": str(<prior-path>), "session_id": None}`. This preserves the invariant that `reviews[]` lists every batch stem the plan owns, so the aggregate verdict and the skill's reporting see the full picture even when most batches were skipped this round.
- Rationale: Existing review files are already the source of truth — a separate `.review-state.json` would duplicate state and require commit/push hygiene. Holistic always re-runs (it's by definition cross-batch and one APPROVE doesn't cap the view), so the safety net for cross-batch ripple effects is preserved without a content-checksum mechanism. Synthesizing the carryforward entry keeps the JSON contract stable for the calling skill — it doesn't have to deduce "this batch was approved earlier" from the absence of an entry.
- Rejected: `plan_dir/.review-state.json` with `{stem: {round, verdict, checksum}}` — adds a new artefact that has to be written, committed, and reasoned about. Rejected: scrape git history for changes — outside `_review_plan.run`'s remit. Rejected: omit the carryforward entry from `reviews[]` — would force the skill to do filesystem scanning to know the full batch set, duplicating backend logic.
- Known limitation: a fix in batch B that incidentally touches batch A's surface is NOT caught by per-batch re-review (A is already APPROVE'd). Mitigation: holistic runs every round and is precisely the cross-batch reviewer.

### `parse_blocking_count` and `ReviewResult.blocking_count`

- Decision: Add `parse_blocking_count(raw_output: str, *, severity: str) -> int` to `_review_common.py`. Counts ATX-heading lines matching `^###\s+\[<severity>\]\s+` (case-sensitive on the bracketed label, allowing prefix/suffix whitespace tolerance via `re.MULTILINE`). The helper takes `severity="BLOCKING"` for plan/code review and `severity="GAP"` for discussion review. `ReviewResult` gains a `blocking_count: int = 0` dataclass field. For plan review, the value is the sum across all `reviews[]` (per-batch + holistic); for discussion/code, the value is from the single review.
- Rationale: The skill needs an unambiguous BLOCKING-count signal to apply the convergence rule. Putting parsing in `_review_common.py` keeps it near `parse_verdict` (same family of helpers) and makes it independently testable. Surfacing the count on `ReviewResult` puts it in the JSON the skill already reads.
- Rejected: counting in the skill (markdown parsing in CC prose is brittle; should be code, not skill instruction). Rejected: separate `parse_finding_counts(raw)` returning a dict — premature. We need exactly two severity labels.

### 0-BLOCKING convergence rule

- Decision: When `verdict == REQUEST_CHANGES` AND `blocking_count == 0` (only NITs), the skill applies NIT fixes, writes the fixer report, sets `approved: true`, and proceeds to Handoff. No further round.
- Rationale: BLOCKING-free means semantic convergence (per the review template: "APPROVE — zero BLOCKINGs"). A reviewer issuing `REQUEST_CHANGES` for NITs only is a documented LLM behaviour (per the issue's `merge-abandon-inplace` example). The convergence rule is a client-side safety net for that observed behaviour.
- Rejected: Apply NIT fixes then run one confirmatory round (more conservative but defeats the optimization). Rejected: ignore NITs entirely on convergence (contradicts "fix everything" rule from `mill-receiving-review`).

### Pre-validator integration

- Decision: `millpy-review-plan.py` auto-runs `_plan_validate` before invoking the LLM. If the validator finds anything, the CLI exits with code 1 and prints the JSON report on stdout (no review file written, no LLM cost). A standalone `millpy-validate-plan.py` CLI also exists for manual invocations. A `--skip-validate` flag bypasses the validator for the single invocation.
- Rationale: The whole point of the validator is to avoid LLM tokens on mechanical NITs. Auto-running it on every plan-review round catches issues introduced by fix passes too. The standalone CLI is for skill authors / debugging. The bypass flag is the escape hatch for false positives.
- Rejected: validator output included in the LLM prompt as supplementary context — defeats the cost-saving. Rejected: standalone-only — every operator who skips the manual call gets no protection. Rejected: validator runs only on round 1 — fix passes can introduce new mechanical issues.

**mill-plan behaviour on validator-failure exit (step 1.5):** mill-plan is autonomous (Opus); it cannot pause to ask the user mid-round. The skill's contract on validator exit-code 1 is:

1. Read the JSON from stdout.
2. Apply mechanical fixes to the plan files for every error entry. Each `check` value maps to a known fix shape (e.g., `check=card-missing-field` → add the missing field skeleton; `check=non-existent-path` → if the path was a typo, correct it; if the path is genuinely undefined, this is the planner's bug, not a mechanical fix — surface it). The mapping table lives in mill-plan SKILL.md beside step 1.5.
3. Re-run `millpy-review-plan.py` (no review round consumed; the validator gate is pre-LLM, the round counter only advances when an LLM review file is written).
4. **If the validator fails again on the second pass:** halt the autonomous loop, set status timeline to `BLOCKED: plan-validate non-progress`, and report the unresolved validator errors to the user. Do NOT auto-retry indefinitely (avoids infinite loops on validator findings the skill cannot mechanically resolve).
5. **If the validator passes on the second pass:** continue into the LLM review for the round.

The two-pass cap matches the existing self-fix-rounds cap pattern in `review.code.self_fix_rounds`. Step 1.5 in mill-plan SKILL.md spells out the auto-fix mapping explicitly so the autonomous behaviour is deterministic.

### Pre-validator check scope

- Decision: The validator covers checks 1–6 and 8 from issue #10. Specifically: (1) backtick paths in `Reads:`/`Modifies:`/`Creates:` exist on disk OR are an earlier batch's `Creates:` target; (2) each card has all five fields (`Reads:`, `Modifies:`, `Creates:`, `Requirements:`, `Commit:`); (3) card numbering is sequential (1, 2, …) within each batch and unique across the plan; (4) `depends-on` only references batch names declared in the Batch Index; (5) no file appears in `Modifies:` of two parallel-eligible batches (parallel-eligible = no transitive `depends-on` chain between them); (6) only backtick-wrapped paths inside the `Reads:`/`Modifies:`/`Creates:` lists (no inline prose, no line-range suffixes — A14 invariant); (8) the union of every card's `Modifies:` + `Creates:` matches the overview's "All Files Touched" section IF that section exists (skip silently if it doesn't).
- Rationale: 1–6 and 8 are mechanical and unambiguous. #7 ("test coverage exists for every Creates:") is judgement-heavy ("what counts as test coverage?") — the LLM reviewer is the right tool for that.
- Rejected: include #7 (false positives unavoidable); drop #8 (genuinely useful when the overview includes the section, harmless to skip when it doesn't).

### Pre-validator output format

- Decision: When the validator finds issues, print one JSON line on stdout: `{"errors": [{"check": str, "batch": str | null, "card": int | null, "path": str | null, "message": str}, ...], "summary": "<n> finding(s) across <m> batch(es)"}` and exit 1. Clean run prints `{"errors": [], "summary": "no findings"}` and exits 0. Match the existing review-CLI convention of one JSON line on stdout.
- Rationale: The skill (and any human user) can pipe through `jq`. Markdown reports are harder to parse for skill instructions. JSON also keeps the door open to richer structured fields later (line numbers, suggested fixes) without breaking parsers.
- Rejected: markdown report on stdout (less machine-friendly). Rejected: write a markdown review file under `reviews_dir` (treats validator findings as a "round 0" review — adds artefact bloat for what should be quickly-fixed mechanical issues).

### `_plan_validate.py` shape

- Decision: `_plan_validate.py` is a helper module. Public API: `run(plan_dir: Path, project_root: Path, *, root: str | None = None, wiki_root: Path | None = None) -> list[dict]` returning the list of error dicts. `millpy-validate-plan.py` is the CLI wrapper that resolves paths, calls `run()`, prints JSON on stdout, returns 0 if empty / 1 if non-empty. `millpy-review-plan.py` imports `run()` directly (no subprocess) and shortcuts on non-empty.
- Rationale: Mirrors the `_review_*.py` helper / `millpy-review-*.py` CLI split that already exists. The helper is independently testable; the CLI is thin.
- Rejected: monolithic CLI with logic inline (less testable, less reusable). Rejected: integrate validator logic directly into `_review_plan.run` (mixes mechanical validation with LLM-review orchestration in one function).

### `mill-start` SKILL.md fix

- Decision: Drop the `--slug <slug>` and `--round <N>` lines from the bash example in mill-start's Phase: Discussion Review block. The CLI auto-discovers both. No CLI changes.
- Rationale: Auto-discovery already produces the correct values. The CLI is right; the SKILL.md is the bug. Adding accept-and-validate flags to the CLI would be scope creep.
- Rejected: add `--slug` / `--round` to the CLIs and have them validate against auto-discovered values (scope creep; auto-discovery is sufficient).

### `mill-receiving-review` SKILL.md amendment

- Decision: Append a new entry under "Forbidden Dismissals": "**NITs are not optional.** A finding marked `[NIT]` still gets fixed under the default rule. The only escape from a NIT fix is the same Decision Tree (factually wrong / breaks something / conflicts with documented design / destabilizes other work)."
- Rationale: The issue's concrete example showed reviewers re-classifying NITs as BLOCKINGs across rounds because the implementer pushed back on NITs. The current "Cosmetic / style preference" entry is too narrow — operators read it as "any cosmetic NIT can be skipped." An explicit line removes that interpretation.
- Rejected: leave as-is and trust the default rule (proven not to work in practice).

## Technical context

**Files in scope (Batch 1):**

- `plugins/mill/scripts/_review_common.py` — add `parse_blocking_count(raw, *, severity)`; add `blocking_count: int = 0` to `ReviewResult`; teach `to_dict()` to include the field; receive the relocated `_load_root_from_overview` (moved from `_review_plan.py`). The existing `parse_verdict` is the model for the new helper.
- `plugins/mill/scripts/_review_discussion.py` — accept `max_rounds: int | None = None` kwarg; populate `ReviewResult.blocking_count` via `parse_blocking_count(raw, severity="GAP")`.
- `plugins/mill/scripts/_review_plan.py` — accept `max_rounds`, `holistic_only: bool = False`, `no_holistic: bool = False` kwargs (mutually exclusive — caller error if both true); skip-approved scan before launching per-batch ThreadPoolExecutor; synthesize carryforward `reviews[]` entries for skipped batches; aggregate `blocking_count` across `reviews[]`. `_load_root_from_overview` is removed from this file (moved to `_review_common.py`) and re-imported. `_review_one_batch` stays as-is structurally.
- `plugins/mill/scripts/_review_code.py` — accept `max_rounds` kwarg; populate `blocking_count`; update import line for `_load_root_from_overview` to point at `_review_common`. No skip-approved logic (out of scope per Decisions).
- `plugins/mill/scripts/millpy-review-discussion.py` — argparse: `--max-rounds INT`. Pass to `run()`.
- `plugins/mill/scripts/millpy-review-plan.py` — argparse: `--max-rounds INT`, `--holistic-only` / `--no-holistic` (mutually exclusive group), `--skip-validate`. Auto-run validator before LLM unless `--skip-validate`. On validator findings: print JSON, exit 1.
- `plugins/mill/scripts/millpy-review-code.py` — argparse: `--max-rounds INT`. Pass to `run()`.
- `plugins/mill/skills/mill-plan/SKILL.md` — Phase: Plan Review block: insert step 1.5 (validator) including the auto-fix mapping table and the two-pass cap (per "Pre-validator integration" Decision); insert convergence rule before step 7's max-rounds escape; fix step 6's non-progress check (skip when latest Pushed Back is empty).
- `plugins/mill/skills/mill-receiving-review/SKILL.md` — Forbidden Dismissals: add NITs-not-optional entry.
- `plugins/mill/skills/mill-start/SKILL.md` — Phase: Discussion Review: drop `--slug`/`--round` lines.

**Files in scope (Batch 2):**

- `plugins/mill/scripts/_plan_validate.py` — new module. Public API: `run(plan_dir, project_root, *, root=None, wiki_root=None) -> list[dict]`. Reuse `compute_creates_union`, `parse_batch_refs`, `resolve_existing_paths`, `_load_root_from_overview` from `_review_common.py` and `_review_plan.py`. For check #4 (DAG refs), reuse `extract_batch_index` from `_plan_dag.py`. For check #5 (parallel-Modifies overlap), import the DAG and compute reachable-ancestors per batch.
- `plugins/mill/scripts/millpy-validate-plan.py` — new CLI; thin wrapper.
- `plugins/mill/scripts/millpy-review-plan.py` — wire validator import + early-exit branch (cross-batch dependency on Batch 1's `--skip-validate` flag; Batch 2 must merge after Batch 1).

**Shared helpers to reuse:**

- `_review_common.discover_round`, `parse_verdict`, `RE_SIMPLE`, `RE_BATCH` — for the skip-approved scan.
- `_review_common.parse_batch_refs`, `compute_creates_union` — for validator checks #1, #5, #8.
- `_review_common.resolve_existing_paths` — for validator check #1's "exists on disk" half.
- `_plan_dag.extract_batch_index` — for validator checks #3, #4, #5.
- `_review_common._load_root_from_overview` — **decision: the function moves from `_review_plan.py` to `_review_common.py` as part of Batch 1.** `_review_plan.py` re-imports it from `_review_common.py` (a one-line `from _review_common import _load_root_from_overview`). `_plan_validate.py` (Batch 2) imports it from `_review_common.py` directly. Rationale: `_plan_validate.py` is a peer of `_review_plan.py`, not a child — peers do not import from each other; common helpers belong in `_review_common.py`. The move is a pure relocation (no signature change) and `_review_code.py`'s existing import is updated to point at the new home in the same Batch 1 commit.

**Gotchas discovered:**

- The `RE_BATCH` regex matches `<type>-review-<batch>-r<n>.md` while `RE_SIMPLE` matches `<type>-review-r<n>.md`. The skip-approved scan must check `RE_SIMPLE` first per file (existing convention from `discover_round`) to avoid mis-identifying a plan-holistic file as a batch.
- `_review_plan.run()` currently raises `ReviewError` from `_review_one_batch` if any batch's round count exceeds `max_rounds`. With `--max-rounds N` overrides, the same per-batch enforcement applies — the override propagates from `run()` into `_review_one_batch`.
- The validator's check #5 (parallel-Modifies overlap) needs the transitive `depends-on` closure, not the direct-edge check. Two batches A and B are parallel-eligible iff B is not in A's transitive ancestors AND A is not in B's transitive ancestors.
- The `discussion.md` template's heading convention uses `### [GAP]` for gaps (per `review-output.schema.md`); plan/code use `### [BLOCKING]`. The `parse_blocking_count` helper accepts a `severity` kwarg to support both — naming is a minor smell but keeping it as one function avoids duplication.
- The skip-approved scan needs to be silent when no review files exist yet (round 1) — `discover_round` already returns 1 in that case; the scan returns an empty approved-set.

## Constraints

- **Plugin scripts reference `${CLAUDE_PLUGIN_ROOT}`, not the source repo path** (CLAUDE.md). All new SKILL.md prose pointing at scripts uses `${CLAUDE_PLUGIN_ROOT}/scripts/millpy-validate-plan.py` etc., not `plugins/mill/scripts/...`.
- **Generated markdown uses fenced ```yaml for metadata, not `---` frontmatter** (CLAUDE.md). Plan-overview / batch / discussion files all already follow this. The validator's check #2 (card fields) parses the existing fenced-yaml convention.
- **Helpers hold only production code** (CLAUDE.md). `_plan_validate.py` has no `if __name__ == "__main__":` smoke-test block; the CLI script is the only entry point.
- **Path resolution goes through `_paths.py`** (CLAUDE.md path invariants). Validator path resolution reuses `resolve_existing_paths` and `_load_root_from_overview`, which already use the canonical resolution path.
- **No `/tmp/`, no `$env:TEMP`** (conversation skill). Unit-test fixtures use `tempfile.TemporaryDirectory()` (already the pattern in `test-review-*.py`).
- **Reviews match the tight v1 style: per-finding = severity-label + 3–4 short bullets** (CLAUDE.md). Validator output is JSON, not prose review — this constraint applies to LLM reviewer output, not validator output.
- No `CONSTRAINTS.md` at project root (verified during exploration). The `read_constraints_md` helper returns empty string and the LLM gets no constraints block — preserved.

## Testing

**TDD candidates (write tests first, then implementation):**

1. `parse_blocking_count(raw, *, severity)` — table-driven test with raw output strings. Cases: zero findings, one BLOCKING + zero NIT, zero BLOCKING + N NIT, mixed BLOCKING + NIT, severity="GAP" for discussion review output, malformed input (no `### [...]` headings → 0), heading inside a fenced code block (must NOT count — count only top-level headings; if cost-prohibitive to disambiguate, document the simpler regex behaviour and accept false positives only for adversarially-crafted review text).

2. `_plan_validate.run` — one test per check. Each test builds a minimal plan-fixture in `tempfile.TemporaryDirectory()` (overview + 1–3 batch files) using the same helper pattern as `test-review-plan-flow.py:_make_overview` / `_make_batch_file`. Cases per check: clean plan → empty list; one issue → exactly one error dict with the right `check` key; multiple issues across batches → each surfaces as its own dict; ordering deterministic (sorted by `(batch, card, check)`).

3. `_review_plan.run` skip-approved scan — fixture: reviews_dir with `…-plan-review-batch-a-r1.md` (verdict APPROVE) + `…-plan-review-batch-b-r1.md` (verdict REQUEST_CHANGES). Run plan review with the test stub reviewer (no LLM). Assert: stub reviewer fired exactly once for batch-b, never for batch-a; holistic also fired once. Assert ReviewResult.reviews aggregates correctly (carries the prior APPROVE entry forward as a synthesized result so the skill's loop sees the full picture).

4. `--max-rounds N` CLI — fixture: reviews_dir already has 2 plan-review files (config max = 2). Without `--max-rounds`: backend raises ReviewError on round 3 attempt. With `--max-rounds 5`: round 3 runs successfully. Test via direct call to `main(["--max-rounds", "5"])` in `millpy-review-plan.py`.

5. `--holistic-only` and `--no-holistic` flow — `--holistic-only`: only the holistic block of `_review_plan.run` fires. `--no-holistic`: only the per-batch ThreadPoolExecutor fires. Both flags supplied: argparse error.

6. `--skip-validate` flow — validator returns finding (mock). With flag: LLM still runs. Without flag: CLI exits 1 before LLM call (mock LLM never invoked).

7. Convergence rule integration — out of scope for unit tests. Skill behaviour is tested by inspection during integration runs (no automated harness for SKILL.md prose).

**Scenario coverage matrix:**

- Round 1, all batches APPROVE: skip-approved is no-op (no prior reviews). Convergence trivially fires (verdict=APPROVE).
- Round 2, half APPROVE / half RC in round 1: only RC stems re-reviewed; holistic re-runs.
- Round 2, RC with blocking_count=0: convergence rule fires, NIT fixes applied, no round 3.
- Round 2, RC with blocking_count>0: normal loop continues.
- Validator finds issues: review CLI exits 1, no LLM call, JSON on stdout.
- Validator clean + reviewer issues findings: normal flow.
- `--skip-validate` + validator would have errored: LLM runs normally; we trust the skill's discretion.
- mill-start Phase: Discussion Review with the fixed bash command: SKILL.md copy-paste runs without argparse failure.

**Test files:**

- Extend `test-review-common.py` with `parse_blocking_count` cases.
- New `test-plan-validate.py` (one file per helper, per CLAUDE.md convention).
- Extend `test-review-plan-flow.py` with skip-approved + `--holistic-only` / `--no-holistic` cases.
- New `test-millpy-review-plan-cli.py` for CLI flag tests (or extend the flow test if practical — match the existing convention; the flow test currently calls `_review_plan.run` directly, not through the CLI, so a separate CLI test is cleaner).
- Extend `test-review-discussion-flow.py` and `test-review-code-flow.py` with `--max-rounds` override + `blocking_count` assertion.

## Q&A log

- **Q:** `--max-rounds N` semantics? **A:** Replace config value entirely for the invocation. Explicit `max_rounds: int | None` kwarg on backend `run()` (no cfg mutation).
- **Q:** Skip-approved state persistence? **A:** Filesystem scan of existing review files. No new state file. No checksum/mtime tracking. Holistic always re-runs as the cross-batch safety net.
- **Q:** BLOCKING count surfacing? **A:** New `parse_blocking_count(raw, *, severity)` helper in `_review_common.py`; new `blocking_count` field on `ReviewResult`.
- **Q:** Scope of `--holistic-only` / `--no-holistic`? **A:** `millpy-review-plan.py` only. `millpy-review-code.py` already has `--batch <name>`.
- **Q:** mill-start `--slug`/`--round` fix shape? **A:** Drop the flags from SKILL.md prose. No CLI changes.
- **Q:** 0-BLOCKING convergence: confirmatory round? **A:** No. Apply NIT fixes, set `approved: true`, Handoff. No round N+1.
- **Q:** mill-receiving-review NIT clarification? **A:** Add explicit "NITs are not optional" entry under Forbidden Dismissals.
- **Q:** Skip-approved + content-change safety net? **A:** Accept the trade-off (no checksum). Holistic re-running every round is the safety net. Document as a known limitation.
- **Q:** Pre-validator check scope? **A:** Checks 1–6 + 8 from issue #10. Drop #7 (test coverage — too judgement-heavy).
- **Q:** Pre-validator integration? **A:** Auto-runs from `millpy-review-plan.py` before the LLM. Standalone `millpy-validate-plan.py` for manual runs. `--skip-validate` escape hatch.
- **Q:** Pre-validator output format? **A:** Single JSON line on stdout (errors list + summary), exit 0/1.
- **Q:** Validator runs every round, or once? **A:** Every round. Fix passes can introduce new mechanical issues.
- **Q:** `_plan_validate.py` location and shape? **A:** `plugins/mill/scripts/_plan_validate.py` helper + `plugins/mill/scripts/millpy-validate-plan.py` CLI.
- **Q:** `--skip-validate` exists? **A:** Yes — false-positive escape.
- **Q:** Holistic when all per-batches approved? **A:** Holistic still runs. Per-batch ThreadPoolExecutor block is skipped entirely.
- **Q:** Testing approach? **A:** TDD `parse_blocking_count`, `_plan_validate` per check, skip-approved scan, all CLI flags. Convergence-rule semantics tested by inspection (skill-level prose).
- **Q:** SKILL.md edits to confirm? **A:** Yes — mill-start drop flags; mill-plan add convergence rule + non-progress fix + validator step; mill-receiving-review add NIT-not-optional entry.
- **Q (review r1):** What does mill-plan do on validator-failure exit? **A:** Auto-fix mechanically and re-run (no round consumed). Two-pass cap: on second-pass failure, halt with `BLOCKED: plan-validate non-progress` and report unresolved errors to user.
- **Q (review r1):** Skip-approved `reviews[]` carryforward shape? **A:** Synthesize a `{scope, round=<prior>, verdict=APPROVE, file=<prior path>, session_id=None}` entry for each skipped stem so the JSON contract stays stable.
- **Q (review r1):** `_load_root_from_overview` location? **A:** Move to `_review_common.py` as part of Batch 1; `_review_plan.py` and `_review_code.py` re-import; `_plan_validate.py` (Batch 2) imports from `_review_common.py` directly.
