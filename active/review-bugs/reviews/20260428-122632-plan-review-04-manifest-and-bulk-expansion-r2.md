# Review: 7 — par-B — Bug-rydding i review-subsystem — 04-manifest-and-bulk-expansion

```yaml
verdict: APPROVE
reviewer_model: sonnetmax
reviewed_file: 04-manifest-and-bulk-expansion
date: 2026-04-28
```

## Findings

### [NIT] Card 17 filter scope under-specified vs Card 16
**Step:** Card 17, step 2
**Issue:** Step 2 says "Filter out anything already in `source_files`" but Card 16's equivalent filter explicitly excludes `overview_path` and `batch_path` too (`reads_set = {*reads, overview_path, batch_path}`). Card 17 omits both, leaving a gap: if a creates_union entry resolves to the same Path as `overview_path` or one of `batch_files`, it will appear twice in the manifest and bulk. Card 17 also provides no code-snippet for the filter (unlike Card 16 which shows the full `reads_set` pattern), so the implementer must infer the code form from prose alone.
**Fix:** Update step 2 to read "Filter out anything already in `{*source_files, overview_path, *batch_files}`" and add a code example mirroring Card 16's `reads_set` pattern.

### [NIT] Tool-use path formatting inconsistent between Card 16 and Card 17
**Step:** Card 17, step 4 vs Card 16 step 3 tool-use branch
**Issue:** Card 16 renders paths as `- {p}` (plain); Card 17 renders them as `` - `{p}` `` (backtick-wrapped). Both backends produce the same logical section for the reviewer, so the inconsistency is purely cosmetic but will produce divergent prompt text for plan vs code reviews.
**Fix:** Pick one style; apply consistently. The backtick form (Card 17) is more readable in rendered Markdown — update Card 16's tool-use branch to match.

## Verdict

APPROVE
Two NITs; no blockers. Batch logic is sound and the manifest design is correct.