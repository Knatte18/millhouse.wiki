# Track _mill/briefs/ instead of gitignoring them — background

## Why

In agent-dispatch mode, the `--stage prepare` step of `millpy-implement.py`, `millpy-review-code.py`, and `millpy-fix.py` renders a brief to `_mill/briefs/<role>-<scope>-r<round>.md`, and the orchestrator writes the agent's response alongside it as `<brief>.out`. These are the actual prompts sent to implementer/reviewer/fixer agents and their raw responses — the full audit trail of what each sub-agent saw and said.

Today `_mill/briefs/` is gitignored (`.gitignore:40`). Consequence: the briefs are never committed, show up only as `?? _mill/` in `git status`, and are silently discarded when `/mill-cleanup` removes the worktree. The rest of the task state under `_mill/` (status.md, plan/, reviews/) *is* tracked on the task branch; briefs are the odd exception. The user wants the briefs preserved as part of the task record like reviews are.

## What needs to happen

1. Remove the `_mill/briefs/` line from the project `.gitignore` (and the seeded `.gitignore` template if one exists, so new hubs match).
2. Make the dispatch flow commit briefs on the task branch. Decide where: most naturally in mill-go (and mill-plan, which also renders review-plan briefs) after each prepare/finalize, or have the CLI prepare/finalize stages stage+commit the brief + `.out` themselves alongside their existing state commits.
3. Confirm the pre-merge cleanup commit (`git rm -r _mill`) correctly removes the now-tracked briefs from the squash diff — it already removes all tracked `_mill/` content, so briefs would be swept the same way and preserved under the `archive/<slug>` tag.

## Dependencies / open questions

- **Size.** Review briefs are large — observed ~100 KB each for `review-code-holistic-r{1,2}.md`, because the review prompt bulks in all reviewed source. Multiple rounds across plan + code + holistic can add several hundred KB of (largely duplicated source) to the branch history. This is almost certainly the original reason for the gitignore. Decide whether that cost is acceptable, or whether to track only a subset (e.g. the `.out` responses and the implementer/fix briefs, but not the source-bulked review briefs) — or store briefs without the bulked file bodies.
- **`.out` files.** Confirm both the `.md` brief and the `.md.out` response should be tracked, or only one.
- Scope is millhouse tooling only (`.gitignore`, mill-go/mill-plan SKILLs, possibly the prepare/finalize CLIs). No user-code impact.

## Related

- Surfaced while finalizing task `revise-ghissues-to-tasks` (the first agent-dispatch mill-go run on this machine).
- Sibling agent-dispatch bugs filed this session: millhouse #437 (bare `subagent_type`), #438 (junctions reported as `scope_violations`).
