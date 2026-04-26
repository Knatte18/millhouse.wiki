# Review: mill v2 housekeeping: fix, cleanup, and convenience — 01-doc-polish

```yaml
verdict: APPROVE
reviewer_model: sonnetmax
reviewed_file: 01-doc-polish
date: 2026-04-26
```

## Findings

### [NIT] Card 2 leaves sibling source-tree prose unfixed
**Step:** Card 2 (A2)
**Issue:** The "How to invoke the helpers" paragraph (~line 45) reads "The helpers in `plugins/mill/scripts/` are flat modules." — a source-tree path in a SKILL.md. CLAUDE.md says "every intra-plugin path in a SKILL.md must resolve against `${CLAUDE_PLUGIN_ROOT}`." Card 2 scopes to lines 47-49 only, so this line survives.
**Fix:** Expand Card 2's Requirements to also update the prose to "The helpers under `${env:CLAUDE_PLUGIN_ROOT}/scripts` are flat modules." — or note it as a follow-up card.

## Verdict

APPROVE
Four clean documentation edits; Shared Decisions correctly applied; `verify: null` appropriate.