# Batch: skill-md-fixes

```yaml
task: (bug 1) PowerShell → bash i mill-setup SKILL.md
batch: skill-md-fixes
cards: 3
verify: bash -c 'export PYTHONPATH="${CLAUDE_PLUGIN_ROOT}/scripts" && python -c "import _wiki"'
depends-on: []
```

## Batch Scope

This batch delivers all three prose-only changes for the task: a search-and-replace fix in `plugins/mill/skills/mill-setup/SKILL.md` (PowerShell syntax → bash), a new `## PowerShell` section in `plugins/mill/skills/cli/SKILL.md` (5-10 lines covering invocation rules and the user-copy-paste convention), and a minimal `## PowerShell rules` section in `plugins/mill/skills/linting/SKILL.md` (2-3 lines). Single batch because all three files are SKILL.md prose; none depends on the others, none reads code; one Sonnet session edits all three in one pass without context overload.

External interface: none — these are skills that future Claude Code sessions read; the runtime contract is unchanged. The batch's `verify:` command is the smoke test from the discussion, and exercises the new `mill-setup/SKILL.md` snippet exactly as the fixed instruction phrases it.

Batch-local decisions (in addition to Shared Decisions in `00-overview.md`):

- The new `## PowerShell` section in `cli/SKILL.md` is placed **after** the existing `## Timestamps` section so the file's reading flow is shell-rules → timestamps → shell-flavour-specific (PowerShell). New sections appended at the bottom keep diffs small and review-friendly.
- The new `## PowerShell rules` section in `linting/SKILL.md` is placed **after** the existing `## Python rules` section, parallel to it, matching the file's "rules grouped by language" pattern.

## Cards

### Card 1: bash-ify mill-setup/SKILL.md

- **Reads:**
  - `plugins/mill/skills/mill-setup/SKILL.md`
  - `wiki/active/mill-setup-skill-bash/discussion.md`
- **Modifies:**
  - `plugins/mill/skills/mill-setup/SKILL.md`
- **Creates:** none
- **Requirements:** Convert all PowerShell syntax in command-example fences to bash. Three concrete substitutions: (a) the "How to invoke the helpers" snippet `$env:PYTHONPATH = "${env:CLAUDE_PLUGIN_ROOT}/scripts"` becomes `export PYTHONPATH="${CLAUDE_PLUGIN_ROOT}/scripts"`; (b) every `${env:CLAUDE_PLUGIN_ROOT}` token (Phase 3 sibling-path snippet, Phase 4.7 wrapper snippet, and any others present) becomes `${CLAUDE_PLUGIN_ROOT}` — the `env:` prefix is PowerShell-only, the token itself is load-bearing per Shared Decision `preserve-claude-plugin-root-token`; (c) every code-fence labelled ` ```powershell ` becomes ` ```bash ` — apply across the whole file, not just at the line numbers cited in discussion.md (which may have shifted). After edits, `grep -nE "\$env:|\$\{env:|powershell" plugins/mill/skills/mill-setup/SKILL.md` must return zero matches in command-example fences. Prose mentions of "PowerShell" as a concept (e.g. in ## Idempotency or ## Error conditions) MAY remain if they describe what NOT to do; the grep target is fence labels and shell syntax inside fences. Do not change any other content of the file — no rewording, no restructuring, no substantive prose edits beyond the syntax substitutions.
- **Commit:** `fix(mill-setup): replace PowerShell syntax with bash in SKILL.md`

### Card 2: cli/SKILL.md PowerShell section

- **Reads:**
  - `plugins/mill/skills/cli/SKILL.md`
  - `wiki/active/mill-setup-skill-bash/discussion.md`
- **Modifies:**
  - `plugins/mill/skills/cli/SKILL.md`
- **Creates:** none
- **Requirements:** Append a new `## PowerShell` section after the existing `## Timestamps` section. Section length: 5-10 lines (excluding the heading). Content (use bullet form to match the file's existing style; do not inflate with prose paragraphs): (a) state that the user's IDE terminal is PowerShell 5; (b) **explicit rule** — when CC prints commands for the user to copy or run themselves, write PowerShell, not bash, because bash commands fail at paste in the PS5 terminal; (c) when CC executes via the Bash tool, continue using bash syntax — that path is unchanged; (d) PS7-only features (`?:` ternary, `??` null-coalescing, `&&`/`||` chaining, `Get-Content -AsHashtable`) are forbidden; (e) example PS5 → bash mappings: `$env:VAR` (not `export VAR=`), `Get-ChildItem` (not `ls`), `Resolve-Path` (not `realpath`), `Remove-Item` (not `rm`). Keep the bullet style terse — if a bullet runs over a line, split it. Do not add a Pester or testing subsection. Do not change the existing `## Timestamps` section or any line above it.
- **Commit:** `docs(cli): add PowerShell section covering invocation and user-copy convention`

### Card 3: linting/SKILL.md PowerShell rules

- **Reads:**
  - `plugins/mill/skills/linting/SKILL.md`
  - `wiki/active/mill-setup-skill-bash/discussion.md`
- **Modifies:**
  - `plugins/mill/skills/linting/SKILL.md`
- **Creates:** none
- **Requirements:** Append a new `## PowerShell rules (placeholder)` section after the existing `## Python rules` section. Section length: 2-3 bullet lines. Content: (a) PS5 syntax only — no PS7-only features; (b) PascalCase for function names; (c) one short note that the full convention is TBD when the project's first `.ps1` is actually written. Match the bullet style of the Python rules section above (each rule starts with a bold short label, then short prose). Do not change the existing `## Python rules` section or any line above it. Do not invent additional rules (no Pester, no test conventions, no comment style — those wait for real `.ps1` content).
- **Commit:** `docs(linting): add PowerShell rules placeholder section`

## Batch Tests

The batch verify command `bash -c 'export PYTHONPATH="${CLAUDE_PLUGIN_ROOT}/scripts" && python -c "import _wiki"'` runs after Card 1 lands and exercises the exact bash snippet that the fixed `mill-setup/SKILL.md` now instructs operators to run. Exit 0 = the new instruction works in bash; non-zero exit = the substitution dropped something the import path needs, and the batch fails.

No automated tests exist for the prose changes in `cli/SKILL.md` and `linting/SKILL.md` — these are skill files read by Claude Code at session start, and validation is editorial: does the section follow the file's existing style, does the content match the Shared Decisions in `00-overview.md`, are the line counts within agreed bounds. Reviewer enforces this manually via the standard plan/code review template; no test surface to add.

Existing unit-test invariant: `python plugins/mill/unit_tests/run-all.py` continues to pass unchanged. This batch touches no Python; the test run is a sanity check, not new coverage.
