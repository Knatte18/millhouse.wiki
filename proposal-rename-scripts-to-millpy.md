# Rename mill-* scripts to millpy-* — background

## Why

Both Python scripts and skills share the `mill-*` prefix. Examples of the confusion:

- User says "kall mill-merge" → CC reflexively looks for `mill-merge.py` (does not exist — it is a skill)
- User says "kall mill-add" → CC could mean either the SKILL or the SCRIPT (both exist with same name)
- New contributors cannot tell at a glance which mill commands are CLI scripts vs orchestration skills

This is a recurring issue — see `feedback_skill_first_not_script.md` in the user's memory store. The user flagged it multiple times in the 2026-04-27 session alone, leading to the saved feedback memory.

## Proposal

Rename every executable Python script in `plugins/mill/scripts/` from `mill-X.py` to `millpy-X.py`. Helper modules (`_*.py`) keep their underscore-prefix convention. Skills keep `mill-X` (since they are user-facing, not file-suffixed).

After rename:

- `python .millhouse/millpy-vscode.py` — clearly a script
- `/mill-merge` — clearly a skill
- No ambiguity in conversation

## Scope

### Files to rename in `plugins/mill/scripts/`

17 scripts as of 2026-04-27:

- `mill-abandon.py`, `mill-add.py`, `mill-claim.py`, `mill-cleanup.py`, `mill-color.py`, `mill-fetch-issues.py`, `mill-inspect.py`, `mill-list.py`, `mill-review-code.py`, `mill-review-discussion.py`, `mill-review-plan.py`, `mill-skills-index.py`, `mill-spawn.py`, `mill-status.py`, `mill-terminal.py`, `mill-vscode.py`, `mill-worktree.py`

### Files to update

- All SKILL.md files that reference `plugins/mill/scripts/mill-X.py` — search-and-replace to `millpy-X.py`
- `_shortcuts.py` — update `SHORTCUT_SCRIPTS` constant (currently lists "mill-X" → should become "millpy-X")
- `_shortcuts.py` template-path resolution if it derives from script name
- `templates/shortcut-wrapper.py` — adjust for new naming
- `mill-add` SKILL.md examples (uses `python plugins/mill/scripts/mill-add.py`)
- `mill-setup` SKILL.md (any direct script invocations)
- `update-plugins.ps1` — likely no change (operates on plugin directories, not script names)
- README, CLAUDE.md, and any docs that reference scripts by name

### Files to regenerate after rename

- `.millhouse/*.py` shortcut wrappers — Phase 4.7 of `mill-setup` will re-create them with new names. Re-run `/mill-setup` post-merge in every clone.

### Existing tasks affected

None — all 14 backlog tasks reference behavior, not specific script names. But the implementer should grep proposal files for `mill-vscode.py`, `mill-X.py`, etc. that would become stale references.

## Open questions

1. Is `millpy-` the right prefix? Alternatives worth considering during implementation: `mill-cli-`, `m-`, `mill_` (underscore). `millpy-` was the user's suggestion and reads clearly.
2. Do we also rename existing helpers (`_active.py` etc.)? **No** — those are clearly module-prefixed already and not user-callable.
3. Backwards-compat: keep symlinks from `mill-X.py` → `millpy-X.py` for one release? Or hard rename? **Hard rename** is cleaner; mill-v2 is pre-1.0, no external consumers.

## Related

- Memory: `feedback_skill_first_not_script.md` (recurring CC mistake)
- Reported during this session 2026-04-27 after user repeated the correction
- Folded #58 (2026-04-28) — per-script thin skill wrappers. See section below.

---

## Folded: #58 — Per-script thin skill wrappers so Claude Code stops reading mill scripts to use them

**Labels:** enhancement
**Filed:** 2026-04-28T08:44:20Z
**Source repo:** https://github.com/NORCE-DrillingAndWells/Models.git (filed from a downstream consumer of mill plugins)

### What this issue says

Two failure modes when CC needs to invoke a mill script:

1. **Wrong location.** CC reflexively looks for scripts in `<hub>/.millhouse/<script>.py` (the human-facing shortcut wrappers from #56 — wrappers are deliberately there for the human user, not redundant). When `.millhouse/` is missing or in a different location, CC's reflex fails. The canonical install path (`<install>/plugins/mill/scripts/mill-<cmd>.py`) isn't visible to CC unless it remembers to look there.

2. **Reading source to use it.** Once CC finds the right script, it reads the source file just to learn the CLI shape. Pure context waste — every script invocation costs an extra Read. In the originating session CC read `_paths.py` and `mill-add.py` to figure out arg names and wiki resolution; the user called this "helt håpløst sløsing av context".

### The proposed fix — per-script thin skill wrappers

For each user-callable mill script (the names in `_shortcuts.SHORTCUT_SCRIPTS`), generate a corresponding skill: `mill:add`, `mill:list`, `mill:status`, `mill:inspect`, `mill:spawn`, `mill:claim`, `mill:cleanup`, `mill:abandon`, `mill:color`, `mill:terminal`, `mill:vscode`, `mill:worktree`, `mill:fetch-issues`.

Each skill body is ~10 lines (frontmatter + usage block):

```
---
name: mill:add
description: Append a task to the wiki Home.md (with optional proposal).
---

# mill:add

When you need to add a task to the wiki, run:

  PYTHONPATH=<install>/plugins/mill/scripts \
    python <install>/plugins/mill/scripts/mill-add.py <slug> --title "..." [--summary "..."] [--proposal-body "..."]

Slug rules: kebab-case, [a-z][a-z0-9-]*, unique within Home.md.
The script handles the wiki lock, sidebar regeneration, and commit/push.
```

CC then never reads the script source. It invokes the skill, sees the usage block in context, and runs the command.

### Why this beats alternatives (per the issue)

- **Beats one-big-catalog ("millpy" skill)**: catalog loads everything when only one entry is needed. Wasteful.
- **Beats SCRIPTS.md (#57)**: still requires CC to remember to Read it. Skills are auto-listed in CC's startup context — `mill:add` becomes visible by name without any discovery step (same as `mill:git-commit` today).
- **Beats just deleting the .millhouse wrappers (#56's premise)**: wrappers are for the human user, not CC. Different audiences, different mechanism. Skills serve CC; wrappers serve the human; both keep their lane.

### Generation strategy

Auto-generated, not hand-maintained. Source of truth = the script itself (docstring + argparse). One generator script (`millpy-skills-from-scripts` or fold into `mill-skills-index`) produces:

- One `SKILL.md` per user-callable script under `plugins/mill/skills/<cmd>/`.
- Updates `SKILLS.md` to include them.

Requires every user-callable script to have a consistent docstring shape:

```
"""<script-name> — <one-line purpose>.

Usage:
    python <script-name>.py <required> [--optional]
"""
```

A handful of scripts currently have empty first lines or non-standard usage blocks (`mill-status`, `mill-inspect`, `mill-abandon`) — those need tightening before the generator can rely on them.

### Risk to flag

Skill bodies must stay in sync with script CLIs. Solution: regenerate on every script change, ideally via a pre-commit hook in millhouse (similar to how SKILLS.md is regenerated today). The script docstring is the canonical source; the skill is a derived artifact, never edited by hand.

### Status of related issues (per #58 author)

- **#56** — close / re-frame: wrappers in `.millhouse/` are NOT redundant; they exist for the human. The original framing in #56 was wrong.
- **#57** — supersede: SCRIPTS.md was the markdown-document version of this same problem. Per-script skills are a stronger CC-native solution. Close #57 in favour of #58.

## How #58 changes this task

The original task was a pure file-name change (rename `mill-X.py` → `millpy-X.py`) so CC stops confusing scripts with skills. #58 attacks the same underlying problem (CC mishandles script invocation) but proposes a different mechanism — per-script skills — that ALSO solves the second failure mode (CC reads the script source to learn the CLI).

The two approaches are partially complementary, partially redundant:

| Failure mode | Rename solves? | Per-script skills solve? |
|---|---|---|
| User says "mill-X", CC doesn't know if script or skill | YES (script suffix `py-` makes it clear) | YES (skill auto-discovers, CC just calls it) |
| CC reads script source to learn CLI shape | NO | YES (skill body has the usage block) |
| `.millhouse/` shortcut wrappers no longer match script names | (must regenerate via mill-setup Phase 4.7) | (no impact — skills don't reference shortcut wrappers) |

So per-script skills strictly dominates rename on the bug-fix side. The case for ALSO renaming would be:
- User-typed conversation: when the user says "kjør mill-add", do they mean the skill (`mill:add`) or the script (`mill-add.py` or `millpy-add.py`)? With both existing, ambiguity remains. With ONLY skills (no rename), the user invokes via `/mill-add` and the skill calls the script — single entry point.
- The script files themselves: even with skills, if a developer reads the file tree they see `mill-X.py` and `mill-X/` (skill dir) side-by-side — visual ambiguity.

### Open question for /mill-start

Pick one path:

- **Option A: per-script skills only.** Drop the rename. Add ~13 auto-generated SKILL.md files. CC discovers and invokes via skill names; the user does the same via `/mill-X`. Scripts keep their `mill-X.py` names but become a back-end implementation detail. Lowest blast radius — fewer file renames, fewer SKILL.md prose updates, fewer broken external references.
- **Option B: rename + per-script skills.** Both. Maximum disambiguation, maximum churn. Generator wraps the renamed `millpy-X.py` files.
- **Option C: rename only (original task).** Drop #58. Scripts get clear names; CC still has to read source to learn CLI shape. Doesn't address the "context waste" complaint.

Recommendation: **A**. Skills solve the harder problem (context waste); rename is cosmetic in comparison. If we add skills, the file-name disambiguation matters less because CC stops touching script paths in conversation.

### Proposed batches if Option A is chosen

1. **Tighten script docstrings** so the generator can rely on them. Each user-callable script: first-line one-liner, `Usage:` block.
2. **Generator** — `mill-skills-from-scripts.py` (or fold into `mill-skills-index.py`). Reads script docstring + argparse, emits per-script SKILL.md. Idempotent; clobbers regenerated files.
3. **Generate the 13 skills** + commit. Update SKILLS.md via `mill-skills-index`.
4. **Pre-commit hook** in millhouse repo: regenerate per-script skills if any `mill-*.py` changed.
5. **Drop the rename plan** from this task. Update Home.md entry to "per-script skill wrappers" task name.

### Folded: #37 from original scope

Original task already folded #37 (mill-add proposal-body backticks lost in bash heredoc — add `--proposal-body-file <path>` flag). Keep this folded — add the flag to `mill-add.py` regardless of which option above is picked. With Option A, the skill body for `mill:add` should also document `--proposal-body-file` as the recommended way to pass long bodies.
