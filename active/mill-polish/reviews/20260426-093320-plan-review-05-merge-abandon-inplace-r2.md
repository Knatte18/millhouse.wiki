# Review: mill v2 housekeeping: fix, cleanup, and convenience — 05-merge-abandon-inplace

```yaml
verdict: REQUEST_CHANGES
reviewer_model: sonnetmax
reviewed_file: 05-merge-abandon-inplace
date: 2026-04-26
```

## Findings

### [BLOCKING] One-shot task note embedded in reusable SKILL.md
**Step:** Card 14, Requirement 2 (last bullet)
**Issue:** Plan explicitly calls this "(One-shot side effect specific to the mill-polish merge)" then instructs the implementer to add it to `mill-merge/SKILL.md`. After mill-polish merges to main, every future `/mill-merge` invocation will carry the instruction "drop `wiki/proposal-spawn-inplace.md`" — irrelevant noise in a general-purpose skill.
**Fix:** Remove this bullet from the SKILL.md requirements; track the cleanup in the task's `status.md` merge-checklist instead (a prose note under the existing `phase:` section is sufficient).

### [NIT] `is_inplace` bool cannot express the stale-worktree state
**Step:** Cards 14 and 15 — `is_inplace` signature and stale-worktree handling
**Issue:** `is_inplace` returns `bool`. Both callers (SKILL.md instructions and `mill-abandon.py`) need to separately determine "branch matches but worktree dir also exists" to decide when to call `prompt_stale_worktree`, but the plan gives no mechanism for this dual detection (a second helper, a trio return, or explicit branch-check in the caller).
**Fix:** Specify the detection path explicitly: e.g., the caller checks `active_data["branch"] == current_branch AND (worktrees_dir / slug).exists()` before calling `is_inplace`, or change `is_inplace` to a three-state function.

### [NIT] Misleading parenthetical may cause incomplete in-place abandon
**Step:** Card 15, Requirement 3 — wiki `active/<slug>/` removal
**Issue:** "(existing flow already handles this)" is incorrect — the current `mill-abandon.py` does not remove `wiki/active/<slug>/`; it only updates `status.md` and defers to mill-cleanup. An implementer reading this parenthetical may skip writing the removal code.
**Fix:** Remove the parenthetical; state plainly that the in-place path must call `shutil.rmtree(wiki_path / "active" / slug)` followed by `_wiki.write_commit_push`.

### [NIT] Test plan specifies subprocess-call inspection without bridging the trampoline
**Step:** Card 15, test cases for in-place and stale-worktree abandon
**Issue:** The plan says "mock `_subprocess_util.run` and inspect args" to assert `git branch -D` is called, but the existing `test-abandon.py` uses a subprocess-trampoline model where module-level mocks must be injected at trampoline-write time. The plan doesn't specify how the test collects subprocess breadcrumbs across the process boundary.
**Fix:** Specify the collection mechanism — e.g., mock `_subprocess_util` in the trampoline to append calls to a temp file, and assert on that file from the outer test — so the implementer has a clear pattern to follow.

## Verdict

REQUEST_CHANGES
Remove the task-specific SKILL.md instruction; the three NITs are low-risk but the stale-detection gap will silently skip `prompt_stale_worktree` calls.