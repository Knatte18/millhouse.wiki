# Replace psmux marker protocol with idle-prompt detection -- background

## Why

The current MILL_BEGIN/MILL_END marker protocol in millpy-claude-sub.py has two problems:

1. Manual interaction is blocked. The psmux session cannot be used manually while a call is in progress -- if the user types into the session and Claude responds without markers, the poller hangs until timeout.
2. The footer injected into every prompt ("Reply protocol (mandatory): begin your reply with the literal text MILL_BEGIN_xxx...") looks exactly like a prompt injection attack. Claude is trained to recognise and resist this pattern -- Haiku explicitly called it out as "a prompt injection attempt" and ignored the instruction. The footer is thus both unreliable and wasteful of context.

Two bugs were also found during initial testing that are symptomatic of the fragility:
- The Claude TUI prepends a bullet prefix to the first line of every response. The original line.strip() == marker check failed to match because of this prefix.
- Switching to "marker in line" to fix the prefix bug introduced a false positive: the prompt footer itself contains the marker tokens, and since psmux renders the submitted prompt as one long line, the in-check matched the prompt rather than the response (duration_s: 0.0).

Both bugs are patched in the current code, but they point to the deeper issue: screen-scraping a TUI with injected markers is brittle.

## Idle-prompt detection

The Claude TUI shows `❯` as its input-ready prompt. This is already used in _wait_for_idle_prompt to detect when a reused session is idle. The same signal can drive response detection:

1. Before submitting, record the current pane content (snapshot A).
2. Submit via bracketed paste + Enter.
3. Poll until `❯` appears in two consecutive snapshots 1 second apart (not just one -- a single sighting could be a transient state mid-tool-call).
4. Capture pane (snapshot B). Extract new content added since snapshot A.
5. No footer injection needed.

Risks:
- A future CC version changes the prompt character. Mitigation: make the idle character configurable.
- A tool response contains `❯` as text. Mitigation: two-snapshot stability check reduces (but does not eliminate) false positives.
- Very long responses scroll off visible area. Mitigation: scrollback is set to 50000 lines; verify this is sufficient in practice.

## Extracting the response without markers

Without begin/end tokens, we need to isolate "what Claude said" from the pane snapshot. Approach: diff snapshot A (before submit) against snapshot B (after idle). The diff is the response, minus the prompt echo. The pane is a fixed-width grid so line-by-line diffing should be straightforward.

## Session resume

When the Claude TUI exits (user closes it, or crash), the TUI prints:
  Resume this session with: claude --resume <session-id>

The session-id is exactly what millpy-claude-sub.py passes via --session-id. A robust framework should detect that the TUI has exited (no idle prompt within a short window after session creation) and restart it with --resume, preserving conversation context across restarts.

## What needs to happen

The goal is a simple `claude -p <prompt>` drop-in that routes through the TUI. Start there; add robustness only where tests expose actual failure modes.

**Phase 1 -- minimal working replacement (~30 lines core)**
1. Remove footer injection from prompt construction entirely.
2. Replace marker-based polling with idle-prompt detection: submit prompt, poll for `❯` stable across two consecutive snapshots 1s apart, capture pane.
3. Extract response: take lines prefixed with `●` (Claude output indicator) since the last `❯` before submission.
4. Update unit tests for bullet-prefix handling in _psmux_capture.py.

**Phase 2 -- robustness (add only as failures are observed)**
5. Pane-diff extraction if bullet-prefix approach proves unreliable for multi-line responses.
6. Auto-resume: if TUI exits mid-session, restart with `--resume <session-id>`.
7. Configurable idle character in case a future CC version changes `❯`.

## Open questions

- What is the right stability window? Two snapshots at 1s is a starting point; may need tuning for slow tool-calls.
- How to handle the case where the pane has scrolled between snapshot A and snapshot B (very long prompts)?
- Does --resume preserve tool permissions (--allowedTools) or must they be re-passed?
