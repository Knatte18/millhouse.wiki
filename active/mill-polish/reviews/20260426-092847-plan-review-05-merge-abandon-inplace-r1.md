# Review: mill v2 housekeeping: fix, cleanup, and convenience — 05-merge-abandon-inplace

```yaml
verdict: REQUEST_CHANGES
reviewer_model: sonnetmax
reviewed_file: 05-merge-abandon-inplace
date: 2026-04-26
```

## Findings

### [BLOCKING] Entry guard halts before in-place detection
**Step:** Card 14 — mill-merge SKILL.md, Entry Step 1
**Issue:** The current SKILL.md Entry Step 1 explicitly halts when `cwd == main worktree entry` ("mill-merge must be run from a task worktree, not main"). In-place mode runs from the hub, which IS the main worktree. The new "Resolve in-place mode" step (placed after wiki sync) is unreachable — the guard fires first.
**Fix:** Card 14's SKILL.md requirements must include a modification to Entry Step 1: when `active.slug.md` exists in the hub's `.millhouse/` and no separate worktree dir is found, bypass the worktree-only guard before running the full in-place detection step.

### [BLOCKING] `cfg` sourcing unspecified in mill-abandon.py
**Step:** Card 15, Requirement 2 — `is_inplace(active_data, git_root, cfg)`
**Issue:** `is_inplace` requires a config dict (`cfg`) to check for a `spawn.worktrees_dir` override, but `mill-abandon.py` currently loads no config (no `config.yaml` or `config.local.yaml` merge). Card 15's requirements enumerate the in-place flow but never specify loading config before the call; an implementer following only these requirements would have no `cfg` value.
**Fix:** Add an explicit requirement step: "Load and deep-merge `<WIKI_PATH>/config.yaml` with `.millhouse/config.local.yaml`; pass the result as `cfg` to `is_inplace`."

### [NIT] Misleading Reads guidance in Card 15
**Step:** Card 15, Requirement 1 — "Identify where the worktree removal happens"
**Issue:** The current `mill-abandon.py` contains no worktree removal — it delegates to `mill-cleanup`. There is nothing to identify, making this instruction confusing.
**Fix:** Change to: "Note: the current script delegates worktree removal to mill-cleanup. In-place mode adds direct branch deletion here; no existing removal step needs to be relocated."

### [NIT] Task-specific `proposal-spawn-inplace.md` cleanup in general skill
**Step:** Card 14, Requirement 2 — SKILL.md update
**Issue:** Documenting "drop `wiki/proposal-spawn-inplace.md` as part of the squash-merge" in the general-purpose mill-merge SKILL.md embeds a one-shot mill-polish artifact. Future operators will encounter this instruction in unrelated tasks.
**Fix:** Move this note to `wiki/active/mill-polish/` (e.g., a `merge-notes.md`) and remove it from the SKILL.md entirely; it will be actioned by whoever runs `/mill-merge` for this task.

### [NIT] `prompt_stale_worktree` test coverage incomplete
**Step:** Card 14, Requirement 3 — `test-inplace.py`
**Issue:** The test only covers `input("1") → "inplace"`. Options 2 (`"worktree"`) and 3 (`"abort"`) are untested; option 3 is the recommended default per the batch decision.
**Fix:** Add two test cases: `input("2") → "worktree"` and `input("3") → "abort"`.

## Verdict

REQUEST_CHANGES — the Entry guard in mill-merge SKILL.md and the missing `cfg` sourcing in mill-abandon block the in-place path entirely.