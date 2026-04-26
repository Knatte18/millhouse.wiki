I have enough information to write the review.

---

# Review: mill v2 housekeeping: fix, cleanup, and convenience

```yaml
verdict: APPROVE
reviewer_model: sonnetmax_tool
reviewed_file: C:\Code\millhouse\wiki\active\mill-polish\discussion.md
date: 2026-04-26
```

## Findings

### [NOTE] Mill-merge artifact path is misleading
**Section:** Technical Context — Files/modules touched  
**Issue:** The entry `plugins/mill/scripts/mill-merge.py (or skill)` implies a `.py` file that does not exist; the correct artifact is `plugins/mill/skills/mill-merge/SKILL.md`, and Step 1 of that skill currently halts when CWD is the main worktree — a check that must also change for in-place tasks.  
**Fix:** Replace the table entry with `plugins/mill/skills/mill-merge/SKILL.md` and note that Step 1's main-worktree halt guard must be updated alongside the in-place detection logic.

### [NOTE] A11 missing Rejected line
**Section:** Decision A11  
**Issue:** Every other decision section includes a `Rejected:` line; A11 does not, breaking the consistent format reviewers and plan writers rely on.  
**Fix:** Add `Rejected: skip — enforces A9's mandate; consistent with A8.` (or equivalent).

## Verdict

APPROVE  
Discussion is complete and well-specified; two format inconsistencies, zero blocking gaps.