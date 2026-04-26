# Review: mill v2 housekeeping: fix, cleanup, and convenience — 02-helper-modules

```yaml
verdict: NEED_CONTEXT
reviewer_model: sonnetmax
reviewed_file: 02-helper-modules
date: 2026-04-26
```

## Findings

### [BLOCKING] Card 5 API unverifiable without `_active.py`
**Step:** Card 5, Requirements 1–4
**Issue:** `_active.read_slug(mill_dir)`, `_active.read_all(mill_dir)`, `_active.ActiveError`, and `_active.write(mill_dir, slug=…, task_title=…, branch=…, spawned_at=…)` are all called by name in the requirements, but `_active.py` is not provided — cannot verify any of these exist with the stated signatures.
**Fix:** Include `_active.py` in the review context.

### [NIT] Card 6 `has_proposal` slug-line format absent from emit spec
**Step:** Card 6, Requirement 1
**Issue:** The emit-format description uses `[<slug>]` throughout; the `[[slug]](proposal-slug)` form for `has_proposal=True` appears only in Requirement 3's test list, not in the normative format spec.
**Fix:** Add one line to Requirement 1 explicitly stating the `[[slug]](proposal-slug)` form when `has_proposal=True`.

### [NIT] Card 6 `append_entry` trailing-blank-line normalisation underspecified
**Step:** Card 6, Requirement 1
**Issue:** "If `text` does not end with `\n`, add one" covers the missing-newline case but leaves the `text.endswith('\n\n')` case ambiguous — the "exactly one blank line" invariant implies stripping excess trailing newlines first, but this is not stated.
**Fix:** Add: "Strip trailing blank lines from `text` before appending, then insert exactly `\n\n` before the new heading."

## Missing context

- `plugins/mill/scripts/_active.py` — Card 5 delegates `find_active_slug` and `load_task_title` entirely to `_active`'s API; correctness cannot be assessed without verifying `read_slug`, `read_all`, `ActiveError`, and `write` exist with the stated signatures.

## Verdict

NEED_CONTEXT
`_active.py` is the sole dependency for Card 5's correctness and is not provided.