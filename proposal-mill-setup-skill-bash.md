## Summary

mill-setup SKILL.md bruker PowerShell-syntaks (`$env:PYTHONPATH = (Resolve-Path ...)` og `${env:CLAUDE_PLUGIN_ROOT}`) som krasjer i Bash-tool-et. Allerede rapportert to ganger (#3 lukket uten fix, #35 ny). Søk-og-erstatt i én SKILL.md.

## Scope

Kun prose-endringer i `plugins/mill/skills/mill-setup/SKILL.md`. Erstatt:

- `$env:PYTHONPATH = (Resolve-Path 'plugins/mill/scripts').Path` → `export PYTHONPATH="$(realpath plugins/mill/scripts)"`
- `"${env:CLAUDE_PLUGIN_ROOT}/..."` → `"${CLAUDE_PLUGIN_ROOT}/..."`
- Alle ` ```powershell ` fences → ` ```bash `

## Historikk

Issue #3 ble lukket uten at fix ble applisert til SKILL.md. Verifiser at fix faktisk havner i koden denne gangen.

## Original GitHub issues (verbatim)

### Issue #35 — mill-setup SKILL.md: replace PowerShell syntax with bash throughout

**Labels:** (no labels)

## Problem

mill-setup SKILL.md uses PowerShell syntax in two places that fire inside the Bash tool (a Unix shell):

1. **\"How to invoke the helpers\" section** — uses \`\$env:PYTHONPATH = (Resolve-Path 'plugins/mill/scripts').Path\` which crashes with \`syntax error near unexpected token '('\` in bash.

2. **Phase 3 sibling-path snippet** — uses \`\"\${env:CLAUDE_PLUGIN_ROOT}/scripts/_sibling.py\"\` (PowerShell env-var syntax) instead of \`\"\${CLAUDE_PLUGIN_ROOT}/scripts/_sibling.py\"\`.

3. **All code fence labels** — marked \`\`\`powershell\`\`\` throughout, even though every command inside is plain \`python -c \"...\"\` that works in bash unchanged. The label misleads and caused the above errors.

## Fix

- Line 47–49: \`\$env:PYTHONPATH = (Resolve-Path ...)\` → \`export PYTHONPATH=\"\$(realpath plugins/mill/scripts)\"\`
- Line 79: \`\"\${env:CLAUDE_PLUGIN_ROOT}/...\"\` → \`\"\${CLAUDE_PLUGIN_ROOT}/...\"\`
- All \`\`\`powershell fences → \`\`\`bash

## Context

- Reported originally as issue #3 (closed without fix applied).
- Reproduced 2026-04-27 on the same machine — mid-session workaround was \`export PYTHONPATH=...\`.
