# Rename mill-* scripts to millpy-* — background

## Why

Both Python scripts and skills share the  prefix. Examples of the confusion:

- User says "kall mill-merge" → CC reflexively looks for  (does not exist — it is a skill)
- User says "kall mill-add" → CC could mean either the SKILL or the SCRIPT (both exist with same name)
- New contributors cannot tell at a glance which mill commands are CLI scripts vs orchestration skills

This is a recurring issue — see [Skill-first reflex in mill repo](feedback memory) and the user has flagged it multiple times in this session alone (2026-04-27).

## Proposal

Rename every executable Python script in  from  to . Helper modules () keep their underscore-prefix convention. Skills keep  (since they are user-facing, not file-suffixed).

After rename:
-  — clearly a script
-  — clearly a skill
- No ambiguity in conversation

## Scope

### Files to rename in 

17 scripts as of 2026-04-27:
- mill-abandon, mill-add, mill-claim, mill-cleanup, mill-color, mill-fetch-issues, mill-inspect, mill-list, mill-review-code, mill-review-discussion, mill-review-plan, mill-skills-index, mill-spawn, mill-status, mill-terminal, mill-vscode, mill-worktree

### Files to update

- All SKILL.md files that reference  — search-and-replace to 
-  — update  constant (currently "mill-X" → should become "millpy-X")
-  template path resolution
- Any internal Python imports (likely none, since scripts use  not import)
-  — adjust for new naming
-  SKILL.md examples (uses )
-  SKILL.md (any direct script invocations)
-  — likely no change (operates on directories, not script names)
- README, docs, CLAUDE.md if they reference scripts by name

### Files to regenerate after rename

-  shortcut wrappers (Phase 4.7 of mill-setup will re-create them with new names — so re-run mill-setup post-merge)

### Existing tasks affected

None — all 14 backlog tasks reference behavior, not specific script names. But the implementer of this task should verify no proposal file mentions  etc. that would become stale.

## Open questions

1. Is  the right prefix, or would  /  /  (underscore) be clearer?  was the user'''s suggestion; alternatives worth considering during implementation.
2. Do we also rename existing helpers ( etc.)? No — those are clearly module-prefixed already and not user-callable.
3. Backwards-compat: keep symlinks from  →  for one release? Or hard rename? Hard rename is cleaner; mill is pre-1.0, no external consumers.

## Related

- Memory:  (recurring CC mistake)
- Reported during this session 2026-04-27 after user repeated correction
