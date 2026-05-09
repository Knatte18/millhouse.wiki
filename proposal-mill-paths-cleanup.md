# mill-paths-cleanup

```yaml
slug: mill-paths-cleanup
layer: C
depends_on: [35 (mill-path-resolution-audit)]
issues_consolidated: [#201, #204, #208, #209, #211, #213]
```

Coupled cleanup of working-state location, portals semantics, hub junctions, and a few related wiki/CLAUDE.md drift issues. Ten strands consolidated into one task because they all touch the same surface (mill-spawn/merge/cleanup, wiki/config.yaml, CLAUDE.md, every SKILL.md).

## Strands

1. **Rename `task/` -> `_mill/`** (originally GitHub #201). Underscore prefix signals "system file" — git-tracked, but mill-managed and removed by mill-merge before squash. The name `task/` was vague; `_mill/` makes ownership explicit. Mechanical string-replace across skills, scripts, templates, tests, CLAUDE.md.

2. **Portals redesign back to original intent.** `portals/<slug>` points directly at `wts/<slug>/_mill/` (the worktree's working-state dir). Drop the wiki/active mechanism entirely: stop writing `wiki/active/<slug>/task.md` from mill-spawn; remove existing `wiki/active/` content; remove the directory from wiki/config.yaml's resolution path. Wiki has zero involvement in portals. (Issues #204, #208, #211.)

3. **Hub junction inventory cleanup.**
   - Drop `.others` (legacy name; not in wiki/config.yaml junctions list).
   - Drop hub-self-portal `portals/<repo> -> wts/<repo>` (mill-setup Phase 3.7); `portals/X` always means `wts/X/_mill/` per (2). Hub doesn't have its own portal entry unless it has an in-place active task.
   - Keep hub's `.active` (singleton pointing to last-spawned task), but mill-merge must clear it when merging the task it points to.
   - Add `.portals` junction at hub root (and task-worktree root) — points to `<container>/portals/`. Lets any worktree browse all active tasks via `cd .portals/<slug>`.

4. **Drop `tasks.md` hardlink.** The hub's hardlink to `wiki/Home.md` looks fine, but the markdown links inside (`(proposal-X.md)`) resolve relative to hub-root, where the sibling files don't exist — every link is dead. With `.wiki/` junction at hub root (created by mill-setup), operator opens `.wiki/Home.md` directly and all links work because the file's neighbours are present in the wiki repo. Remove the `hardlinks: { tasks.md: ... }` block from wiki/config.yaml + templates/wiki-config.yaml; remove `/tasks.md` from .gitignore mill-managed block; update mill-setup Phase 4.5b/Phase 8.

5. **mill-cleanup extension.** Orphan-scan must rydde stale `portals/<slug>` when `wts/<slug>/` is gone (currently leaks portal entries when a worktree is removed without going through mill-merge).

6. **mill-merge teardown.** When a task merges, defensively clear hub's `.active` if it points to that task. Prevents the "stale `.active` pointing at [done] task" symptom observed during the 2026-05-08 session.

7. **CLAUDE.md update.** Path-invariants block: new junction inventory diagram, `_mill/` instead of `task/`, no tasks.md, no wiki/active.

8. **Unicode-in-output cleanup + rule.** `millpy-cleanup.py:215` prints `->` (right-arrow) which crashes on Windows default cp1252 stdout (`UnicodeEncodeError: 'charmap' codec can't encode`). `millpy-migrate-layout.py` has the same issue at lines 118, 120, 471, 483, 523, 541. Sweep every `print(...)` and `_log(...)` call across `plugins/mill/scripts/` for non-ASCII characters (arrows, check-marks, etc.) and replace with ASCII. Docstrings and comments may keep them; only output-path strings are at risk. **Add to CLAUDE.md:** rule banning Unicode in stdout/stderr/log output — Windows default cp1252 encoding crashes on it. ASCII-only for any string that may end up printed.

9. **Document the task-files contract** (#213). Write `plugins/mill/doc/task-files-contract.md` formalising the invariant: per-task working state is git-tracked on the task branch, never merged to main, never written to the wiki. Pin from `mill:workflow` and `mill:mill-merge` SKILL.md. Document the recovery path (archive tag, `git fsck --lost-found`).

10. **`$CLAUDE_PLUGIN_ROOT` empty in Bash subshell** (#209). Beyond #196's doc-fix in task 32, address the underlying issue: mill-setup Phase 4.7 must also set `CLAUDE_PLUGIN_ROOT` as a Windows user env var (same mechanism it already uses for `PYTHONPATH`). Update SKILL.md examples to derive plugin root from `PYTHONPATH` as fallback when `$CLAUDE_PLUGIN_ROOT` is empty.

## History

Slug renamed from `task-dir-rename` (Layer Z, narrow scope) to `mill-paths-cleanup` (Layer C, broad cleanup) on 2026-05-08 when scope was consolidated.
