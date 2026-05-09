# codeguide-fixes-1

```yaml
slug: codeguide-fixes-1
layer: A
issues_consolidated: [#203, #210]
```

Codeguide-domain bug-fixes from GitHub issue triage 2026-05-09. Both are about codeguide's discoverability and default behavior for end-of-task workflows.

## Fixes

### #203 — Codeguide root resolver discoverability

When a repo uses sibling-mode codeguide (parallel repo, not inline), the agent has no obvious way to find the codeguide root. The resolver script exists at `${CLAUDE_PLUGIN_ROOT}/scripts/resolve.py` but is not surfaced in any skill instructions, so the agent ends up grepping the source tree and finding nothing.

**Fix:** Every `codeguide-*` SKILL.md (`codeguide-generate`, `codeguide-update`, `codeguide-maintain`, `codeguide-setup`) should:
- Pre-resolve the codeguide root via `${CLAUDE_PLUGIN_ROOT}/scripts/resolve.py` and inject it into the prompt context, OR
- Explicitly tell the agent to run the resolver first as a precondition.

### #210 — `/codeguide-update` default scope is empty after commits

`/codeguide-update` no-arg invocation defaults to "current git diff (staged + unstaged)". This is the right default for the `git-commit` flow (where it runs as part of staging). But for the post-commit case — where you want to update CG for everything done on a worktree/branch before opening a PR — the default returns an empty scope.

**Reproduction:** After per-card commits via mill-go's `git-commit` pipeline, `/codeguide-update` with no argument sees nothing in scope. Source files were updated and committed several commits ago; the diff is empty; the skill walks away.

**Fix:** When on a non-base branch, default scope = `<parent-branch>..HEAD UNION current-diff`. Read parent from `task/status.md` (or `_mill/status.md` post-task-33) or `git merge-base origin/main HEAD`. On `main`/`master`, fall back to current-diff-only (today's behavior).

**Workaround until fixed:** Pass an explicit scope: `HEAD~N`, `1d`, `2w`, or specific file paths.

## Out of scope

In the same end-of-task workflow, `codeguide-update` should also flag source files that have no doc (new modules added during the task) so the user can create the missing CG file. This depends on the default-scope fix above; the missing-doc check needs scope to even run. Fold into a follow-up task once #210 lands and we have empirical data on where the gaps are.
