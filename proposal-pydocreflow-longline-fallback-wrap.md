`pydocreflow.py` (`plugins/mill/scripts/tools/pydocreflow/pydocreflow.py`) reflows Python docstrings/comments to semantic line breaks (one sentence per line, plus a break at an internal independent-clause boundary). This is correct as far as it goes, but VS Code (like most code editors) does not soft-wrap source lines by default -- a resulting line with no clause boundary to break on can still be a single very long sentence that runs off-screen with horizontal scroll, which is especially bad in side-by-side diff/PR-review view.

This is a **small, targeted addition** to the existing script, not a redesign: a rare last-resort fallback on top of the existing semantic/clause splitting, plus a repo-wide re-run to apply it. Both the code change and the re-run belong in this dedicated task -- not done ad hoc in the hub session -- since the re-run produces real (if narrow) content diffs against the repo, same as the original sweep.

## The rule to implement

After semantic + clause splitting, if a resulting line (including its `#`/docstring prefix and indentation) still exceeds a configurable max-width threshold, and there is no comma+conjunction or semicolon boundary left to break on, wrap it at the nearest word boundary at or before that column as a last-resort fallback -- applied only to that one outlier line, not as a general reflow rule.

This should be rare. Log/report how many lines actually needed this fallback (e.g. a summary line at the end of a `--check`/real run), so it's visible how often it triggers rather than silently applying it everywhere.

**The threshold must not be a hardcoded constant.** Expose it as a `--max-width` CLI argument (default `100`), so it can be changed per invocation without editing source. Document the default and the flag in the script's own module docstring, same as `--check` is documented today.

This is a targeted exception, not a return to fixed-column wrapping -- do not apply it to lines that already fit within the threshold after semantic splitting, and do not touch the sentence/clause-splitting logic itself (that logic is out of scope here; a separate task already investigated and rejected a change to its span-detection helpers, see "Prior art" below).

## Execution model -- scripted, LLM orchestrates

No discussion round, no plan, no reviewer, not mill-quick, not mill-go (mill-quick is also structurally blocked in this repo right now: `pipeline.done_gate` is `null` in `mill-config.yaml`/`config.local.yaml`, so its entry gate would halt immediately). A single orchestrating agent (Sonnet-tier):

1. Reads the current `pydocreflow.py` in full, in particular `reflow_lines`/`reflow_text`/`_emit_item` (where final line strings are produced) and the CLI arg parsing in `main`.
2. Adds the `--max-width` CLI flag (default `100`) and a fallback word-boundary wrap function, applied only to a resulting line that both exceeds the threshold and has no remaining clause boundary. Preserves the line's existing indentation/prefix on every wrapped continuation, same discipline as the rest of the script.
3. Adds a summary count of how many lines triggered the fallback, printed alongside the existing `"N file(s) would change"` / `"N file(s) changed"` summary line.
4. Tests against a handful of files first, including at least one synthetic/sample case with a genuinely long, clause-boundary-free sentence, to confirm the fallback actually triggers and wraps at a word boundary (not mid-word).
5. Runs `verify.py` (already in `plugins/mill/scripts/tools/pydocreflow/`) before and after on changed files -- this still applies unchanged, since the fallback only inserts line breaks at word boundaries, never adds/drops/changes a word.
6. Runs the updated script across all `.py` files in the repo (re-count at execution time).
7. Verifies correctness mechanically, same as the original sweep: `verify.py` (docstring/comment text whitespace-collapsed equality) on every touched file, plus `uvx ruff check .` per this repo's CLAUDE.md convention for ad-hoc Python lint checks.
8. Commits the result -- both the script change and the (expected to be small) repo-wide reflow diff.

## Keep the script

`pydocreflow.py` and `verify.py` already live in-repo at `plugins/mill/scripts/tools/pydocreflow/` -- keep updating them in place, not a new copy. Update the "Last run: ..." line in the script's own module docstring.

## Isolated

Marked isolated: run alone, not in parallel with unrelated work -- a repo-wide Python source diff (even a small one) is easy to collide with in-flight changes.

## Prior art / known pitfalls

A separate investigation (done directly in the hub session, not as a task -- justified there because it was a pure internal-behavior-preserving refactor verified byte-identical, not a content-changing sweep) looked at a *different* reported performance issue in this same script's `_in_backtick_span`/`_in_paren_span` span-detection helpers. That investigation found the reported root cause did not hold under profiling on this repo's actual (already-reflowed) content -- the proposed fix measured *slower*, not faster, and was reverted. The real bottleneck there was the `ast.walk`/`tokenize` discovery layer, out of scope for any of this. Do not carry that abandoned fix forward; it is unrelated to this task's fallback-wrap feature, mentioned here only so this task doesn't rediscover or reintroduce it.