# Fix prose skill: staleness rule and missing loads — background

## Why

Two gaps in `plugins/mill/skills/prose/SKILL.md`, both raised by the user, both scoped as edits to the prose skill and what loads it.

### 1. Prose lets in content that goes stale immediately

GitHub issue: https://github.com/Knatte18/millhouse/issues/1123

Observed in a sibling repo's `CLAUDE.md`: a table of test counts and runtimes ("1227 tests", "~45 s"), and prose stating "Its 2500 steps are ~3m25s ... against 20 s for the other twelve fixtures combined." None of that is what the reader needs — a one-line source change forces an unrelated doc edit to keep the number honest, and nothing signals when it goes stale.

The user's broader point: this isn't only about numbers. Any prose that names a specific, easily-outdated detail has the same failure mode — e.g. listing which functions call a given function, or naming a function/file by name inside a descriptive sentence where the name can drift on a rename. `code-comments`'s content may have the same gap (it builds on `prose`'s rules) and should be checked too.

loomyard's prose skill already carries a version of the numeric case: https://raw.githubusercontent.com/Knatte18/loomyard/refs/heads/main/plugins/scribe/skills/prose/SKILL.md — a "Never pin a count" section, between "Say it once" and "Line breaks", saying to name the source instead of the tally ("the suite's tests", not "the suite's 1227 tests") and exempting a measurement report of one specific run (a benchmark table, a results document, a captured baseline) which records a point in time and isn't claiming to stay true.

Use that section as the base, then broaden it per the user's ask: the rule should cover any stale-prone specific in standing prose, not just counts — a caller list, a named function/file cited descriptively rather than as a stable identifier, anything a reader could instead derive by looking. Keep the same measurement-report exemption.

### 2. `prose` is not actually loaded where it needs to be

`mill:conversation`'s own SKILL.md already says "Load `prose` first — this skill assumes those rules already apply", but that line alone does not make agents load it — every *caller* that tells an agent to load `mill:conversation` must itself say to load `mill:prose` first, explicitly, or the agent skips it.

Confirmed correct already (say "Load `mill:prose`, then `mill:conversation`" or equivalent, prose first):
- `mill-start/SKILL.md` Entry Step 0
- `mill-plan/SKILL.md` Step 0
- `mill-go-base/SKILL.md` Step 0b

Confirmed missing:
- `handoff/SKILL.md` — its emitted handoff document's first line tells the next agent to load `mill:conversation` only; needs `mill:prose` first.
- The per-batch implementer/fixer dispatch: `_agent_dispatch.language_skills_directive()` in `plugins/mill/scripts/_agent_dispatch.py` builds the `<LANGUAGE_SKILLS>` block rendered into `implementer-brief.md` and `fixer-batch-brief.md`/`fixer-holistic-brief.md` — it names `code-quality` plus per-language skills, never `prose` or `conversation`, even though these dispatches write commit messages, free-text summaries, and code comments.
- The reviewer prompt templates (`review-code-batch.md`, `review-code-holistic.md`, `review-discussion.md`, `review-plan-batch.md`, `review-plan-holistic.md`) — none instructs the reviewer to load `prose`, despite CLAUDE.md's "Reviews: tight v1 style" requirement depending on it.

Also check `mill-self-report`, `mill-autofix`, `orch-wait`, and any other skill/template not yet audited for the same gap — the list above is what a first pass found, not a closed set.

### 3. `markdown` skill is stale and still referenced

`prose/SKILL.md`'s own "Markdown" and "Line breaks" sections already cover what `markdown/SKILL.md` covers (fenced-YAML metadata, semantic line breaks) — `markdown` is superseded, not a distinct concern.
Still referenced:
- `mill-go2/SKILL.md`'s "Driver preamble" unconditionally loads `mill:markdown` — should load `mill:prose` (or both, if a residual markdown-only rule survives the cleanup below).
- `templates/review-output.schema.md` cites "the markdown skill" by name for the frontmatter-vs-fenced-YAML rule, which `prose` now owns.

Decide during implementation whether to fold any remaining unique content from `markdown/SKILL.md` into `prose` and delete `markdown/SKILL.md`, or keep a thin `markdown` skill for content that doesn't belong in `prose`. Either way, fix every reference found above to point at the right skill.

### 4. Open question: excess filler even where prose *is* loaded

The user also reports agents producing too much filler ("svada") in places where `prose` is genuinely loaded. Once (2) and (3) remove the confound of `prose` simply not being loaded, re-check whether this persists — if it does, `prose`'s "Get to the point" / "No padding" sections likely need sharper wording, possibly closer to loomyard's phrasing. Treat as a follow-up check inside this same task, not a separate one.

## What needs to happen

1. Rewrite the countable-numbers section in `prose/SKILL.md`, generalized per section 1 above (not just numbers), using loomyard's "Never pin a count" as the starting point. Check `code-comments/SKILL.md` for the same gap.
2. Audit every SKILL.md, template, and generated prompt for "loads/tells an agent to load `mill:conversation`" without `mill:prose` loaded first, and fix each one found (the list in section 2 is a starting point, not exhaustive).
3. Resolve the `markdown` vs `prose` overlap per section 3 and fix both known stale references.
4. Re-check the filler/verbosity complaint per section 4 once (2) is fixed, and sharpen `prose`'s content if the problem persists independent of loading.

## Dependencies / open questions

- Whether `markdown/SKILL.md` should be deleted outright or kept as a thin residual skill.
- Whether the generalized staleness rule needs its own heading distinct from a renamed "Never pin a count", or one section can cover both the numeric and the named-reference case.
