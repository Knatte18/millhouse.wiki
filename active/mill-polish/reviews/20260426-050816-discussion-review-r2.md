Now I have everything needed to write the review.

---

# Review: mill v2 housekeeping: fix, cleanup, and convenience

```yaml
verdict: GAPS_FOUND
reviewer_model: sonnetmax_tool
reviewed_file: wiki/active/mill-polish/discussion.md
date: 2026-04-26
```

## Findings

### [GAP] Multi-select title-proposal protocol undefined
**Section:** A7 — Multi-select picker
**Issue:** A7 says "the calling Claude session (frontend) proposes a merged title+slug" but `--merge-slug` was explicitly rejected because "the script is interactive anyway." No protocol bridges these: how does the LLM-proposed title get into the script's interactive flow (pause-for-stdin? structured stdout message? something else)?
**Fix:** Specify the handoff mechanism — e.g., "the script prints the selected entries' bodies and prompts `Enter merged title:` via stdin; the Claude session reads the bodies, suggests a title in the conversation UI, and the user types or accepts it into the script's stdin prompt."

### [NOTE] `_vscode.write_settings` signature wrong in Gotchas
**Section:** Gotchas — `_vscode.py`
**Issue:** Gotchas says the function "currently takes `color_hex` and `window_title` as positional args" — verified: the actual signature is `write_settings(color_hex, window_title, target)`, three positional params, not two.
**Fix:** Correct to three args so the plan writer's refactored signature accounts for `target`.

## Verdict

GAPS_FOUND  
One GAP: the multi-select title-proposal handoff protocol between the Python script and the Claude frontend is unspecified and cannot be unambiguously implemented.