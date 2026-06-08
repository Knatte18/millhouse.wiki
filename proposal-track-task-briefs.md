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

## Scope addition (2026-06-08) -- switch reviewers to tool-use, drop bulking

We have now moved to Claude Code Agent-tool dispatch (see task subprocess-to-agents). A reviewer dispatched as an Agent can use Read/Grep/Glob to fetch exactly the source it needs, so **bulking source into the review prompt is no longer necessary when Claude is the reviewer**.

This directly resolves the size open-question above: review briefs were ~100 KB each *because* they bulked in all reviewed source. With tool-use reviewers there is no bulked body, so the briefs become small enough to track unconditionally -- no need to special-case review briefs or strip bulked bodies.

### Additional work for this task

1. Change all reviewer strategies from MODE "bulk" to MODE "tool-use" (see CLAUDE.md Review terminology: reviewer declares MODE). Audit `_reviewers.py` / `_reviewer_single.py` and the review backend (`_review_*.py`, `_review_common.py`) for every reviewer that currently declares "bulk".
2. Remove (or retire) the source-bulking path in `_review_common.py` (`_read_for_bulk` and the prompt assembly that inlines file bodies) once no reviewer uses bulk mode.
3. With bulking gone, drop the size-based carve-outs from the briefs-tracking plan: track all briefs + `.out` responses uniformly.

### Why this is one task

The briefs-tracking decision hinged entirely on brief size, and brief size was driven by bulking. Removing bulking and tracking briefs are the same change viewed from two ends -- splitting them would force an awkward "track briefs but strip bulked bodies" intermediate that tool-use mode makes unnecessary.
