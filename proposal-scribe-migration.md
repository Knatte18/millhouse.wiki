Millhouse side of GitHub issue #1170 (https://github.com/Knatte18/millhouse/issues/1170), decided together with the loomyard orchestrator.
The shared plugin already exists: `Knatte18/scribe` (marketplace `scribe`, plugin `scribe`), installed at user scope as `scribe@scribe`.
It holds the merged, repo-agnostic `prose`, `conversation`, `code-quality` (with `code-comments` folded in), `testing`, `golang-build`, `golang-comments`, `golang-testing`, `handoff`, plus a SessionStart hook that tells the session to load `scribe:conversation` and `scribe:prose`.
The three drift conflicts named in the issue were settled in scribe's initial commit; this task does not reopen them.

## Why

With both mill and scribe installed, every session sees two copies of the same conventions, and which rule an agent follows depends on which copy it loads.

## Scope

- Delete mill's generic copies: `plugins/mill/skills/{prose,conversation,code-quality,code-comments,testing,handoff}`.
- Keep a thin mill layer for what is mill-specific, stated as building on `scribe:prose` / `scribe:conversation`.
  Diff each deleted mill skill against its scribe counterpart and move only the mill-specific parts, e.g. from `conversation`: new-thread prompts in `.scratch/prompt.md`, task-state files under `_mill/`/wiki, worktree isolation, the `sed` rule's reach into mill orchestrators and forks.
  Generic parts that scribe already covers are dropped, not duplicated.
  The discussion decides the layer's name and whether it is one skill or folded into existing mill skills.
- Rewrite every `mill:<generic-skill>` reference to `scribe:<skill>` (plus the mill layer where the mill-specific rules are needed).
  Find them with `grep -rn "mill:\(prose\|conversation\|code-quality\|code-comments\|testing\|handoff\)"`; they sit in mill SKILL.md files, `doc/`, `.claude/skills/mill-pool/SKILL.md`, and Python (`_inplace.py`, `tools/mdreflow/mdreflow.py`, `unit_tests/test-load-directive-convention.py`).
  The load-directive test must enforce the new load order, not the old one.
- Remove the `golang` plugin (`plugins/golang`) and its marketplace entry, since all its skills now live in scribe.
  `csharp` and `python` plugins stay.
- `mill-setup`: check that `scribe@scribe` is installed and enabled; when not, tell the operator the two commands (`/plugin marketplace add Knatte18/scribe`, `/plugin install scribe@scribe`).
  First check whether a Claude Code plugin manifest can declare a dependency on another plugin; use that if it exists, the check otherwise.
- Update `SKILLS.md` / `INDEX.md` indexes and any `update-plugins.sh` plugin list.

## Out of scope

- Editing the scribe repo; if a mill rule turns out to be generic and missing from scribe, list it in the discussion as a follow-up for scribe instead.
- loomyard's removal of its own `plugins/scribe` (the loomyard orchestrator does that).

## Care points

- Sessions running on the old plugin cache still load `mill:prose`; that is fine until `./update-plugins.sh` runs.
- Never `sed`.
