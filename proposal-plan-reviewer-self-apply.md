## Plan reviewer self-applying layout changes — background

### #94 — mill-plan: plan reviewer approves plans that strand in-flight task state

The `container-restructure` plan retargeted `wiki/config.yaml` `paths:` to worktree-relative in batch 03 (Card 14) and gated migration on "no in-flight tasks" in batch 05 (Card 23). The task was itself in-flight. As soon as Card 14 landed, every reviewer/cleanup script expected `<worktree>/plan/` etc., but those files still lived at `<wiki>/active/<slug>/`. The batch-05 migration refused to run while the task was in flight.

mill-go bridged this manually at runtime (commit `fd7ee7f` — "chore(bootstrap): copy task state from wiki/active/ to worktree root"), plan-deviation that should not be required.

The plan went through THREE review rounds (r1–r3) and was approved despite this gap. The reviewer pattern misses self-applying plans where the layout change applies to the task shipping the change.

### Fix sketch

Plan-reviewer should check: does the plan modify layout/paths/conventions that the task itself runs under? If yes, require explicit bootstrap step or carve-out.

Concrete rule: scan batch files for `wiki/config.yaml` mutations that change `paths:` or layout invariants. Cross-check against any `--halt-on-in-flight` migration logic. Flag if both present without a bootstrap card.

### Fix location

- `plugins/mill/templates/plan-review-*.md` — add reviewer rule
- Optionally: `plugins/mill/scripts/_review_plan.py` — programmatic pre-check before LLM review
