# Review: (bug 1) Worktree context-fixes: parent.txt fallback + path resolution

```yaml
verdict: GAPS_FOUND
reviewer_model: sonnetmax_tool
reviewed_file: wiki/active/mill-merge-parent-fallback/discussion.md
date: 2026-04-27
```

## Findings

### [GAP] `read_branch` fallback formula contradicts itself
**Section:** `## Technical Context` (§`_status.py` patterns, line 27) vs `## Testing` (line 191)
**Issue:** Technical Context specifies `cfg["spawn"]["branch_prefix"] + slug` (no separator); Testing specifies `cfg["spawn"]["branch_prefix"] + "/" + slug` (or `slug` when prefix empty). Both `mill-spawn.py:152` and `mill-claim.py:210` confirm `f"{branch_prefix}/{slug}" if branch_prefix else slug` — the "/" is required. A plan writer reading only Technical Context would produce an incorrect fallback.
**Fix:** Align Technical Context to the tested formula: `cfg["spawn"]["branch_prefix"] + "/" + slug` when prefix is non-empty, else `slug`.

### [GAP] `mode='worktree'` fate contradicts between Decision and Scope/Tech Context
**Section:** `## Decisions → no-claim-halt` (line 68) vs `## Scope` (line 31) and `## Technical Context` (line 148)
**Issue:** The Decision states "Remove `mode='worktree'` entirely (it had no other consumer)." Scope and Technical Context both state the label "remains in use for claimed-task worktrees" and "stays." These are different implementations — remove-all versus remove-only-the-unclaimed-branch.
**Fix:** Strike the "Remove `mode='worktree'` entirely" sentence from the Decision; replace with "Remove only the `ActiveError → mode='worktree'` unclaimed branch; the label stays for claimed-worktree paths."

### [NOTE] `_status.py` module Public API docstring not in Scope
**Section:** `## Scope` (§`_status.py`)
**Issue:** The module-level `Public API:` block (currently lists `render_initial`, `read_full`, `read_parent_branch`, …) does not appear in the Scope's update list, though two new public functions (`read_slug`, `read_branch`) are being added.
**Fix:** Add "update module-level `Public API:` docstring to list `read_slug` and `read_branch`" to the `_status.py` Scope bullet.

## Verdict

GAPS_FOUND
Two internal contradictions that would force a plan writer to guess; resolve before planning.