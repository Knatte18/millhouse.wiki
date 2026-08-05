The `python-comments` skill (`plugins/python/skills/python-comments/SKILL.md`) picked up the same line-wrap revision as `mill:markdown`: multi-line docstrings and inline comment blocks now use semantic line breaks (one sentence per line, plus a break at an internal independent-clause boundary -- see the skill's "Line-wrap style -- semantic line breaks, not fixed-column wrapping" section for the exact rule) instead of fixed-column wrapping.

Same as the markdown sweep: this is a **pure mechanical transformation**, scripted, not an LLM rewriting comments by hand. **Line breaks only, never reword, never touch comment content.**

## Execution model -- scripted, LLM orchestrates

No discussion round, no plan, no reviewer, not mill-quick, not mill-go. A single orchestrating agent (Sonnet-tier):

1. Reads the current `python-comments` skill, in particular its "Line-wrap style" section.
2. Writes a script (using Python's `ast`/`tokenize` modules to reliably locate docstrings and comment blocks, rather than regex over raw text) that reflows the text of module/class/function docstrings and multi-line `#`-comment blocks (the "narrate the reasoning" inline comments the skill mandates), using the same sentence/clause-boundary rule as the markdown sweep.
3. Explicitly leaves alone: single-line docstrings and single-line comments that already fit on one line, section-divider docstrings (""" FUNCTIONS FOR X """), any comment/docstring content that looks like example code or literal output (indented blocks, `>>>` doctest prompts), and generated/vendored files.
4. Tests the script against a handful of representative files first (pick from `plugins/mill/scripts/`, which has the repo's heaviest docstring/comment density) and hand-checks the diffs before running it repo-wide.
5. Runs the script across all `.py` files in the repo (re-count at execution time).
6. Verifies correctness mechanically: `python -m py_compile` (or an `ast` parse) on every touched file must succeed -- proves the reflow didn't break string quoting/escaping -- and a whitespace-collapsed diff of comment/docstring text against the original must be identical, proving no words were added, dropped, or changed, only line breaks. Also run this repo's normal ad-hoc Python lint check (`uvx ruff check .`) afterward, per this repo's CLAUDE.md convention.
7. Commits the result, batched by directory if the diff is large enough that one commit is unwieldy -- reviewability, not a hard requirement.

## Keep the script

Check the script into the repo (e.g. under `plugins/mill/scripts/tools/pydocreflow/`) rather than discarding it, same reasoning as `markdown-semantic-linebreaks`: this is at least the second time these skills have changed and required a repo sweep. Document briefly at the top of the script what it does and when it was last run.

## Isolated

Marked isolated: run alone, not in parallel with unrelated work -- a repo-wide Python source diff is easy to collide with in-flight changes. May run in parallel with its sibling `markdown-semantic-linebreaks` specifically (disjoint file types, `.py` vs `.md`) if the operator chooses to spawn both together.

## Prior art / known pitfalls

See `markdown-semantic-linebreaks`'s "Prior art" section -- the fence-nesting, semicolon-preservation, and indentation-preservation bugs found there for markdown reflow have direct analogues here: nested string/comment markers inside a docstring, semicolon-splitting dropping the delimiter, and reflowed comment lines losing their original indentation relative to the surrounding code block.