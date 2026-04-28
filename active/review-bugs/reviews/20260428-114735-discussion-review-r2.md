Now I have enough verified context to write the review.

# Review: 7 — par-B — Bug-rydding i review-subsystem

```yaml
verdict: APPROVE
reviewer_model: sonnetmax_tool
reviewed_file: wiki/active/review-bugs/discussion.md
date: 2026-04-28
```

## Findings

### [NOTE] Manifest scope in tool-use mode not stated
**Section:** § NEED_CONTEXT prevention decision
**Issue:** The discussion says the manifest goes "at the top of the bulked artefact section," implying bulk mode only. `_build_artefact_section` in `_review_code.py` has two separate branches (bulk / tool-use); in tool-use mode the reviewer can verify file presence via Read, making the manifest redundant. The plan writer has no signal on which branch gets the manifest.
**Fix:** Add one clause: "manifest applies to the bulk-mode branch only; tool-use mode already surfaces missing files through Read failures."

### [NOTE] `creates_union` extraction API not named in write surface
**Section:** § creates_union scope decision / Technical context
**Issue:** `parse_batch_refs` returns a flat list of all refs (Reads + Modifies + Creates), with no category filter. The decision says "parse_batch_refs-equivalent extraction restricted to the `Creates:` field," but neither a new helper name (e.g. `parse_creates_refs`) nor a filter parameter is specified. The unit-test surface for `test-review-common.py` lists no test case for this new parsing surface.
**Fix:** Name the extraction approach (new helper, extended param, or inline) and add its name to the `test-review-common.py` test list so the plan writer doesn't miss unit coverage.

### [NOTE] NEED_CONTEXT retry — claimed-missing file parsing format implicit
**Section:** § NEED_CONTEXT prevention decision (recovery fallback)
**Issue:** The backend retry prepends "claimed-missing files" to the resume prompt, but the discussion doesn't specify how the backend identifies those files from the reviewer's NEED_CONTEXT response. The mill-go skill uses `## Missing context` section parsing; the discussion doesn't confirm this format is reused by the backend, nor does it say to re-attach all bulked files as a simpler alternative.
**Fix:** Add one line: either confirm the backend parses `## Missing context` (same convention as the skill) or state it re-attaches the full source file set rather than parsing specific paths.

## Verdict

APPROVE
Three minor NOTEs; no ambiguity that would block a plan writer.