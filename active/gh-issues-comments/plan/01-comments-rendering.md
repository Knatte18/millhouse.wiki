# Batch: comments-rendering

```yaml
task: 3 — par-A — _gh_issues.fetch() inkluderer kommentarer
batch: comments-rendering
cards: 2
verify: python plugins/mill/unit_tests/test-mill-fetch-issues.py
depends-on: []
```

## Batch Scope

This batch delivers the entire feature: a private rendering helper in `_gh_issues.py` plus the wire-up that makes `fetch()` request comments from gh and apply the helper to every issue's body before returning. Implemented as one batch because both cards modify the same two files (`_gh_issues.py` + its test) and share 100% of their `Reads:` set — splitting would force the reviewer and implementer to load the same context twice.

External interface for downstream consumers: `_gh_issues.fetch()` keeps its current signature and return shape (`list[dict]` with keys `number, title, body, labels, createdAt`); the only observable change is that `body` now contains rendered comments appended after the original body when comments exist.

Card 1 is TDD: write the helper plus its table-driven unit tests, run the test file, all helper-test assertions pass while the existing fixture-flow assertions still pass (the existing tests don't exercise the new helper). Card 2 wires the helper into `fetch()`, extends the gh `--json` field list, updates docstrings, and replaces the `fetch`-level mock with a `_subprocess_util.run`-level mock in exactly one of the existing fixture-flow tests so end-to-end rendering is exercised through the CLI.

No batch-local decisions — all rendering policy is captured in `## Shared Decisions` in `00-overview.md`.

## Cards

### Card 1: rendering helper + unit tests

- **Reads:**
  - `plugins/mill/scripts/_gh_issues.py`
  - `plugins/mill/unit_tests/test-mill-fetch-issues.py`
- **Modifies:**
  - `plugins/mill/scripts/_gh_issues.py`
  - `plugins/mill/unit_tests/test-mill-fetch-issues.py`
- **Creates:** none
- **Requirements:**

  Add a private module-level function `_render_body_with_comments(body: str, comments: list[dict]) -> str` to `plugins/mill/scripts/_gh_issues.py`, placed above `fetch()` and below `detect_repo()`. The helper does not raise; it always returns a string.

  Behavior contract:
  - Empty `comments` list → return `body` unchanged (string equality, no trailing whitespace mutation).
  - Non-empty `comments` → sort by `createdAt` ascending using `comment["createdAt"]` as the key, then take the first 10 entries, render each one as a Markdown comment block, and assemble the final string per the rendering format in `00-overview.md` `## Shared Decisions` (horizontal rule between original body and first rendered comment, blank lines as specified, `**Comment by <author> (<createdAt>):**` header line, comment body verbatim).
  - For each rendered comment: `<author>` is `comment["author"]["login"]` if `comment["author"]` is a non-`None` mapping, otherwise the literal string `[deleted]`. `<createdAt>` is `comment["createdAt"]` verbatim. The comment body is `comment["body"]` verbatim (including internal newlines and including the empty-string case).
  - Truncation: if `len(comments)` is greater than 10 (after sort, before slice), append the literal line `*[N more comments truncated]*` after the last rendered comment block, where `N` is `len(comments) - 10`. The marker is preceded by exactly one blank line and is the final line of the returned string (no trailing newline beyond what the renderer naturally produces).
  - Helper is pure (no I/O, no subprocess, no global state).

  Add table-driven unit tests for the helper to `plugins/mill/unit_tests/test-mill-fetch-issues.py`. Group them under a clearly-labeled section in the existing `main()` function (e.g. a comment header like `# Test: _render_body_with_comments`). Import the helper directly: `from _gh_issues import _render_body_with_comments`. Test cases (one assertion block per case, each printing PASS/FAIL with a unique label):

  1. Empty comments list — input body string returned unchanged (exact equality).
  2. Single comment — output starts with the original body, contains exactly one `---` horizontal rule line, and contains one `**Comment by ` header line whose body matches verbatim.
  3. Three comments supplied with non-monotonic `createdAt` values — assert the rendered output orders them ascending by `createdAt` (the first comment's body appears at the smallest-`createdAt` position regardless of input order).
  4. Exactly 10 comments — all 10 comment bodies appear in output; no truncation marker line is present.
  5. 11 comments — the first 10 (after sort) are rendered; the 11th comment's body is NOT in the output; the trailing marker reads exactly `*[1 more comments truncated]*`.
  6. 15 comments — first 10 rendered; trailing marker reads exactly `*[5 more comments truncated]*`.
  7. Single comment with `author: None` — the rendered header reads `**Comment by [deleted] (<createdAt>):**`.
  8. Single comment with `body: ""` — output still contains the header line; the body section is the empty string (the comment block is the header line followed by an empty line, with no body text).

  Each test case constructs synthetic comment dicts inline (no helper factories — the test file convention is straight inline data; see existing `_FIXTURE_ISSUES` style). Use the same `errors += 1` / PASS / `print(... file=sys.stderr)` idiom the existing tests use so the final summary line "All mill-fetch-issues unit tests passed." remains accurate.

  After adding the tests, run `python plugins/mill/unit_tests/test-mill-fetch-issues.py` and confirm exit code 0 with the existing tests still passing.

- **Commit:** `feat(_gh_issues): add _render_body_with_comments helper + tests`

### Card 2: wire helper into fetch + docstrings + extend fixture-flow test

- **Reads:**
  - `plugins/mill/scripts/_gh_issues.py`
  - `plugins/mill/scripts/_subprocess_util.py`
  - `plugins/mill/scripts/mill-fetch-issues.py`
  - `plugins/mill/unit_tests/test-mill-fetch-issues.py`
- **Modifies:**
  - `plugins/mill/scripts/_gh_issues.py`
  - `plugins/mill/unit_tests/test-mill-fetch-issues.py`
- **Creates:** none
- **Requirements:**

  In `plugins/mill/scripts/_gh_issues.py`:

  - Extend the `gh issue list` invocation in `fetch()` to request the `comments` field. Concretely, change the `--json` argument value from `"number,title,body,labels,createdAt"` to `"number,title,body,labels,createdAt,comments"`. All other arguments (`--repo`, `--state open`, `--limit`) are unchanged.
  - After parsing the gh JSON output into the issues list, iterate over each issue dict and replace its `body` value with `_render_body_with_comments(issue["body"], issue.pop("comments", []))`. The `pop` removes the `comments` key from the returned dict so the public shape stays the same five keys (`number, title, body, labels, createdAt`). Tolerate the absence of the `comments` key (defensive — should always be present per the gh CLI contract, but `.pop(..., [])` keeps the helper from raising on a hypothetical malformed response).
  - Update the module-level docstring (lines 1–17) to mention that `body` includes rendered comments appended after the original body when the issue has comments. Update `fetch()`'s docstring to say the same thing in one sentence. Do not list `_render_body_with_comments` in the "Public API" section of the module docstring (it is private).
  - No new exceptions, no new error handling. `_render_body_with_comments` is total over the legal gh JSON shape; if gh returns malformed comment dicts (e.g. missing `createdAt`), letting the `KeyError` bubble up via `fetch()` is acceptable since this would mean gh changed its API and the caller would need to know.

  In `plugins/mill/unit_tests/test-mill-fetch-issues.py`:

  - The existing test file has three top-level test blocks (happy path, `--out` override, `GhError` path). Modify the **happy-path block** so it patches `_gh_issues._subprocess_util.run` with a fake `subprocess.CompletedProcess` (returncode=0, stdout=JSON string with comments-bearing fixture data, stderr="") instead of patching `mill_fetch_issues._gh_issues.fetch`. The fake stdout JSON should mimic gh's actual output shape: a list of dicts with keys `number, title, body, labels, createdAt, comments`, where one fixture issue has 2 comments and another has 0. Also patch `_gh_issues._subprocess_util.run` for the `gh repo view` call inside `detect_repo()` (returncode=0, stdout=`"owner/repo\n"`).
  - Assert that the JSON written to `.scratch/issues.json` (read back from disk) contains an entry whose `body` field starts with the original body text, contains a `---` line, and contains the substring `**Comment by ` followed by the comments-bearing fixture issue's first comment body. Assert that the comments-free fixture issue's `body` is byte-identical to its input body.
  - Leave the `--out` override and `GhError` test blocks unchanged — they continue to mock at the `_gh_issues.fetch` boundary because they do not exercise the rendering path. Update `_FIXTURE_ISSUES` only if you want to share data; if simpler to inline the gh-shaped fixture in the modified happy-path block, do that instead.
  - Run `python plugins/mill/unit_tests/test-mill-fetch-issues.py` after the changes and confirm exit code 0 with all original tests still passing plus the new rendering assertion.

- **Commit:** `feat(_gh_issues): include comments in fetched issue bodies`

## Batch Tests

The batch is verified by `python plugins/mill/unit_tests/test-mill-fetch-issues.py` (declared in the batch frontmatter `verify:` field). After Card 2 completes, this command must exit 0. Coverage:

- Card 1 adds 8 helper-direct test cases for `_render_body_with_comments` (empty list, single, ordering, exact cap, just-over-cap, well-over-cap, deleted author, empty body).
- Card 2 modifies the existing happy-path test to drop down to the subprocess-mock layer so it exercises `fetch()` end-to-end including the new gh `--json` field list and the rendering wire-up; the `--out` override and `GhError` tests remain at the `fetch`-mock boundary.

The batch does not introduce new integration tests; the change does not touch `git`, `claude`, or any flow exercised by `plugins/mill/integration_tests/`.
