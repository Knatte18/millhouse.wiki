# Review: mill v2 housekeeping: fix, cleanup, and convenience — doc-polish

```yaml
verdict: NEED_CONTEXT
reviewer_model: sonnetmax
reviewed_file: doc-polish
date: 2026-04-26
```

## Findings

Cards 1–4 check out against the provided files:

- `plugins/mill/templates/Home.md` — comment block removed, file is `# Tasks` + newline. ✓
- `plugins/mill/skills/mill-setup/SKILL.md` — PYTHONPATH snippet now uses `"${env:CLAUDE_PLUGIN_ROOT}/scripts"`. ✓
- `plugins/mill/skills/workflow/SKILL.md` — `## Wiki mutations` subsection added after the invocation table with the required content. ✓
- `plugins/mill/skills/conversation/SKILL.md` — **Skill authors:** paragraph added immediately before `## File Writing`. ✓
- `plugins/mill/templates/plan-batch.md` — bullet-form field instructions updated, explicit restriction line present, `### Card N` example in correct form. ✓

Card 5 (A14) also requires an update to `plugins/mill/skills/mill-plan/SKILL.md` — appending to the "Cards `Reads:` must be comprehensive" bullet under Principles. That file was not provided.

## Missing context

- `plugins/mill/skills/mill-plan/SKILL.md` — Card 5 appends to the "Cards `Reads:` must be comprehensive" bullet; cannot verify the change without the file.

## Verdict

NEED_CONTEXT
Card 5 is only half-verifiable; mill-plan SKILL.md is absent.