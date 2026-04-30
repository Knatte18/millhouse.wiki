## mill-merge PR fallback — background

### #90 — mill-merge: auto-switch to PR path on branch-protection rejection

When `wiki/config.yaml` has no `git:` block, mill-merge takes the direct path (default `git.require-pr-to-base: false`) and runs squash-merge + push. If the remote enforces PRs via branch protection, `git push` is rejected. mill-merge halts fatally. The user must manually: (1) `git reset --hard origin/main` to undo the orphan squash, (2) push child branch, (3) `gh pr create`, (4) set `phase: pr-pending`, (5) release merge lock.

This is exactly the PR path the skill already supports — only missing a routing decision.

### Suggested fix

On direct-path `git push` failure with branch-protection language (`Changes must be made through a pull request`, `repository rule violations`, `protected branch`):
1. Soft-reset parent back to `origin/<parent>` (squash never landed remotely).
2. Switch to PR path: push child branch, `gh pr create`, append `pr-pending` phase, release merge lock.
3. Print one-liner: "suggest setting `git.require-pr-to-base: true` in wiki/config.yaml".

### Documentation gap

Default `wiki/config.yaml` shipped by `mill-setup` has no `git:` block. Add:
```yaml
# Uncomment if your remote enforces PRs to the base branch.
# git:
#   require-pr-to-base: true
#   base-branch: main
```

### Context

Observed in `NORCE-DrillingAndWells/Models` task `numerical-regression-gate`. Manual recovery: PR #102.
