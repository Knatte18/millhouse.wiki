# Replace claude -p with psmux-routed LLM dispatch -- background

## Why

Current mill uses `claude -p` to dispatch reviewers and implementers. This bills
against API credits. We need to route through interactive `claude` inside a
psmux session so the same work bills against the subscription. Hard deadline:
**15. juni 2026**. The mill-config flag `llm.claude.psmux.via_psmux` already
exists and the wrapper script `millpy-claude-sub.py` is written, but turning
the flag on currently hangs with no response and no error -- so it is disabled
in `mill-config.yaml`.

## Preliminary diagnosis

Symptom (per user): "Det skjer ingenting. Den bare står der. Venter på
respons. Ingenting skjer. Det er som om psmux bare stanser opp."

Most likely root cause:

`millpy-claude-sub.py:213` and `:237` call

```python
_psmux.new_session(session_name, shell_argv=["pwsh", "-NoLogo", "-NoProfile"])
```

`_psmux.new_session` (`_psmux.py:42`) forwards `shell_argv` as
`psmux new-session -- pwsh ...`. psmux does a PATH lookup on `pwsh`, which on
this user's machine resolves to
`C:\Users\hanf\AppData\Local\Microsoft\WindowsApps\pwsh.exe` -- a 0-byte
App Execution Alias stub. Microsoft Store is blocked (no admin), so the stub
either fails silently or attempts to open the Store and hangs. The pane
spawns but no shell is alive inside it.

The wrapper then calls `send_keys "Get-Command claude ..."`. The keystrokes go
into a dead pane. `_wait_for_marker_in_pane(... "CLAUDE_READY", 60s)` polls
until it times out -- which explains the long "ingenting skjer" pause.

Verified facts that point at this:

- `dir C:\Users\hanf\AppData\Local\Microsoft\WindowsApps\pwsh.exe` shows 0 bytes
- User has a working portable PowerShell 7 at `C:/Code/tools/powershell7/pwsh.exe`
- `.psmux.conf` was just updated to set `default-shell` to that path -- but
  `new_session` ignores `default-shell` when `--` overrides the launch argv

## Fix (primary)

Stop relying on PATH lookup. Either:

1. Hard-code absolute pwsh path in `millpy-claude-sub.py` -- simple, not portable.
2. Add a `llm.claude.psmux.shell_path` config key (defaulting to `pwsh`),
   read it in `millpy-claude-sub.py`, pass through to `new_session`. Portable.

Recommendation: option 2. Falls back to `pwsh` on machines where the PATH
lookup is fine.

## Secondary suspects (verify after primary fix works)

Worth instrumenting once the shell actually launches:

1. `millpy-claude-sub.py:117` and `:135` use Unicode `❯` (heavy right
   chevron) to detect Claude's idle prompt. If `capture_pane` returns bytes
   decoded with the wrong codec (cp1252 on Windows), the comparison will fail
   even when the glyph is on screen. Worth adding a debug pass that prints
   `repr(line)` for the first ~20 lines.
2. `millpy-claude-sub.py:287` does
   `_psmux.send_keys(..., "Enter", enter=False)` after a bracketed paste.
   Verify that `_psmux.send_keys` translates `"Enter"` to the key name (tmux
   convention) rather than sending literal text. Behaviour depends on the
   `enter=` and `literal=` flag interplay.
3. `millpy-claude-sub.py:215` sleeps only 1.0s after `new_session` before
   trying the readiness probe. With Cortex XDR scanning every spawned process
   on this machine, pwsh bootstrap can take longer than that. Probably need
   a readiness loop rather than a fixed sleep.

## Out of scope for the 15. juni fix (longer-term notes)

User raised broader architectural ideas during the same session. These should
become separate tasks once the immediate fix lands:

- One psmux **window per repo**. Main pane per worktree session. Sub-agent
  (one at a time) spawns directly under the owning session pane.
- Wrapper layer tracks `owner_pane -> sub_pane` mapping in memory; psmux
  itself stores no ownership metadata.
- Built-in `resume()` method that handles two distinct failure modes:
  (a) wrapper process died, psmux server alive -- just reattach via stored
  pane IDs; (b) psmux server also died -- recreate panes, re-spawn LLMs with
  `claude -c <session_id>`, inject caller-provided resume prompt.
- Eventual migration of all mill to Go for sub-100ms script startup and a
  unified concurrency story. Strangler Fig from leaves inward.

## Deadline

**15. juni 2026.** Primary fix must land and `via_psmux: true` must be the
default in `mill-config.yaml` before then. Architectural ideas above can
slip; the billing switch cannot.
