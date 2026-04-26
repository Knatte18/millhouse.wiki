# Batch: skill-redesigns

```yaml
task: mill v2 housekeeping: fix, cleanup, and convenience
batch: skill-redesigns
cards: 2
verify: null
depends-on: []
```

## Batch Scope

Pure SKILL.md rewrites for two interactive skills. No Python touched. Delivers:

- A8 — `mill-groom` Steps 3-4 redesign: list ALL Home.md tasks numbered; pick by number; act by number; accumulate decisions; `done` writes proposal+approve. Drops the up-front candidate-flagging pass; instead the action menu's "Recommended" tag uses the brevity thresholds. Preserves existing Step 5 (proposal) and Step 6 (apply on approve) including proposal-extraction + Home.md auto-link.
- A11 — `mill-ghissues-to-tasks` Step 3: convert per-issue prompt to numbered list (`1) New task  2) Fold into existing  3) Skip`).

Verify: null because nothing here is executable; the redesigns are exercised manually when the user runs `/mill-groom` or `/mill-ghissues-to-tasks`.

Batch-local decisions:

- Active tasks remain in the listing for context (so the user sees the full backlog including what they're working on) but are read-only — picking one prints "Active tasks are read-only — pick another." and re-prompts.
- `[done]` tasks are listed and accept only the Drop action.
- The "Recommended" suffix on the action menu uses two heuristics:
  - Body exceeds `groom.brevity-threshold-lines` OR `groom.brevity-threshold-chars` → recommend Extract.
  - Phase is `[done]` → recommend Drop.
  - Empty body → recommend Drop (or Shorten if title hints at content).
  - Otherwise no Recommended tag.
- The `[s]` (spawn-ready) phase is in-scope for Keep/Shorten/Fold/Drop/Extract — same as unmarked. The marker stays attached after Shorten unless the user explicitly removes it. (Out of scope to manage `[s]` in this batch.)

## Cards

### Card 26: `mill-groom` Steps 3-4 redesign

- **Reads:** `plugins/mill/skills/mill-groom/SKILL.md` (full), `plugins/mill/scripts/_tasks_md.py` (slug regex, parse semantics), `plugins/mill/skills/conversation/SKILL.md` (numbered-list canonical format), `<WIKI_PATH>/config.yaml` (for the `groom:` thresholds).
- **Modifies:** `plugins/mill/skills/mill-groom/SKILL.md`.
- **Creates:** none.
- **Requirements:**
  1. Replace the existing Step 3 ("Identify candidates") and Step 4 ("Interactive decisions") with the new combined flow. Keep Steps 1 (Read config), 2 (Parse Home.md), 5 (Write proposal), 6 (Apply), 7 (Report) intact.
  2. New Step 3 — "List all tasks":
     - Render every Home.md entry as a numbered list, in file order:
       ```
       Tasks in Home.md:
         1) <slug-a>          <title-a>
         2) <slug-b>          <title-b>  (active — read-only)
         3) <slug-c>          <title-c>  (done — drop only)
         4) <slug-d>          <title-d>  (proposal)
       ```
       The "(active — read-only)", "(done — drop only)", "(proposal)" annotations are appended ONLY when the entry has the matching marker. Skip the `<!-- protected -->` body check the v1 step had — protected tasks are still listed but their entry shows "(protected — skipped)" and selecting one prints the same skip message as active.
     - Print the prompt: `Pick a task number to act on, or "done" to commit the proposal:`.
  3. New Step 4 — "Per-task action menu":
     - On a number, look up the task. Active / protected → print "Active/protected tasks are read-only — pick another." and re-prompt at Step 3.
     - Otherwise show:
       ```
       Task <N>: <slug> — <title>
       <body excerpt — first 5 lines>

       Actions:
         1) Keep as-is
         2) Shorten
         3) Fold into <slug>
         4) Drop
         5) Extract to proposal
       ```
       Append `(Recommended)` to the action whose heuristic fires (see Batch Scope decisions for the heuristic table).
     - User picks 1-5. For 2 (Shorten) prompt for the new body inline. For 3 (Fold) prompt for the target slug; validate against existing slugs in the parsed list (re-prompt on miss). For 4 (Drop) prompt for a one-line reason (recorded in the commit message). For 5 (Extract) confirm with the user that `proposal-<slug>.md` does not yet exist (Step 6 enforces this — but flag it now so the user knows).
     - Record the decision in memory; do NOT modify Home.md yet. Return to Step 3 for the next task.
     - User types `done` → fall through to Step 5.
  4. Update Step 5 prologue text to reflect that there is no longer a flagging pre-pass — the user has already worked through entries by number.
  5. The Out-of-scope list at the end: keep it; no changes.
  6. Worth checking but probably no-op: the SKILL.md mentions a `<!-- protected -->` body marker. The new Step 3 / 4 must continue to honour it (skip protected just like active). Keep the same skip logic, just inside the per-pick branch instead of in a flagging pre-pass.
- **Commit:** `feat(mill-groom): redesign as all-tasks numbered picker (A8)`

### Card 27: `mill-ghissues-to-tasks` Step 3 numbered options

- **Reads:** `plugins/mill/skills/mill-ghissues-to-tasks/SKILL.md` (full), `plugins/mill/skills/conversation/SKILL.md` (numbered-list format).
- **Modifies:** `plugins/mill/skills/mill-ghissues-to-tasks/SKILL.md`.
- **Creates:** none.
- **Requirements:**
  1. Replace the prose action description in Step 3 with the canonical numbered-list format:

     ```
     Issue #<N>: <title>
     <body excerpt — first 5 lines>

     Actions:
       1) New task (you draft a slug + summary)
       2) Fold into existing task
       3) Skip
     ```

     Recommended tag on Action 1 if no obvious overlap exists with current Home.md tasks; on Action 2 if a heuristic match is found by title-substring or first-paragraph overlap (the assistant judgement, not a hard heuristic — describe in the SKILL text as "the assistant flags a likely match").
  2. On selection 1: prompt for `slug:` (validate against `[a-z][a-z0-9-]*`), `title:` (free-text), `summary:` (1-2 sentences), and `Extract to proposal? (y/N)` — same as the existing flow but wrapped in a numbered-prompt pattern.
  3. On selection 2: prompt for the target slug (free-text; validate against the parsed Home.md list).
  4. On selection 3: record the reason in memory for the final report. No comment posted to GH.
  5. Approve / reject of the consolidated proposal stays as typed words (commit clarity, per Shared Decision).
  6. The Step 5 (Apply) and Step 6 (Report) flows are unchanged.
- **Commit:** `feat(mill-ghissues-to-tasks): numbered options for per-issue decision (A11)`

## Batch Tests

`verify: null`. Pure SKILL.md edits. Manual smoke at end of task: run `/mill-groom` against a backlog of 5+ entries; verify all listed numbered, picking by number works for each verb, proposal+approve writes one commit. Run `/mill-ghissues-to-tasks` against an open GH issue; verify numbered prompt; verify new-task path creates the entry and closes the issue with the canonical pointer comment.
