# Plan: (bug 1) PowerShell → bash i mill-setup SKILL.md

```yaml
task: (bug 1) PowerShell → bash i mill-setup SKILL.md
slug: mill-setup-skill-bash
approved: false
started: 20260427-095829
parent: main
root: ""
verify: bash -c 'export PYTHONPATH="${CLAUDE_PLUGIN_ROOT}/scripts" && python -c "import _wiki"'
```

## Batch Index

```yaml
batches:
  - name: skill-md-fixes
    file: 01-skill-md-fixes.md
    depends-on: []
    verify: bash -c 'export PYTHONPATH="${CLAUDE_PLUGIN_ROOT}/scripts" && python -c "import _wiki"'
```

## Shared Decisions

### Decision: preserve-claude-plugin-root-token

- **Decision:** Replace `${env:CLAUDE_PLUGIN_ROOT}` with `${CLAUDE_PLUGIN_ROOT}` (drop the PowerShell `env:` prefix, keep the token name and braces). Do NOT replace the token with `realpath plugins/mill/scripts` or any other concrete path.
- **Rationale:** `${CLAUDE_PLUGIN_ROOT}` is load-bearing per CLAUDE.md path invariants — plugin scripts must reference `${CLAUDE_PLUGIN_ROOT}` so they work on user machines that have no millhouse source checkout. A `realpath plugins/...` substitution would break external repos using the mill plugin without millhouse cloned.
- **Applies to:** all batches

### Decision: bash-fence-label-everywhere

- **Decision:** Every ` ```powershell ` fence label in `plugins/mill/skills/mill-setup/SKILL.md` becomes ` ```bash `. Apply via search-and-replace across the whole file, not by enumerating line numbers.
- **Rationale:** Line numbers in the discussion (47-48, 79, 215) are advisory — the proposal was written earlier and SKILL.md may have shifted. The reliable invariant is "no `powershell` fence labels remain in this file".
- **Applies to:** skill-md-fixes batch

### Decision: skill-style-match

- **Decision:** New PowerShell sections in `cli/SKILL.md` and `linting/SKILL.md` must match the existing terse, bullet-list style of those files. No prose paragraphs, no expansion beyond the line counts agreed in discussion (5-10 lines for cli, 2-3 lines for linting).
- **Rationale:** The two SKILL.md files are short by design (cli is 24 lines, linting is 23 lines). Adding multi-paragraph prose would break the skim-readability that makes them useful as boot-time context.
- **Applies to:** skill-md-fixes batch

### Decision: smoke-test-as-batch-verify

- **Decision:** Batch verify command is `bash -c 'export PYTHONPATH="${CLAUDE_PLUGIN_ROOT}/scripts" && python -c "import _wiki"'`. Exit 0 = batch passes.
- **Rationale:** This is the exact snippet the fixed SKILL.md instructs the user to run. If it fails in bash, the new instruction is broken — same regression that issue #3 closed without catching. Running it as `verify:` makes mill-go enforce the smoke test automatically.
- **Applies to:** skill-md-fixes batch

## All Files Touched

- `plugins/mill/skills/cli/SKILL.md`
- `plugins/mill/skills/linting/SKILL.md`
- `plugins/mill/skills/mill-setup/SKILL.md`
