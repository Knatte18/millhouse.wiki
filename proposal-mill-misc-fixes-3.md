# mill-misc-fixes-3

```yaml
slug: mill-misc-fixes-3
layer: A
issues_consolidated: [#206, #212]
```

Small independent mill-side bug-fixes from GitHub issue triage 2026-05-09.

## Fixes

### #206 — mill-go cleanliness gate flags pre-existing dirt

The cleanliness gate runs `git status --porcelain --untracked-files=no` after each implementer success and blocks the batch on any non-empty output. It does not snapshot the working tree at batch start, so any tracked-file modification that pre-dates `mill-go` (e.g. user-staged scratch edits left from prior sessions) trips the gate even when none of the implementer's commits touched those files.

**Reproduction (NORCE-DrillingAndWells, 2026-05-08):** Tripped file (`NORCE.Models.Program/Program.cs`) was visible at conversation start in `git status` and was not in any of the implementer's four commits — the gate still fired.

**Fix:** Capture `git status --porcelain` BEFORE invoking the implementer and only flag NEW or NEWLY-MODIFIED entries that appeared after the implementer ran. Pre-existing tracked-file modifications no longer trip the gate.

**Workaround until fixed:** `git stash push -- <pre-existing-file>` before re-running the gate.

### #212 — `/git-pr` doesn't enforce the task-files contract

When a user runs `/git-pr` on a task branch (reasonable when `git.require-pr-to-base: true` makes every merge go via PR), nothing strips `task/` first. The PR diff includes every plan file, status snapshot, fix-file, etc. If the PR is squash-merged, all of `task/` lands on main.

**Reproduction:** PR #108 on NORCE-DrillingAndWells/Models was created via `/git-pr` and accidentally included `task/discussion.md`, `task/plan/*`, `task/reviews/*`, `task/status.md` in the diff. Caught by the user during PR review; fixed manually with a `git rm -r task/` cleanup commit.

**Fix:** Two reasonable options:
1. **Auto-strip** — when run on a task branch (detected via `.millhouse/active.slug.md` presence, or via `task/status.md` presence), automatically add a cleanup commit removing `task/` before pushing. Same effect as `mill-merge`'s cleanup step, just done before PR creation rather than before merge.
2. **Refuse + redirect** — when `task/` is present, error out with: "this is a task branch — use `/mill-merge` instead, which handles task-files cleanup, archive tagging, and Home.md flip." Treat `/git-pr` as the path for non-task branches only.

**Recommendation:** Option 2. Stricter and avoids divergence between PR-creation paths.

After task 33 lands (rename `task/` -> `_mill/`), the detection target becomes `_mill/`.

## Related

- task 33 (mill-paths-cleanup) — defines the broader task-files contract and renames the directory.
