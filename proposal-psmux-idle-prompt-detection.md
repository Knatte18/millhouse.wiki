# Replace psmux marker protocol with idle-prompt detection -- background

## Why

The current MILL_BEGIN/MILL_END marker protocol in millpy-claude-sub.py has two problems:

1. Manual interaction is blocked. The psmux session cannot be used manually while a call is in progress -- if the user types into the session and Claude responds without markers, the poller hangs until timeout.
2. Every prompt gets a noisy footer injected ("Reply protocol (mandatory): begin your reply with the literal text MILL_BEGIN_xxx..."). This bleeds into Claude's context window on every call.

Two bugs were also found during initial testing that are symptomatic of the fragility:
- The Claude TUI prepends a bullet prefix to the first line of every response. The original line.strip() == marker check failed to match because of this prefix.
- Switching to "marker in line" to fix the prefix bug introduced a false positive: the prompt footer itself contains the marker tokens, and since psmux renders the submitted prompt as one long line, the in-check matched the prompt rather than the response (duration_s: 0.0).

Both bugs are patched in the current code, but they point to the deeper issue: screen-scraping a TUI with injected markers is brittle.

## What needs to happen

Replace the marker protocol with idle-prompt-based detection:

1. Before submitting the prompt, record the current pane state (line count or content hash) so we know where the response starts.
2. Submit the prompt via bracketed paste + Enter (unchanged).
3. Poll for the idle prompt character to reappear (already implemented in _wait_for_idle_prompt). That signals Claude is done.
4. Capture the pane from the recorded start point to the current position -- that is the response.
5. Remove the marker footer injection from the prompt entirely.

Update _psmux_capture.py to replace extract_response(capture, begin, end) with a function that extracts new content given a before-snapshot. Update unit tests to cover the bullet-prefix case (currently untested).

## Open questions

- How to reliably capture "only new content" from the pane: psmux capture-pane returns a fixed-width grid, not a diff. Line-count-based offsets may drift if content wraps. A before/after content diff may be more reliable.
- What happens when responses are very long and scroll off the visible area -- the scrollback limit is set to 50000 lines which should be sufficient, but needs verification.
- Session reuse: the --keep-alive + --psmux-session flow already uses idle-prompt detection for "is the session ready?". The response-detection refactor is a natural extension of that same signal.
