Remove the per-batch review stages (`plan-review.batch` and `code-review.batch`) permanently.
They were disabled almost immediately after introduction because they were too expensive (`rounds: 0`, `reviewer: null` in the hub config), and nothing uses them.

## Scope

Delete the code paths, config, templates, docs and tests for batch-level plan review and batch-level code review.
The holistic reviews (`plan-review.holistic`, `code-review.holistic`, `discussion-review.holistic`) stay untouched.
Unrelated uses of the word "batch" stay: plan batches, the batch DAG, `max_cards_per_batch`, `max_batch_context_tokens`, per-batch `verify:`, and implementer/fixer dispatch per batch.

## Known places (from a first grep, not exhaustive)

- Config: `roles.plan-review.batch` and `roles.code-review.batch` in `mill-config.yaml` and `plugins/mill/templates/mill-config.yaml`; the `MILL_PLAN_BATCH_REVIEWER` / `MILL_CODE_BATCH_REVIEWER` env overrides in the template header; `rename_detect_pct` ("per-batch code review") if it only serves batch review.
- Templates: `review-plan-batch.md`, `review-code-batch.md`; check whether `fixer-batch-brief.md` is only used for batch-review fixes before removing it.
- Scripts: `_review_plan.py`, `_review_code.py`, `_review_common.py`, `_config.py`, `_prior_blocking.py`, `millpy-review-plan.py`, `millpy-review-code.py`, `millpy-review-summary.py`.
- Skills: the per-batch review step in `mill-go-base/SKILL.md` (including the "per-batch review disabled" approve branch and the `approved-<batch>` phase handling) and the batch-review mentions in `mill-plan/SKILL.md`.
- Tests: `test-config.py`, `test-review-plan-flow.py` and any other test that exercises the batch stage.

## Care points

- Existing `mill-config.yaml` files and `config.local.yaml` overrides that still carry a `batch:` block must not crash config loading; decide between ignoring and rejecting the stale keys.
- Status/phase history written by older tasks may contain batch-review phases; `millpy-review-summary.py` must still read them.
- Check every reference in `SKILLS.md`, `doc/` and `plugins/mill/templates/review-output.schema.md`.
- Run the full unit suite; the suite must stay green.
