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

- A8 — `mill-groom` Steps 3-4 redesign: list ALL Home.md tasks numbered; pick by number; act by number; accumulate decisions; `done` writes proposal+approve. Drops the up-front candidate-flagging pass; instead the action menu's "Recommended" tag uses the brevity thresholds. Preserves Step 5 (proposal) and Step 6 (apply on approve) including proposal-extraction + Home.md auto-link.
- A11 — `mill-ghissues-to-tasks` Step 3: convert per-issue prompt to numbered list (`1) New task  2) Fold into existing  3) Skip`).

Verify is null because nothing is executable; the redesigns are exercised manually when the user runs `/mill-groom` or `/mill-ghissues-to-tasks`.

Batch-local decisions:

- Active tasks remain in the listing for context (full backlog visible) but are read-only — picking one prints "Active tasks are read-only — pick another." and re-prompts.
- `[done]` tasks are listed and accept only Drop.
- "Recommended" suffix uses heuristics: body exceeds `groom.brevity-threshold-lines` OR `groom.brevity-threshold-chars` → recommend Extract; phase `[done]` → recommend Drop; empty body → recommend Drop (or Shorten if title hints at content); otherwise no Recommended tag.
- The `[s]` (spawn-ready) phase is in-scope for Keep/Shorten/Fold/Drop/Extract — same as unmarked. The marker stays attached unless the user explicitly removes it.

## Cards

### Card 27: `mill-groom` Steps 3-4 redesign

- **Reads:**
  - `plugins/mill/skills/mill-groom/SKILL.md`
  - `plugins/mill/scripts/_tasks_md.py`
  - `plugins/mill/skills/conversation/SKILL.md`
- **Modifies:**
  - `plugins/mill/skills/mill-groom/SKILL.md`
- **Creates:** none
- **Requirements:**
  1. Replace existing Step 3 (Identify candidates) and Step 4 (Interactive decisions) with the new combined flow. Keep Steps 1 (Read config), 2 (Parse Home.md), 5 (Write proposal), 6 (Apply), 7 (Report). Update Step 2's scope table row for `"active"` from `Never / skip entirely / —` to `Yes (listed, read-only) / none` so the new Step 3 can list active tasks for context. Update the row for `"protected"` similarly: listed but not actionable.
  1b. Replace every `PYTHONPATH=plugins/mill/scripts` snippet in `mill-groom/SKILL.md` with `PYTHONPATH=$CLAUDE_PLUGIN_ROOT/scripts` (bash) per Shared Decision "Plugin-root path resolution". Audit the whole file (Steps 1, 2, 5, 6) and convert each occurrence.
  2. New Step 3 — "List all tasks". Render every Home.md entry as a numbered list, in file order, showing slug + title. Append `(active — read-only)` for `[active]` entries, `(done — drop only)` for `[done]`, `(proposal)` for entries with proposal links, `(protected — skipped)` if body contains `<!-- protected -->`. Print: `Pick a task number to act on, or "done" to commit the proposal:`.
  3. New Step 4 — "Per-task action menu". On a number, look up the task. Branch on phase:
     - **Active / protected** → print "Active/protected tasks are read-only — pick another." and re-prompt at Step 3.
     - **`[done]`** → show ONLY option `1) Drop` (renumbered locally for the menu). Confirm with the user. No other actions allowed (existing rule "[done] tasks get only the drop action" preserved).
     - **Otherwise (unmarked, `[s]`)** → show the full action menu with numbered options 1) Keep as-is, 2) Shorten, 3) Fold into <slug>, 4) Drop, 5) Extract to proposal. Append `(Recommended)` to the action whose heuristic fires (see Batch Scope).
     User picks. For 2 prompt for the new body inline. For 3 prompt for target slug; validate against existing slugs (re-prompt on miss). For 4 prompt for one-line reason (recorded in commit message). For 5 confirm proposal-<slug>.md does not yet exist (Step 6 enforces; flag at this step). Record decision in memory; do NOT modify Home.md yet. Return to Step 3 for next task. User types `done` → fall through to Step 5.
  4. Update Step 5 prologue: there is no longer a flagging pre-pass; the user has already worked through entries by number.
  5. Out-of-scope list at end of SKILL.md: keep, no changes.
- **Commit:** `feat(mill-groom): redesign as all-tasks numbered picker (A8)`

### Card 28: `mill-ghissues-to-tasks` Step 3 numbered options

- **Reads:**
  - `plugins/mill/skills/mill-ghissues-to-tasks/SKILL.md`
  - `plugins/mill/skills/conversation/SKILL.md`
- **Modifies:**
  - `plugins/mill/skills/mill-ghissues-to-tasks/SKILL.md`
- **Creates:** none
- **Requirements:**
  1. Replace prose action description in Step 3 with the canonical numbered-list format per `mill:conversation` (`1) Label — short description`). Per-issue prompt: `1) New task — you draft a slug + summary  2) Fold into existing task  3) Skip`. Recommended tag on Action 1 if no obvious overlap with current Home.md; on Action 2 if title-substring or first-paragraph overlap (assistant judgement, not a hard heuristic).
  2. On selection 1: prompt for slug (validate `[a-z][a-z0-9-]*`), title (free-text), summary (1-2 sentences), `Extract to proposal? (y/N)`.
  3. On selection 2: prompt for target slug (free-text; validate against parsed Home.md list).
  4. On selection 3: record reason in memory for the final report. No comment posted to GH.
  5. Approve / reject of consolidated proposal stays as typed words (commit clarity, per Shared Decision).
  6. Step 5 (Apply) and Step 6 (Report) flows unchanged.
  7. Replace every `PYTHONPATH=plugins/mill/scripts` snippet in `mill-ghissues-to-tasks/SKILL.md` with `PYTHONPATH=$CLAUDE_PLUGIN_ROOT/scripts` (bash) per Shared Decision "Plugin-root path resolution". Audit the whole file and convert each occurrence.
  8. Replace Step 2's junction-based wiki resolution prose ("Resolve the wiki path via the `junctions:` block in `<wiki>/config.yaml`") with `_paths.resolve_wiki_path(_paths.resolve_git_root())` matching the entry-checks pattern already used in `mill-groom`. CLAUDE.md path invariant requires this — junctions are convenience-only, never authoritative.
- **Commit:** `feat(mill-ghissues-to-tasks): numbered options for per-issue decision (A11)`

## Batch Tests

`verify: null`. Pure SKILL.md edits. Manual smoke at end of task: run `/mill-groom` against a backlog of 5+ entries; verify all listed numbered, picking by number works for each verb, proposal+approve writes one commit. Run `/mill-ghissues-to-tasks` against an open GH issue; verify numbered prompt; verify new-task path creates the entry and closes the issue with the canonical pointer comment.
