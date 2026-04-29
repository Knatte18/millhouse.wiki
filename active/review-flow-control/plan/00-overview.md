# Plan: 9 — par-C — Round-cap CLI + konvergensregel + pre-validator (conflicts with 10)

```yaml
task: 9 — par-C — Round-cap CLI + konvergensregel + pre-validator (conflicts with 10)
slug: review-flow-control
approved: false
started: 20260429-092106
parent: main
root: ""
verify: null
```

## Batch Index

```yaml
batches:
  - name: review-flow-cli-and-convergence
    file: 01-review-flow-cli-and-convergence.md
    depends-on: []
    verify: python plugins/mill/unit_tests/run-all.py
  - name: plan-pre-validator
    file: 02-plan-pre-validator.md
    depends-on: [review-flow-cli-and-convergence]
    verify: python plugins/mill/unit_tests/run-all.py
```

## Shared Decisions

### Decision: kwarg-passthrough for CLI flags

- **Decision:** Every new CLI flag (`--max-rounds`, `--holistic-only`, `--no-holistic`, `--skip-validate`) is threaded into the corresponding backend `run()` as an explicit keyword argument with a default that preserves today's behaviour. The CLI script parses the flag and passes the parsed value (or the default) directly to `run()`. Backends read the kwarg first and only fall back to `cfg["review"][type]["rounds"]` when the kwarg is `None`. Mutating `cfg` is forbidden — every test that exercises a flag must do so by calling `run()` with the kwarg, not by mutating the loaded config dict.
- **Rationale:** Mutation makes test isolation hard and creates implicit coupling between the CLI script and `run()`. Explicit kwargs are testable in isolation, surface the flag in `run()`'s signature, and make it obvious what the CLI delegates to the backend vs what the CLI handles itself.
- **Applies to:** all batches.

### Decision: `parse_blocking_count` is a single helper, severity-parameterised

- **Decision:** `_review_common.parse_blocking_count(raw: str, *, severity: str) -> int` counts ATX-heading lines matching `r"^###\s+\[" + re.escape(severity) + r"\]\s+"` in MULTILINE mode. The same helper serves both `severity="BLOCKING"` (plan/code review) and `severity="GAP"` (discussion review). A single helper avoids two near-identical functions; the severity is always known at the call site so the kwarg is non-burdensome.
- **Rationale:** The two severity vocabularies (BLOCKING for plan/code, GAP for discussion) are the canonical reviewer headings per `review-output.schema.md` and the existing prompt templates. One regex with a parameterised label keeps the codebase DRY without sacrificing clarity.
- **Applies to:** batches 1 (helper added) and downstream.

### Decision: `blocking_count` aggregates as sum across `reviews[]`

- **Decision:** `ReviewResult.blocking_count: int` defaults to 0. For discussion and code reviews (which always have a single review entry per `run()` call), `blocking_count` is set to the value parsed from the single review's raw text. For plan reviews (which may have N per-batch entries + 1 holistic entry), `blocking_count` is the sum across every entry's BLOCKING count. Carryforward entries (synthesized for skip-approved batches) contribute 0 because they did not produce findings this round.
- **Rationale:** A scalar at the top of the JSON is the simplest skill-side check ("if `blocking_count == 0 and verdict == REQUEST_CHANGES`: converge"). Per-entry counts are not surfaced because the skill's convergence rule fires on the aggregate, not per scope.
- **Applies to:** batches 1 (where the field is added and populated) and 2 (validator does NOT touch this field).

### Decision: skip-approved scan is filesystem-derived, no state file

- **Decision:** `_review_plan.run` performs a one-pass scan of `reviews_dir` BEFORE launching its per-batch ThreadPoolExecutor. For each `??-*.md` batch file (excluding `00-overview.md`), the scan looks for review files matching `RE_BATCH` with `m.group("type") == "plan"` and `m.group("batch") == batch.stem`. The highest-round file's verdict is parsed via `parse_verdict`. If the verdict is `APPROVE`, the batch is added to a `skip_set: set[str]` keyed by stem. The scan reuses `RE_SIMPLE` / `RE_BATCH` from `_review_common.py` (RE_SIMPLE is checked first per the existing convention so a plan-holistic file is never mis-attributed to a batch). For each stem in `skip_set`, `_review_plan.run` synthesises a carryforward entry: `{"scope": <stem>, "round": <prior_round>, "verdict": "APPROVE", "file": str(<prior_path>), "session_id": None}` and appends it to `reviews[]` so the JSON returned to the skill lists every batch the plan owns. Holistic always re-runs, regardless of `skip_set`. No new state file is written.
- **Rationale:** Existing review files are already the source of truth; adding `.review-state.json` would duplicate state. Holistic re-running every round is the cross-batch safety net for the known limitation that per-batch skip-approved misses ripple-effect changes from one fix-pass into another batch's surface.
- **Applies to:** batch 1.

### Decision: 0-BLOCKING convergence is enforced by mill-plan, not by the backend

- **Decision:** `_review_plan.run` continues to return `verdict == REQUEST_CHANGES` whenever any review entry's verdict is `REQUEST_CHANGES` (existing `aggregate_verdict` behaviour). The backend does NOT short-circuit to `APPROVE` based on `blocking_count`. The 0-BLOCKING convergence is a skill-level rule: `mill-plan` reads `verdict` and `blocking_count` from the JSON and decides to terminate the loop after applying NIT fixes when both `verdict == REQUEST_CHANGES` and `blocking_count == 0`. Synthesizing `APPROVE` from the backend would lose information (the skill cannot tell the difference between a real APPROVE and a NIT-only convergence) and would prevent the skill from writing the fixer-report for the NITs.
- **Rationale:** The skill is the right layer for the convergence decision because it owns the loop and the fixer-report writing. The backend's job is to surface the data (`verdict` + `blocking_count`); the skill's job is to interpret it.
- **Applies to:** batches 1 (data surface) and 1 (skill update); not relevant to batch 2.

### Decision: `_load_root_from_overview` lives in `_review_common.py`

- **Decision:** The function moves from `_review_plan.py` to `_review_common.py` as part of batch 1. Both `_review_plan.py` and `_review_code.py` re-import via `from _review_common import _load_root_from_overview`. Batch 2's `_plan_validate.py` imports it from `_review_common.py` directly. The signature is unchanged. The leading underscore is preserved (it was a private helper relative to `_review_plan.py`; now it is a private helper relative to `_review_common.py`, and Python conventions accept the prefix for cross-module helpers under the same package).
- **Rationale:** `_plan_validate.py` is a peer of `_review_*.py`, not a child. Peers do not import from each other; common helpers belong in `_review_common.py`. The move is mechanical and isolated to one card so the diff stays small and reviewable.
- **Applies to:** batches 1 (moves it) and 2 (consumes it).

### Decision: pre-validator output is a single JSON line on stdout, exit 0/1

- **Decision:** When `_plan_validate.run` returns an empty list, the CLI (`millpy-validate-plan.py`) prints `{"errors": [], "summary": "no findings"}` and exits 0. When the list is non-empty, the CLI prints `{"errors": [...], "summary": "<n> finding(s) across <m> batch(es)"}` and exits 1. Each error dict has the shape `{"check": str, "batch": str | None, "card": int | None, "path": str | None, "message": str}` and is sorted by `(batch or "", card or 0, check)` for deterministic output. `millpy-review-plan.py` imports `_plan_validate.run` directly (no subprocess) and uses the SAME error-list shape; on non-empty list, the CLI prints the same JSON envelope and exits 1 BEFORE invoking the LLM.
- **Rationale:** Matching the existing review-CLI convention (one JSON line on stdout) makes the validator output usable by any script that already parses review output. Sorted output keeps test assertions stable. Importing `run` directly into `millpy-review-plan.py` (instead of subprocess) avoids spawn overhead for a check that runs on every plan-review round.
- **Applies to:** batch 2.

### Decision: pre-validator runs every plan-review round, not once

- **Decision:** The validator gate fires every time `millpy-review-plan.py` is invoked (one invocation = one round). Fix passes between rounds can re-introduce mechanical issues (e.g. a fixer adds a new path to `Reads:` that does not exist on disk) so the gate must re-check on every round.
- **Rationale:** The validator's amortized cost is sub-second; running it every round is free relative to the LLM call it might prevent.
- **Applies to:** batch 2.

### Decision: validator findings, two-pass auto-fix cap, then halt

- **Decision:** `mill-plan` SKILL.md step 1.5 prescribes the autonomous behaviour on validator-failure exit: read the JSON, apply mechanical fixes (one fix-recipe per `check` value, per the mapping table in step 1.5), re-run `millpy-review-plan.py`. If the validator fails again on the second pass, `mill-plan` halts with `BLOCKED: plan-validate non-progress` and writes the unresolved errors to the user. No third pass. The validator gate is pre-LLM, so neither pass consumes a review round. The two-pass cap mirrors the existing `review.code.self_fix_rounds` pattern.
- **Rationale:** The validator is mechanical by definition; mechanical fixes should be deterministic. If two passes still produce findings, the planner has a structural bug the skill cannot resolve. Halting and reporting is the correct behaviour for an autonomous loop that has exhausted its mechanical fix budget.
- **Applies to:** batch 2.

### Decision: `--skip-validate` ships in batch 2, not batch 1

- **Decision:** The `--skip-validate` flag is added to `millpy-review-plan.py` in batch 2, alongside the validator wiring it controls. Batch 1 leaves the script's argparse exactly as the convergence/CLI changes require (`--max-rounds`, `--holistic-only`, `--no-holistic`). Adding `--skip-validate` in batch 1 would mean shipping a flag that has no effect, which is a misleading API surface.
- **Rationale:** Batches must ship coherent behaviour. A flag that is parsed but unused signals to a reader "this controls something" — but it doesn't, until batch 2 lands.
- **Applies to:** batches 1 and 2.

### Decision: each card is a single commit; commit messages follow conventional-commits

- **Decision:** Every card has exactly one `Commit:` line specifying a conventional-commit prefix (`fix`, `feat`, `refactor`, `test`, `docs`) and a short scoped description. The implementer commits AFTER finishing every Requirement bullet and AFTER `verify:` passes for the card's surface. Multi-file cards still produce a single commit covering all the files in `Modifies:` + `Creates:`.
- **Rationale:** Matches the existing repo's commit conventions (see git log: `fix(review-common): scope discover_round...`, `fix(review): pass per-scope round...`). One commit per card keeps `git log` aligned with the plan and makes bisect tractable.
- **Applies to:** all batches.

### Decision: tests for new helpers go in test-review-common.py; flow tests extend per-flow files

- **Decision:** `test-review-common.py` gains tests for `parse_blocking_count` (new helper) and the relocated `_load_root_from_overview` (new module location). `test-review-discussion-flow.py`, `test-review-plan-flow.py`, `test-review-code-flow.py` gain coverage for the new kwargs (`max_rounds`, `holistic_only`, `no_holistic`) and the skip-approved scan + carryforward (plan only). Batch 2 gets a new `test-plan-validate.py` with one helper-style test per check (1–6, 8). All tests use in-memory / `tempfile` fixtures and `_reviewer_test_stub` — no real LLM, no real git, no network.
- **Rationale:** Follows the existing convention (one test-`<name>`.py per helper module) and avoids cross-test coupling.
- **Applies to:** all batches.

## All Files Touched

- `plugins/mill/scripts/_plan_validate.py`
- `plugins/mill/scripts/_review_code.py`
- `plugins/mill/scripts/_review_common.py`
- `plugins/mill/scripts/_review_discussion.py`
- `plugins/mill/scripts/_review_plan.py`
- `plugins/mill/scripts/millpy-review-code.py`
- `plugins/mill/scripts/millpy-review-discussion.py`
- `plugins/mill/scripts/millpy-review-plan.py`
- `plugins/mill/scripts/millpy-validate-plan.py`
- `plugins/mill/skills/mill-plan/SKILL.md`
- `plugins/mill/skills/mill-receiving-review/SKILL.md`
- `plugins/mill/skills/mill-start/SKILL.md`
- `plugins/mill/unit_tests/test-plan-validate.py`
- `plugins/mill/unit_tests/test-review-code-flow.py`
- `plugins/mill/unit_tests/test-review-common.py`
- `plugins/mill/unit_tests/test-review-discussion-flow.py`
- `plugins/mill/unit_tests/test-review-plan-flow.py`
