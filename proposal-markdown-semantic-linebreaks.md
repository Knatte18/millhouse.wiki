The mill:markdown skill's "No fixed-column hard-wrapping" section (`plugins/mill/skills/markdown/SKILL.md`) was revised to use semantic line breaks: prose paragraphs and list items now use one sentence per line, plus a break at an internal independent-clause boundary (a semicolon, or a comma immediately followed by a coordinating conjunction with an explicit subject before the next verb -- see the skill's current wording) instead of the older "single continuous line per paragraph, let the viewer soft-wrap" rule.

This is a **pure mechanical transformation** -- the reflow rule is syntactic, not a content-judgment call. It must be done by a script, not by an LLM rewriting files by hand. **Line breaks only, never reword.**

## Execution model -- scripted, LLM orchestrates

No discussion round, no plan, no reviewer, not mill-quick, not mill-go. A single orchestrating agent (Sonnet-tier):

1. Reads the current `plugins/mill/skills/markdown/SKILL.md` in full.
2. Writes a script that reflows markdown prose/list-item paragraphs to semantic line breaks: split on sentence-ending punctuation followed by a capital letter (guarding common ambiguous cases -- "e.g."/"etc.", periods inside URLs or inline code spans, decimal numbers); split inside a sentence at the comma+coordinating-conjunction / semicolon boundary per the skill's explicit-subject test, defaulting to no-split when ambiguous. Never touch fenced code blocks (including a fence nested inside another fence -- track fence-open/close by matching backtick-run length per CommonMark, not a naive toggle), inline code spans, YAML frontmatter, headings, tables, blockquotes, or link-reference definitions; preserve each paragraph's original leading indentation so list-item continuation paragraphs stay attached to their list item.
3. Tests the script against a handful of representative files first (pick ones with nested fences, tables, and indented list continuations -- `plugins/mill/templates/review-output.schema.md` and `doc/backlog.md` are known to exercise these cases) and hand-checks the diffs before running it repo-wide.
4. Runs the script across all `.md` files in the repo (re-count at execution time; ~109 as of 2026-08-05, excluding the `.wiki` junction).
5. Verifies correctness mechanically: diff the reflowed output against the original with all whitespace collapsed to single spaces -- they must be identical. Any mismatch means the script ate, altered, or reordered content, not just line breaks, and must be fixed before proceeding.
6. Commits the result.

## Keep the script

Check the script into the repo (e.g. under `plugins/mill/scripts/tools/mdreflow/`) rather than discarding it -- this is at least the second time the markdown skill's line-break rule has changed and required a repo sweep. Document briefly at the top of the script what it does and when it was last run.

## Isolated

Marked isolated: run alone, not in parallel with unrelated work -- a repo-wide markdown diff is easy to collide with in-flight changes. May run in parallel with its sibling `python-comments-linebreak-sweep` specifically (disjoint file types, `.md` vs `.py`) if the operator chooses to spawn both together.

## Prior art / known pitfalls

A first-pass attempt at this (done ad hoc in the hub worktree, not as a task, and abandoned before completion) surfaced real bugs worth avoiding: (a) a naive toggle-based fence tracker breaks on a fence nested inside another fence (e.g. `plugins/mill/templates/review-output.schema.md`'s example block, which shows a ```yaml fence inside a ```markdown fence) -- must track fence-open/close by backtick-run length per CommonMark, not a simple toggle; (b) splitting on `; ` must keep the semicolon attached to the preceding clause, not drop it; (c) rewrapped lines must inherit the paragraph's original leading indentation, or list-continuation paragraphs lose their attachment to the parent list item and CommonMark reparses them as a new top-level paragraph.