# Review: 7 — par-B — Bug-rydding i review-subsystem — 04-manifest-and-bulk-expansion

```yaml
verdict: REQUEST_CHANGES
reviewer_model: sonnetmax
reviewed_file: 04-manifest-and-bulk-expansion
date: 2026-04-28
```

## Findings

### [BLOCKING] Requirements step shows wiki-prefix-blind comprehension as the implementation
**Step:** Card 15, Part A — numbered step 2 (`ancestors_on_disk` comprehension)
**Issue:** The requirements block presents `project_root / (root or "") / raw` for all `creates_union` entries as the code to implement; this silently drops `wiki/`-prefixed Creates entries (wrong path → file not found) instead of routing them through `wiki_root`. The shared "wiki-path prefix resolution" decision mandates this routing. The Notes section acknowledges the comprehension is incomplete and recommends `resolve_existing_paths`, but placing the correction in Notes after a numbered step means an implementer who follows the requirements literally produces code that violates the shared decision.
**Fix:** Remove the inline comprehension from numbered step 2; replace it with the `resolve_existing_paths(...)` call directly, and move the "Recommended: add `resolve_existing_paths`" note to Card 16's justification instead. The requirements step should show only correct code.

### [NIT] Card 16 defined after Cards 15 and 17 that depend on it
**Step:** Card ordering: 14 → 15 → 16 → 17
**Issue:** Cards 15 and 17 call `resolve_existing_paths`, but Card 16 defines it and is numbered later; an implementer following card order reaches Card 15 before the helper exists.
**Fix:** Add a note at the top of Card 15: "Implement Card 16 first — Card 15's recommended implementation calls `resolve_existing_paths` defined there." Or renumber to 14 → 16 → 15 → 17.

### [NIT] Card 15 "verify closure" note omits `wiki_root` alongside `creates_union`
**Step:** Card 15, Part A — Notes
**Issue:** The note says "Verify the closure captures [creates_union] (already done in batch 02)" but the `resolve_existing_paths` call also requires `wiki_root` in `_review_one_batch`'s scope; batch 02 should thread it through, but the verify prompt doesn't mention it.
**Fix:** Extend the note to read: "Verify batch 02 added both `creates_union` and `wiki_root` to `_review_one_batch`'s parameters."

### [NIT] Card 19 missing edge case: `wiki_root=None` with wiki-prefixed input to `resolve_existing_paths`
**Step:** Card 19 — `resolve_existing_paths` tests
**Issue:** Tests cover exists / missing / wiki-exists / wiki-missing / None+none tokens / mixed, but not: `wiki_root=None` passed with a `wiki/`-prefixed raw string. Expected: silently dropped. Without the test, an implementer could let a `TypeError` or warning through.
**Fix:** Add one assertion: `resolve_existing_paths(["wiki/active/slug/foo.md"], project_root, None, wiki_root=None) == []`.

### [NIT] Card 15 Part B under-specified relative to Part A
**Step:** Card 15, Part B — holistic block in `run()`
**Issue:** Part A gives explicit numbered steps and code for the `ancestors_on_disk` computation; Part B says "Compute `all_creates_on_disk` similarly" without showing how the filter excludes paths already in `all_reads` or `[overview_path, *batch_files]`.
**Fix:** Add two-line pseudocode: `ancestors_on_disk = resolve_existing_paths([r for r in creates_union if r not in all_raw_refs], ..., wiki_root=wiki_root)` then `filter paths already in all_reads + [overview_path, *batch_files]`, matching Part A's level of detail.

## Verdict

REQUEST_CHANGES
One BLOCKING: requirements step presents wiki-prefix-blind code that directly contradicts the shared routing decision.