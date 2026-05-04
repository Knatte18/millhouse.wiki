## Summary

`resolve_ref_paths` silently skips files deleted or renamed by a prior batch, emitting only a stderr warning. The reviewer gets no context about the missing files and cannot flag stale plan references.

## Fix

When a referenced path is not found AND is not in the plan's `Creates:` union, include an explicit note in the reviewer prompt:

> The following plan-referenced files could not be found and may have been renamed or deleted by a prior batch: [list]

This lets the reviewer flag stale plan references that should be updated before implementation begins.

## Relation to #60 (task 7)

#60 (task 7) suppresses false-positive warnings for plan-internal `Creates:` references. This task is the complement: once `creates_union` is computed for #60's suppression, the same set distinguishes noise from genuine deletions. Files NOT in `creates_union` AND not on disk = real problem; surface them to the reviewer prompt rather than silently dropping them.

Fix both together in the same code change: suppress if `path ∈ creates_union ∪ disk_set`, surface-to-prompt if not.

## Dependency

Depends on task 7 shipping the `creates_union` helper from #60. After task 7, this is a small additive change in `_review_common.resolve_ref_paths` (or its caller in `_review_plan` / `_review_code`).

## Original GitHub issue

### Issue #77 — millpy-review-code: resolve_ref_paths silently skips deleted files with only a warning

**Labels:** bug
**Filed:** 2026-04-29T07:19:46Z

#### Feedback

When files listed in a batch plan's `Reads:`/`Modifies:` have been renamed or deleted by a prior batch, `resolve_ref_paths` emits a stderr warning and skips them — but does not surface the gap to the reviewer's prompt. The reviewer proceeds without that context and has no way to know files are missing, potentially producing incomplete or incorrect findings.

Observed in session across multiple review rounds:
```
[resolve_ref_paths] warning: referenced path not found, skipping: .../GraphBranchRecord.cs
[resolve_ref_paths] warning: referenced path not found, skipping: .../GraphBranchRecordTests.cs
[resolve_ref_paths] warning: referenced path not found, skipping: .../BranchRediscretization.cs
```

These files had been renamed/deleted by earlier batches but remained in the plan's file lists.

Expected behavior: missing referenced files should be included in the reviewer prompt as an explicit note. This lets the reviewer flag the stale plan reference rather than silently ignoring it.

#### Context

- **Source repo:** https://github.com/NORCE-DrillingAndWells/Models.git
- **Branch:** collapse-rediscretization-trio
- **Timestamp:** 2026-04-29T07:19:00Z

---

### Issue #78 — millpy-review-code.py: hard-fail on batch-plan-refs with renamed CLI-scripts

**Labels:** bug
**Filed:** 2026-04-29T07:59:24Z

#### Feedback

When a batch-plan references CLI scripts by old name (e.g. `mill-review-plan.py`) after renaming to `millpy-review-plan.py`, `resolve_ref_paths` hard-fails with a cryptic `ReviewError: referenced path not found` and no hint about the rename. Expected: auto-detect the `millpy-` variant, or mention `creates_union` in the error message. Same mechanism as #77 but for CLI scripts specifically.

#### Context

- **Source repo:** https://github.com/Knatte18/millhouse.git
- **Branch:** hanf/review-bugs
- **Timestamp:** 2026-04-29T07:59:24Z

---

### Issue #103 — millpy-review-code: hard-fails on Reads: paths deleted within the same card

**Labels:** bug
**Filed:** 2026-04-30T19:51:40Z

#### Feedback

A plan card that lists file X in `Reads:` and deletes it via `git rm` in the same commit makes the post-implementation code review unrunnable. `_review_common.resolve_ref_paths` raises `ReviewError` because X isn't on disk and isn't in `creates_union`. Hit during migrate-to-uv batch `foundation` card 2 (`plugins/mill/templates/shortcut-wrapper.py`); blocked the pipeline until the plan file was manually edited to remove the dangling `Reads:` ref.

Fix idea: track a `deletes_union` (or extend `creates_union` semantics) so the resolver knows the file was legitimately deleted within the batch. Files in `deletes_union` should be surfaced to the reviewer as "intentionally deleted — cannot include content" rather than raising `ReviewError`.

#### Context

- **Source repo:** https://github.com/Knatte18/millhouse.git
- **Branch:** migrate-to-uv
- **Timestamp:** 2026-04-30T19:51:40Z
