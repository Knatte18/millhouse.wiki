# Review: 1 — par-A — YAML-quoting i alle writers — adopt-helper-in-writers

```yaml
verdict: APPROVE
reviewer_model: sonnetmax
reviewed_file: adopt-helper-in-writers
date: 2026-04-28
```

## Findings

No findings.

All seven cards verified:

- **Card 2 (`_active.write`):** All four f-string fields wrapped in `quote_scalar`; import present; colon-title round-trip test added without disturbing existing assertions.
- **Card 3 (`render_initial`):** `tokens` dict correctly excludes `TASK_DESCRIPTION` with the required explanatory comment; three new assertions cover colon parse, block-scalar preservation, and plain-title stability.
- **Card 4 (`update_field`):** `quote_scalar(value)` applied; docstring updated to remove the manual-quoting caveat; colon round-trip assertion added; safe-input bare-scalar assertion preserved.
- **Card 5 (`append_phase`):** YAML-block line patched; timeline row untouched; docstring `phase` description updated; `sp_weird` isolation is correct and sufficient.
- **Card 6 (`_serialise_batches`):** Type-aware branch with the required comment; `blocked_reason` colon round-trip and `review_round` int-identity tests both present.
- **Card 7 (`_builder_lock.acquire`):** Both `slug` and `timestamp` quoted; `read()` hand-parser's `.strip("'")` correctly recovers the original value after single-quoting; colon-slug round-trip test added.
- **Card 8 (template pre-seed):** `plan: null` sits between `branch:` and `parent:` exactly as specified; `update_field("plan", …)` smoke test present and correct.

All shared decisions applied faithfully; no out-of-plan files touched; no duplicate helpers; no dead code introduced.

## Verdict

APPROVE
All cards implemented correctly; round-trip tests cover every required risky scalar.