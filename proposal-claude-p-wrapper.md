# psmux wrapper for claude -p -- background

## Why

Mill uses `claude -p` (headless/print mode) extensively -- to spawn reviewers and
implementers from a Python orchestration layer. On a Max plan subscription, `claude -p`
calls are billed as API usage (against API credits), not against the subscription. With
3 parallel sessions running, $200/month in API credits is consumed in a single day.

Interactive `claude` sessions (no `-p` flag) are covered by the subscription. The goal
is to route mill's programmatic `claude` invocations through subscription usage instead.

## What Ole suggested

Colleague Ole (Linux) proposed: create a wrapper script aliased to `claude -p` that
instead:

1. Creates a tmux session with a unique ID
2. Runs `claude` interactively inside it
3. Sends the prompt text via `tmux send-keys`
4. Waits for Claude to output a sentinel string (e.g. `__DONE__`)
5. Captures the output via `tmux capture-pane`
6. Tears down the session
7. Returns the output to the caller

From the Python layer's perspective this is identical to calling `claude -p`.

## Why not Agent tool / redesign to Claude Code's internal agents

Mill's Python layer (`_llm_claude.py`, `_reviewer_*.py`) calls `claude -p` as a
subprocess. This is intentionally LLM-agnostic -- the same Python layer can call Gemini
or other providers by swapping the command. Replacing `claude -p` with Claude Code's
internal `Agent` tool would:

- Lock mill into Claude as the LLM
- Remove the Python abstraction layer
- Require significant redesign

The wrapper approach preserves the abstraction. Python calls the wrapper; the wrapper
is LLM-agnostic.

## psmux: Windows-native tmux

tmux doesn't run natively on Windows. psmux (https://github.com/psmux/psmux) is a
Windows-native implementation:

- ~2000 GitHub stars, actively maintained (last update: 2026-05-15)
- Speaks the tmux command language (83 commands)
- Supports `send-keys` and `capture-pane` -- both required for the wrapper
- Native Windows (no WSL needed), integrates with Windows Terminal and PowerShell 7+

psmux also has first-class Claude Code documentation including a
`CLAUDE_CODE_EXPERIMENTAL_AGENT_TEAMS=1` + `--teammate-mode tmux` feature for
interactive agent spawning -- but this is a separate, Claude-locked mechanism and not
what this task is about.

## Technical challenges

### Output capture

`psmux capture-pane -p` outputs the pane content to stdout. The buffer will contain
ANSI escape codes and the prompt text. The wrapper must:

- Strip ANSI codes
- Strip the prompt text that was sent
- Extract only Claude's response
- Poll until the sentinel is detected (Claude streams output)

### Sentinel protocol

Mill's prompts don't currently include a sentinel instruction. Every prompt template
that goes through `claude -p` needs to instruct Claude to end its response with a
sentinel string. This requires a sweep of `plugins/mill/templates/`. A unique sentinel
like `<<<MILL_DONE>>>` is safer than `__DONE__` which could appear in normal output.

### JSON output format

Mill uses `--output-format json` and `--output-format stream-json` with `claude -p`.
Interactive mode doesn't support these flags. Two options:

1. Wrapper instructs Claude to output JSON in the prompt itself, parses accordingly
2. Wrapper captures plain text and the Python layer is updated to handle plain text

Option 2 is more robust long-term but requires changes across the Python layer.

### Parallel calls

Mill spawns multiple reviewers in parallel. The wrapper must generate unique session
IDs (e.g. `psmux-{uuid}`) and tear down each session independently after use.

### PowerShell 7+

psmux requires PowerShell 7+. The user has `pwsh` (PS7) available. Legacy
`powershell` (5.1) will not work.

## Proposed implementation sketch

1. A wrapper script (PowerShell or Python using `pywinpty`) that:
   - Accepts same arguments as `claude -p`
   - Creates a psmux session with unique ID
   - Runs `claude` interactively
   - Sends prompt + sentinel instruction via `send-keys`
   - Polls `capture-pane` until sentinel appears
   - Returns cleaned output and tears down session

2. Update `_llm_claude.py` and other callers to invoke wrapper instead of `claude -p`

3. Add sentinel instruction to all prompt templates in `plugins/mill/templates/`

4. Update JSON-handling in the Python layer if switching away from
   `--output-format json`

The wrapper script can live in `plugins/mill/scripts/` and be invoked with an absolute
path -- does not need to be on PATH.

## Verify billing before building

Before investing in the implementation, a quick smoke test: run one interactive
`claude` session via psmux and check whether it appears as subscription usage or API
usage in the Anthropic dashboard. If both modes draw from the same pool, the approach
is moot.

## Open questions

- Does psmux `capture-pane` work reliably while `claude` is mid-response (streaming)?
  Need to determine polling strategy and timing.
- `<<<MILL_DONE>>>` as sentinel -- could Claude ever produce this in normal output?
  Needs evaluation.
- PowerShell wrapper vs Python wrapper using `pywinpty` -- Python is more consistent
  with the rest of mill's tooling.
- Does `--output-format json` need to be preserved, or is a plain-text output format
  acceptable for all callers?

## Related

- psmux repo: https://github.com/psmux/psmux
- psmux Claude Code docs: https://github.com/psmux/psmux/blob/master/docs/claude-code.md
- Anthropic Agent SDK billing article: https://support.claude.com/en/articles/15036540-use-the-claude-agent-sdk-with-your-claude-plan
- mill LLM layer: `plugins/mill/scripts/_llm_claude.py`
- mill reviewer scripts: `plugins/mill/scripts/_reviewer_*.py`
- mill prompt templates: `plugins/mill/templates/`
