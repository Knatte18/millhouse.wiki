# mill-go-runtime-bugs — background

## Why

A cluster of behavioral bugs accumulated across mill-go, mill-start, mill-plan, mill-merge, and mill-merge-in that cause silent data loss, blocked automation, or incorrect halts. All observed in production runs.

## What needs to happen

- **#278:** Holistic code-review reviewer drifts into implementer voice — parser fails with "no `yaml block found". Fix prompt or parser to handle the drift case.
- **#279:** mill-start --auto: round-cap blocks fix-loop even when progress is being made. Add progress-vs-non-progress check before applying cap.
- **#281:** mill-plan validator `missing-overview` halt fires on SKILL.md/config path drift (plan exists at `task/plan/00-overview.md` but validator looks at `_mill/plan/`). Fix validator path resolution.
- **#282:** Implementer exits 'success' with no JSON + cleanliness gate blind to prior-batch uncommitted files = silent loss of work. Add JSON presence check and uncommitted-files gate across batch boundaries.
- **#283:** PLUGIN_ROOT in mill-go Entry Step 0 hardcodes the main worktree — self-modifying tasks run against unmodified scripts. Fix to resolve from current worktree.
- **#285:** mill-merge Step 5 reads `task:` field from status.md after Step 4 already deleted it via `git rm -r _mill/`. Read the field before Step 4 and pass it forward.
- **#287:** implementer-brief missing explicit ban on `cd <parent-worktree>`. Add the cross-worktree isolation rule verbatim.
- **#289:** `_mill/status.md` silently deleted from working tree between discussion-review rounds in mill-start auto mode. Investigate and add safeguard.
- **#290:** mill-go Resume: `--resume` flag rejected by `millpy-implement.py` for state:running batches (CLI requires `--review-file`). Fix resume path for interrupted implementers.
- **#292:** mill-merge-in verify step: `PLUGIN_ROOT` resolves to main worktree, missing task-branch test files. Rewrite `${PLUGIN_ROOT}` to task worktree's local plugin path during verify.
