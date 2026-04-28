# Review: 7 — par-B — Bug-rydding i review-subsystem — 02-resolve-ref-paths-refactor

```yaml
verdict: REQUEST_CHANGES
reviewer_model: sonnetmax
reviewed_file: 02-resolve-ref-paths-refactor
date: 2026-04-28
```

## Findings

### [BLOCKING] Card 8: `wiki_root` not threaded into `_review_one_batch`
**Step:** Card 8, step 5
**Issue:** Step 3 explicitly calls out `creates_union` as "a new positional argument" to `_review_one_batch`, but step 5 uses `wiki_root` inside `_review_one_batch` without ever adding it as a parameter or specifying how it arrives there. `_review_one_batch` currently has no `wiki_root` parameter; the variable would be a `NameError` at runtime.
**Fix:** Add `wiki_root: Path` as a parameter to `_review_one_batch` in step 3 alongside `creates_union`, and update the `ex.submit(...)` call site to forward it.

---

### [NIT] Batch scope "four keyword-args" is a typo
**Step:** Batch Scope, first paragraph
**Issue:** "resolve_ref_paths gains four keyword-args (`creates_union`, `wiki_root`, `caller_label`)" lists three items, not four.
**Fix:** Change to "three keyword-args".

---

### [NIT] Card 7 error message omits "not on disk" vs Shared Decision
**Step:** Card 7 hard-fail body; Shared Decision "hard-fail in `resolve_ref_paths`"
**Issue:** Shared Decision specifies `"not in plan creates_union, not on disk; resolved candidate: {candidate}"` but Card 7 specifies `"not in plan creates_union; resolved candidate: {candidate}"` — omits the "not on disk" clause that makes the message unambiguous.
**Fix:** Add `", not on disk"` to the error string in Card 7 to match the Shared Decision.

---

### [NIT] Card 5: "copy the regex constants" is ambiguous
**Step:** Card 5, requirement item 2
**Issue:** `_RE_REFS_HEADER` and `_RE_REFS_SUB` are already module-level constants in `_review_common.py`; `compute_creates_union` lives in the same file and will naturally reference them. "Copy the regex constants" risks an implementer creating duplicate local definitions.
**Fix:** Rephrase to "use the existing module-level `_RE_REFS_HEADER` / `_RE_REFS_SUB` constants directly".

---

### [NIT] Card 8 step 7 conflicting conditional vs mandate
**Step:** Card 8, step 7
**Issue:** "Wrap each in `try/except ReviewError as exc:` only if you want to convert… Do this for `_review_one_batch`" — the "only if you want to" framing immediately contradicts the "Do this" mandate.
**Fix:** Remove the conditional clause; say directly "Wrap the body of `_review_one_batch` in `try/except ReviewError as exc:` to convert hard-fail errors to an ERROR verdict entry."

## Verdict

REQUEST_CHANGES
Card 8 leaves `wiki_root` out of `_review_one_batch`'s parameter list, guaranteeing a NameError.