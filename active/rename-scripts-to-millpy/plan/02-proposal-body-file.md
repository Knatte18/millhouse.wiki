# Batch: proposal-body-file

```yaml
task: 17 — par-E — Per-script skill wrappers (and/or rename to millpy-*)
batch: proposal-body-file
cards: 3
verify: python plugins/mill/unit_tests/test-millpy-add.py
depends-on: [foundation-rename]
```

## Batch Scope

Adds the `--proposal-body-file <path>` flag to `millpy-add.py` (folded scope from issue #37 — heredoc-loss bug when long bodies are passed via `--proposal-body`). Mutually exclusive with the existing `--proposal-body` flag. New unit test `test-millpy-add.py` is written first (TDD); production code is then implemented to make it green; finally the `mill-add` SKILL.md body is hand-edited to document the new flag.

**External interface:** `millpy-add.py` gains one argparse option. The flag accepts a path to a UTF-8 file; file contents become the proposal body. The mill-add SKILL.md gains a documentation block describing when to use `--proposal-body-file` vs `--proposal-body`.

**Batch-local decision:** mutual-exclusion is implemented via `parser.add_mutually_exclusive_group()`; passing both flags produces argparse's standard mutually-exclusive error message.

## Cards

### Card 11: Write `test-millpy-add.py` (TDD — failing tests first)

- **Reads:**
  - `plugins/mill/scripts/millpy-add.py`
  - `plugins/mill/unit_tests/test-shortcut-wrapper.py`
  - `plugins/mill/unit_tests/test-mill-merge-inplace.py`
  - `plugins/mill/unit_tests/test-millpy-spawn.py`
  - `.millhouse/wiki/active/rename-scripts-to-millpy/discussion.md`
- **Modifies:** none
- **Creates:**
  - `plugins/mill/unit_tests/test-millpy-add.py`
- **Requirements:** Create a new unit test that covers the `--proposal-body-file` flag (which does not exist yet — these tests must FAIL on first run). The test file structure should mirror existing unit tests (`test-shortcut-wrapper.py` is a clean example): `from __future__ import annotations`, `sys.path.insert` for the scripts dir, a `main()` function returning 0/1, an `if __name__ == "__main__":` guard.

  Required test cases (each should produce a clear PASS/FAIL line on stdout/stderr):

  1. **`--proposal-body-file <path>` reads file content and uses it as the proposal body.** Use `tempfile.TemporaryDirectory()` to create a fake wiki root with a minimal `Home.md` (just `# Tasks\n`); write a temp proposal-body file containing a known multi-line markdown payload (include backticks, headings, and blank lines to mirror the heredoc-loss case); invoke `millpy-add.main(["test-slug", "--title", "Test", "--proposal-body-file", str(file_path)])` (use `runpy.run_path` if importing by name fails because of the hyphen — see existing tests for the pattern). Assert the resulting `proposal-test-slug.md` in the fake wiki contains the file's content byte-for-byte. The test will need to monkeypatch `_paths.resolve_wiki_path` and the wiki-lock helpers to point at the tempdir, OR set up the tempdir as a real git repo and use the production resolver — pick whichever pattern matches existing unit tests for `mill-add` (there is none today; mirror `test-millpy-spawn.py` for the tempdir-as-fake-clone pattern).

  2. **`--proposal-body` and `--proposal-body-file` together → SystemExit (argparse error).** Invoke `millpy-add.main(["test", "--title", "T", "--proposal-body", "x", "--proposal-body-file", "/tmp/x"])`; assert it raises `SystemExit` with non-zero code (argparse's mutually-exclusive error). Reading the file path is NOT attempted because argparse rejects before main runs.

  3. **`--proposal-body-file <missing-path>` → clean SystemExit with helpful stderr message.** Pass a path that does not exist. The script's main() must exit non-zero with a stderr message mentioning the missing file path. No partial wiki writes (Home.md must be untouched).

  Use `_paths.resolve_wiki_path` and the same lock patterns as production `millpy-add.py`. Run the test directly: `python plugins/mill/unit_tests/test-millpy-add.py` should exit 1 (since the flag does not exist yet — argparse will report unknown option, which causes test 1 to fail and tests 2/3 to fail differently).

  After this card runs, `python plugins/mill/unit_tests/test-millpy-add.py` is expected to FAIL (the next card makes it green).
- **Commit:** `task: test-millpy-add — failing tests for --proposal-body-file (TDD)`

### Card 12: Implement `--proposal-body-file` in `millpy-add.py`

- **Reads:**
  - `plugins/mill/scripts/millpy-add.py`
  - `plugins/mill/unit_tests/test-millpy-add.py`
- **Modifies:**
  - `plugins/mill/scripts/millpy-add.py`
- **Creates:** none
- **Requirements:**
  - **Preserve / ensure `main(argv)` signature.** `main()` MUST be declared as `def main(argv: list[str] | None = None) -> int` and pass `argv` through to `parser.parse_args(argv)`. The current implementation already has this shape (see line 96 in the pre-rename file); do NOT regress it to `parser.parse_args()` (no-arg) form — Card 11's tests invoke `main([...])` with an argv list, and a regression here breaks all three tests with `TypeError`.
  - In `main()`, replace the existing `parser.add_argument("--proposal-body", ...)` with a mutually-exclusive group containing both flags:

    ```python
    body_group = parser.add_mutually_exclusive_group()
    body_group.add_argument(
        "--proposal-body",
        default=None,
        help=(
            "Long-form background as inline string. When provided, creates "
            "proposal-<slug>.md at wiki root and links the heading to it. "
            "For long bodies that may contain heredoc-fragile characters "
            "(backticks, quotes), prefer --proposal-body-file."
        ),
    )
    body_group.add_argument(
        "--proposal-body-file",
        default=None,
        type=Path,
        help=(
            "Path to a UTF-8 file whose contents become the proposal body. "
            "Use this for long bodies — it bypasses shell heredoc quoting "
            "issues that mangle backticks and quotes."
        ),
    )
    ```

  - After parsing, normalise the two flags into a single string variable that the rest of `main()` consumes:

    ```python
    if args.proposal_body_file is not None:
        if not args.proposal_body_file.exists():
            raise SystemExit(
                f"--proposal-body-file path does not exist: {args.proposal_body_file}"
            )
        proposal_body = args.proposal_body_file.read_text(encoding="utf-8")
    else:
        proposal_body = args.proposal_body
    ```

  - Replace the existing `has_proposal = args.proposal_body is not None` line with `has_proposal = proposal_body is not None`. Replace any subsequent reference to `args.proposal_body` with `proposal_body`. Ensure the proposal-file write step uses `proposal_body` as its content.

  - Argparse's mutually-exclusive group automatically rejects both flags being supplied; no manual check needed.

  - Do NOT touch any other behavior in `millpy-add.py`. The existing `--summary`, `--title`, slug validation, lock acquisition, and Home.md / sidebar regeneration logic stays untouched.

  - After this card, `python plugins/mill/unit_tests/test-millpy-add.py` exits 0.
- **Commit:** `task: millpy-add — add --proposal-body-file flag (mutually exclusive)`

### Card 13: Update `mill-add` SKILL.md to document `--proposal-body-file`

- **Reads:**
  - `plugins/mill/skills/mill-add/SKILL.md`
  - `plugins/mill/scripts/millpy-add.py`
- **Modifies:**
  - `plugins/mill/skills/mill-add/SKILL.md`
- **Creates:** none
- **Requirements:** Card 5 (in `foundation-rename`) already updated `mill-add.py` → `millpy-add.py` references in this SKILL.md; this card adds ONLY the new `--proposal-body-file` flag documentation. The skill body already documents `--proposal-body` (and demonstrates heredoc patterns in PowerShell). Add a paragraph in the `## How to call the script` section recommending `--proposal-body-file` as the preferred way to pass long bodies, and update one of the two examples (the "Example — task with proposal" block) to demonstrate the file-based flow:

  - Add a one-line note after the existing `--proposal-body` notes block: "For bodies longer than ~30 chars or containing backticks/quotes, prefer `--proposal-body-file <path>` — write the body to a temp file (e.g. `.scratch/proposal-<slug>.md`) and pass the path. Avoids heredoc-quoting issues that mangle markdown."
  - Replace the "Example — task with proposal" code block (currently uses PowerShell `@"..."@` heredoc) with a two-step example: (1) write a temp file via `Set-Content` or equivalent, (2) invoke `millpy-add.py mill-review-ensemble --title "..." --summary "..." --proposal-body-file .scratch/proposal-mill-review-ensemble.md`. Keep the original heredoc example as well, but mark it explicitly as the "short body" form (renamed from "task with proposal" → "task with short proposal body").
  - The frontmatter `description:` field stays as-is (the description still accurately describes what mill-add does; the new flag is a parameter, not a behavior change).
  - The skill name (`mill-add` in frontmatter) and skip-list-eligibility (mill-add is in `SKILL_GENERATOR_SKIP`) ensure this hand-written content survives generator regeneration.
  - Do NOT change unrelated prose, examples, error tables, or non-goals sections. Do NOT touch the `mill-add.py` → `millpy-add.py` references — those were already substituted in Card 5.
- **Commit:** `task: mill-add SKILL.md — document --proposal-body-file flag`

## Batch Tests

`verify: python plugins/mill/unit_tests/test-millpy-add.py` exits 0 only when all three test cases from Card 11 pass against the implementation in Card 12. Card 13 is a documentation-only edit not covered by the verify command — the plan reviewer reviews it, and `mill-skills-index` (run later) confirms the SKILL.md remains parseable.

If verify fails:
- Test 1 fail (file content not used) → most likely the `proposal_body = args.proposal_body_file.read_text(...)` substitution missed a downstream reference to `args.proposal_body`. Re-grep `millpy-add.py` for `args.proposal_body` and replace.
- Test 2 fail (mutual-exclusion not enforced) → `add_mutually_exclusive_group()` was not used; verify both flags are added to the group, not the parser directly.
- Test 3 fail (missing file message) → the `if not args.proposal_body_file.exists()` guard is missing or raises the wrong exception type.
