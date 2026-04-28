# Batch: mill-plan-skill-prequote

```yaml
task: 1 — par-A — YAML-quoting i alle writers
batch: mill-plan-skill-prequote
cards: 1
verify: null
depends-on: [yaml-writer-helper]
```

## Batch Scope

Update `plugins/mill/skills/mill-plan/SKILL.md` Phase: Plan section so
the next mill-plan run pre-quotes every YAML-bound token via
`_yaml_writer.quote_scalar` before passing the values to
`_render.render`. Pure docs change; no source code touched. The
template renders happen inside the SKILL's Claude-driven Python flow
(at runtime, not at test time), so the contract lives in the SKILL
prose, not in a Python helper.

The batch is parallel-safe with `adopt-helper-in-writers` because they
modify disjoint files (`_status.py`/`_active.py`/`_builder_lock.py` vs
`SKILL.md`). Both depend only on `yaml-writer-helper` for the helper
to exist when the SKILL prose references it. Verify is `null` because
the SKILL is consumed by Claude at runtime, not by a test harness;
incorrect prose would surface as a future task's mill-plan run again
producing broken YAML — which Batch 1's helper-test already locks
against (the SKILL author would not write `quote_scalar` on a
non-string, etc.).

## Cards

### Card 9: mill-plan SKILL.md pre-quote tokens prose update

- **Reads:**
  - `plugins/mill/skills/mill-plan/SKILL.md`
  - `plugins/mill/scripts/_yaml_writer.py`
  - `plugins/mill/scripts/_render.py`
  - `plugins/mill/templates/plan-overview.md`
  - `plugins/mill/templates/plan-batch.md`
- **Modifies:**
  - `plugins/mill/skills/mill-plan/SKILL.md`
- **Creates:** none
- **Requirements:**
  In `plugins/mill/skills/mill-plan/SKILL.md` Phase: Plan section
  (currently steps 1–3 of the "Write the files." subsection), insert
  a new instruction immediately before step 1 (the
  `plan-overview.md` render):
  > **Pre-quote YAML-bound tokens.** Every token whose substituted
  > value lands in a fenced ```yaml``` block of a rendered file MUST
  > be passed through `_yaml_writer.quote_scalar` before being
  > supplied to `_render.render`. The render engine substitutes
  > tokens verbatim; quoting is the caller's responsibility. Tokens
  > affected: `<TASK_TITLE>`, `<SLUG>`, `<STARTED>`,
  > `<PARENT_BRANCH>`, `<BATCH_NAME>`, `<BATCH_SLUG>`. Concretely:
  > ```python
  > from _yaml_writer import quote_scalar
  > tokens = {
  >     "TASK_TITLE":    quote_scalar(task_title),
  >     "SLUG":          quote_scalar(slug),
  >     "STARTED":       quote_scalar(_timestamp.now_utc_compact()),
  >     "PARENT_BRANCH": quote_scalar(parent_branch),
  > }
  > overview_text = _render.render(template_path, tokens)
  > ```
  > Apply the same rule when rendering `plan-batch.md` for each batch
  > (`<BATCH_NAME>`, `<BATCH_SLUG>` go through `quote_scalar` too).
  Then update steps 1 and 3 to reference "the pre-quoted tokens dict"
  rather than re-listing the token names — the new instruction owns
  that list. Keep the existing card-numbering rule, the
  self-validate step, and the commit step unchanged.
  Do not edit any other section of the SKILL (Entry, Phase: Plan
  Review, Phase: Handoff, Timestamps, Principles, Board discipline).
  This card is scoped narrowly so future SKILL evolutions in those
  sections can land independently.
- **Commit:** `task: yaml-colon-quoting — mill-plan SKILL prescribes pre-quote of YAML-bound tokens`

## Batch Tests

`verify: null` because the SKILL is consumed by Claude at runtime, not
by a test harness. The contract that the new prose ensures
(every YAML-bound token is `quote_scalar`-quoted) is exercised in
practice by every future `mill-plan` run — Batch 1's
`test-yaml-writer.py` already locks the helper's behaviour, so a
future mill-plan that follows this prose will produce YAML-safe
output by construction.

The card's review focus should be: (1) the prose is unambiguous, (2)
every YAML-bound token in both templates is enumerated, (3) the
`_yaml_writer` import path is correct, (4) the example code block
matches the helper's actual signature.
