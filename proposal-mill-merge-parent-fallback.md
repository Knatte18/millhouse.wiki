## Summary

`mill-merge` og `mill-cleanup` leser parent-branch utelukkende fra `status.md`. Worktrees laget av `mill-worktree` har ingen `status.md` og kan dermed ikke merges/cleanup-es automatisk. Fix: les `.millhouse/parent.txt` som fallback.

## Scope

Lite, fokusert: i `mill-merge.py` og `mill-cleanup.py`, når `status.md` mangler eller ikke har `parent:`-key, fall tilbake til å lese `.millhouse/parent.txt` (single-line plain text).

## Original GitHub issues (verbatim)

### Issue #24 — mill-merge/mill-cleanup: fall back to .millhouse/parent.txt when status.md absent

**Labels:** (no labels)

## Background

`mill-worktree create` writes a parent branch to `<worktree>/.millhouse/parent.txt` (a single-line plain text file) so the worktree's origin branch is tracked without claiming a wiki task.

## Gap

`mill-merge` and `mill-cleanup` currently read the parent branch exclusively from `status.md`. Worktrees created by `mill-worktree` have no `status.md` (no wiki claim), so they cannot be merged or cleaned up by the mill scripts without manual git work.

## Fix needed

In `mill-merge` and `mill-cleanup`: when `status.md` is absent or has no `parent:` key, fall back to reading `.millhouse/parent.txt`. This allows `mill-worktree`-created worktrees to participate in the standard merge/cleanup flow.

Added as a `TODO(mill-merge,mill-cleanup)` comment in `mill-worktree.py`.
