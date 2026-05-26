# V3 wiki adoption follow-up bugs

## Why

After the V3 wiki daemon went live (TinyDB store + render-on-mutation), a cluster of edge-case bugs surfaced that were filed as separate GitHub issues during the adoption work. They are small individually but share the same surface (the daemon + render pipeline) and should be cleared in one task before the next consumer relies on V3 behavior.

## What needs to happen

- **#382** — `_ensure_daemon` does a bare TCP connect ping that succeeds against any process holding the recycled port. Replace with a full `OP_HEALTH` exchange (short timeout) so stale `.wiki-daemon.json` after abrupt kill is detected and the daemon respawns cleanly.
- **#383** — `_handle_remove_task` returns `ERR_NOT_FOUND` and skips `_render_and_commit_all` when the slug is absent. If a prior partial failure left store and rendered files inconsistent, a re-attempt does not reconcile. Always rerender after the store check, regardless of slug presence.
- **#384** — `wiki/_render.py:render` emits `proposal-<slug>.md` only for tasks with a non-empty body. The server then writes whatever `render` returned but never deletes old `proposal-*.md` for removed tasks. Compute orphan set and `os.remove`/`git rm` them as part of `_render_and_commit_all`.
- **#385** — `_junction.strip_all_in_worktree` only strips the junctions in `mill-config.yaml:junctions:` (currently `.wiki` and `.portals`). Older worktrees also have `.active`; without stripping it, `git worktree remove --force` fails with "Directory not empty". Either add `.active` to the config default or strip every junction discovered under the worktree.
- **#366** — `shutil.rmtree(ignore_errors=True)` silently leaves read-only files (git pack `.idx`/`.pack`) on Windows. Replace with `_safe_rmtree.safe_rmtree` (or an `onerror` callback that chmods + retries) so test teardown is reliable.
- **#376** — `millpy-fix.py` mis-classifies Windows daemon file-locking errors as `stuck_type: transient`. They are deterministic infrastructure failures, not retriable transients. Add a Windows-locking detector and route to `verify` (or new `infrastructure`) classification.

## Done when

All six issues closed; V3 wiki daemon survives an abrupt kill on Windows without manual `rm .wiki-daemon.json`; `git worktree remove` works on legacy worktrees.

## Sources

- #366, #376, #382, #383, #384, #385
