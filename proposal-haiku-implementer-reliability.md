# haiku-4-5 implementer reliability (hang + path mangle)

## Why

Two model-specific implementer bugs only seen with `roles.implementer.model: haiku`. Sonnet and Opus implementers do not exhibit either. Operators currently work around by switching the model, but if haiku is to remain a supported implementer tier (cheap-tier dispatch, mass-batch work, ollama-equivalent local dispatch later) these need investigation.

Layer Z because the fix surface (prompt rendering / brief format / stream-json wiring) overlaps with `_implementer_common.py` and concurrent edits across tasks would conflict.

## What needs to happen

### haiku CLI hangs to 1800s with no observable output (#389)

Three successive batch 1 attempts each ran the haiku-4-5 implementer CLI to its 1800s timeout without producing JSON, file writes, or commits visible to the operator. bg-log only contained the `WORKER START` line until the timeout produced `Claude CLI timed out after 1800s` / `stuck_type=transient`.

Suspect: prompt or stream-json wiring causes haiku to emit no progress events. Hypotheses to investigate:

1. **stream-json mode incompatibility:** haiku's CLI may not honor `--output-format stream-json` reliably for long-running tasks. Compare CLI invocation flags across model tiers and check for haiku-specific stream defaults.
2. **Brief size:** haiku context window is smaller (~200k). Even a single-batch brief with file context can crowd it. Check `_brief.render(...)` output size vs haiku's effective context budget; add a size guard.
3. **Tool-use loop deadlock:** if haiku starts a long tool-use sequence (Edit -> Read -> Edit -> ...) but the CLI's idle-prompt-detection misclassifies the tool-loop pause as "ready", the wrapper may swallow output. Audit `_llm_claude.py` idle detection for tool-call-in-flight.

Expected: incremental output (commits, JSON status lines, or visible file writes) within ~5 min, or surface a clearer "no progress" signal before the 1800s wall.

### haiku wrote underscore-flattened source files to worktree root (#390)

On a single batch 1 attempt the haiku implementer materialised 6 files at the worktree root with underscore-flattened names (e.g. `plugins_mill_scripts_config.py` at root instead of `plugins/mill/scripts/_config.py`). On the same run it also rewrote `plugins/mill/scripts/_review_common.py` and deleted ~75 lines of `plugins/mill/unit_tests/test-review-common.py` -- all outside batch 1's scope. None of this was committed; rolled back via `git checkout` + `rm`.

Suggests haiku misparsed file paths from the implementer brief or the brief's "Edits:" rendering. Hypotheses:

1. **Path delimiter interpretation:** haiku may have read `plugins/mill/scripts/_config.py` and chosen to flatten path separators when writing because the underscore prefix on `_config.py` confused its tokenization.
2. **Brief format issue:** if the brief renders edit targets as a bulleted list with `_`-prefixed filenames, haiku might collapse them. Compare brief output across models and re-render with explicit path delimiters or a YAML block.
3. **Overstep guard:** the existing overstep guard runs on commit, not on write. Since haiku didn't commit these, the guard never fired. Consider an in-loop file-write guard that warns when the implementer writes outside the batch's declared touch set, regardless of commit state.

### Verify across models

Both fixes must not regress sonnet / opus. Add a unit-test harness pass that drives `_implementer_common.py` against a fake-LLM stub with each model's expected stream behavior.

## Done when

- All 2 referenced GitHub issues closed.
- haiku implementer produces observable output (JSON or commits) within ~5 min on a standard batch, or surfaces a clearer "no-progress" signal.
- haiku no longer writes underscore-flattened files; out-of-scope writes are caught before commit.
- Sonnet + Opus implementer behavior unchanged.

## Sources

- #389, #390
