# Review: 7 — par-B — Bug-rydding i review-subsystem — 05-need-context-resume-fallback

```yaml
verdict: REQUEST_CHANGES
reviewer_model: sonnetmax
reviewed_file: 05-need-context-resume-fallback
date: 2026-04-28
```

## Findings

### [BLOCKING] `resolve_existing_paths` never defined in the plan
**Step:** Cards 21, 22
**Issue:** Both cards import and call `resolve_existing_paths` from `_review_common`, but the current `_review_common.py` has no such function, Card 20 only adds `parse_missing_context` and `build_reattached_section`, and no shared decision or prior-batch description mentions introducing it.
**Fix:** Card 20 must also define `resolve_existing_paths(raw_paths, project_root, root, *, wiki_root) -> list[Path]` — a soft-fail resolver that resolves against `wiki_root` for `wiki/`-prefixed paths and returns only paths that exist on disk; distinct from the post-batch-02 hard-fail `resolve_ref_paths`. Add it to the module's public-API docstring and to Card 23's test coverage.

### [BLOCKING] retry_prompt resends full `prompt_text`, contradicting "no bulk reload"
**Step:** Card 21 (same pattern mirrored in Card 22)
**Issue:** `retry_prompt = build_reattached_section(missing_paths) + "\n\n" + prompt_text` passes the entire original artefact_section (all bulked files) as the follow-up message in a warm session, directly contradicting the shared decision "Resume reuses warm session — no bulk reload on retry, ~3× faster than fresh." If `resume=True` continues an existing conversation, the LLM already holds the full original prompt in its context; re-sending `prompt_text` doubles the bulk and erases the speed benefit of warm-session resume.
**Fix:** The retry prompt for a warm-session resume must be ONLY `build_reattached_section(missing_paths)` — the re-attached section is the sole new content the reviewer needs. If the reviewer's `run` implementation sends the full `prompt_text` as a new isolated call (not conversational append), the shared decision's "no bulk reload" claim must be corrected to match.

### [NIT] Retry-path ERROR dict adds fields absent from first-pass ERROR dict
**Step:** Card 22 Part A
**Issue:** The retry LLMError return adds `"session_id": None, "round": round_n` which are absent from the existing first-pass error format in `_review_one_batch` and from the holistic block in Part B, creating two divergent dict shapes for the same "ERROR" verdict.
**Fix:** Confirm whether batch 03 normalises the dict shape across all call sites; if so, apply the same shape consistently to both first-pass and retry ERROR entries in both Part A and Part B.

## Verdict

REQUEST_CHANGES
Two blocking gaps: `resolve_existing_paths` is undefined, and retry_prompt construction contradicts the warm-session shared decision.