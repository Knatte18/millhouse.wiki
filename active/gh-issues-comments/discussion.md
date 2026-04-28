# Discussion: 3 — par-A — _gh_issues.fetch() inkluderer kommentarer

```yaml
task: 3 — par-A — _gh_issues.fetch() inkluderer kommentarer
slug: gh-issues-comments
status: discussing
parent: main
```

## Problem

`_gh_issues.fetch()` (in [`plugins/mill/scripts/_gh_issues.py`](../../../hub/plugins/mill/scripts/_gh_issues.py)) calls `gh issue list --json number,title,body,labels,createdAt`. Issue **comments are not in that field set**, so any context that the user added in a comment thread is lost downstream.

Downstream that hurts is `mill-ghissues-to-tasks` ([SKILL.md](../../../hub/plugins/mill/skills/mill-ghissues-to-tasks/SKILL.md)): the skill reads `.scratch/issues.json`, summarizes each issue for the user, and decides whether the issue becomes a new task or folds into an existing one. During the 2026-04-28 triage of 32 open issues, 6–10 issues had relevant extra context in comments that `fetch()` had stripped — the user noticed because they had used comments as the natural place to add follow-up info to their own bug reports. Triage decisions were made on partial data.

The user's mental model: comments on these issues are extra paragraphs that *should have been* part of the body. The fix is to make them part of the body — i.e. concatenate comment text under the original body before `fetch()` returns. No new field, no schema change for callers; the body just gets longer.

**Why now:** 2 of the 17 hub backlog tasks were drafted from this triage run on incomplete data. A second triage pass with the full picture is wanted before more autonomous flows (`mill-autofix` etc.) start consuming this output.

## Scope

**In:**

- Add `comments` to the `--json` field list in `_gh_issues.fetch()`'s `gh issue list` invocation.
- Render fetched comments as Markdown text and append them to the issue's `body` string before returning. Per-comment fields rendered: author login (flat string), `createdAt`, `body`. No new top-level field on the returned dict.
- Cap rendered comments per issue at **10**. If the issue has more, render the first 10 and append a single trailing line `*[N more comments truncated]*` (where N is the count beyond 10).
- Sort comments by `createdAt` ascending before rendering, so chronology is stable regardless of gh's default order.
- Empty comments list → body unchanged (no separator, no header, nothing appended).
- Update the module-level docstring + `fetch()` docstring in `_gh_issues.py` to document the new behavior (the existing docstring enumerates the returned shape and must mention that `body` now includes rendered comments).
- Extend the existing test fixture in [`test-mill-fetch-issues.py`](../../../hub/plugins/mill/unit_tests/test-mill-fetch-issues.py) to include comments on at least one fixture issue, and assert that the rendered body of that fixture contains the comment text.

**Out:**

- No new top-level `comments` field on the returned dict (rejected — see Decisions).
- No changes to `mill-ghissues-to-tasks/SKILL.md` prose. It already says "show … a brief summary of its body"; comments are now in `body`, so the skill is naturally extended without edits.
- No changes to `mill-fetch-issues.py` (CLI wrapper). It is shape-agnostic — it serializes whatever `_gh_issues.fetch()` returns.
- No new dedicated `test-gh-issues.py` unit-test file. The rendering helper is exercised through the existing fixture-based test.
- No changes to `close_with_comment()`.
- No pagination of comments (the cap is the only bound). No per-comment length cap. No filtering by author or `authorAssociation`. No special handling of `isMinimized` / `reactionGroups` / `viewerDidAuthor` etc. — those fields are dropped at render time.
- No update to `proposal-gh-issues-comments.md`. The proposal text spec'd a separate `comments: list[dict]` field; the realised design folds comments into `body` instead. The proposal is a stub anyway and is not authoritative once mill-plan runs.

## Decisions

### Concatenate comments into `body`, no separate `comments` field

- **Decision:** `_gh_issues.fetch()` returns the same dict shape it does today (`number, title, body, labels, createdAt`). The `body` field now contains the original body, optionally followed by rendered comments. There is no top-level `comments` key.
- **Rationale:** The user's stated model is that comments are extra paragraphs that should have been part of the body in the first place. Downstream consumers (Claude reading `.scratch/issues.json` during `mill-ghissues-to-tasks` triage; `proposal-*.md` files that quote issue bodies verbatim) all want the comments inline at the point where they read the body. Concatenation gives them that for free. A separate `comments` field would force every consumer (today: free-form Claude reads, but in future automated flows too) to remember to look at it.
- **Rejected:** Top-level `comments: list[{author, body, createdAt}]` (proposal's original suggestion). Rejected because it splits the same conceptual "issue text" across two keys and adds a touchpoint every consumer must learn.

### Single-call bulk fetch via `gh issue list --json comments`

- **Decision:** Add `comments` to the existing `--json` field list passed to `gh issue list`. One API call total.
- **Rationale:** Confirmed live against `Knatte18/millhouse` — `gh issue list --json number,title,body,labels,createdAt,comments` works and returns the comments field on every issue. No N+1 fan-out needed.
- **Rejected:** Per-issue `gh issue view <N> --json comments` (N+1 calls — slower, no benefit). Two-phase graphql query (extra complexity for no benefit).

### Trim comment fields to `{author, body, createdAt}` at render time

- **Decision:** When rendering a comment, only the author login, the `createdAt` timestamp, and the comment `body` are used. All other fields gh returns (`id`, `authorAssociation`, `includesCreatedEdit`, `isMinimized`, `minimizedReason`, `reactionGroups`, `url`, `viewerDidAuthor`) are discarded.
- **Rationale:** The full gh comment object is ~10 fields, most of which are noise for a Claude reader. Keeping it minimal aligns with the user's "hold det minimalt" directive and reduces token cost during triage.
- **Rejected:** Pass-through verbatim (matches the existing `labels` pattern, but `comments` carries an order of magnitude more dead fields). Including `url` for traceability (the issue number is already in scope; URL adds no information for the triage flow).

### Author rendered as flat login string

- **Decision:** Author is rendered as a string — the login (e.g. `HenrikNORCE`), not gh's nested `{login: "..."}` object.
- **Rationale:** Login is the only field consumers need. Flat string keeps the rendered output compact.
- **Rejected:** Nested object (matches gh shape but adds nothing).

### Deleted-author handling

- **Decision:** When gh returns `null` for a comment's `author` (deleted account), render as the literal string `[deleted]`.
- **Rationale:** Defensive for a real-but-rare edge case. Avoids `None.login` `AttributeError` if the helper is called on real data with a deleted commenter.

### Markdown rendering format

- **Decision:** Comments are appended after the original body using this template:

  ```
  <original body>

  ---

  **Comment by <author> (<createdAt>):**
  <comment body>

  **Comment by <author> (<createdAt>):**
  <comment body>
  ```

  - The `---` horizontal rule appears once, between the original body and the first comment.
  - Each comment is preceded by a `**Comment by <author> (<createdAt>):**` line and a blank line above it.
  - `<createdAt>` is the raw ISO-8601 string gh returns (e.g. `2026-04-27T07:07:10Z`). No reformatting.
  - There is exactly one blank line between consecutive comments.
- **Rationale:** Reads cleanly when proposal-*.md files quote the issue body verbatim. The horizontal rule visually separates "what the reporter said" from "follow-up context".
- **Rejected:** Bracket-header compact form (denser but harder to skim in proposal docs). Bulleted-list form (loses author/timestamp prominence).

### Comment cap = 10, first-N policy, trailing truncation marker

- **Decision:** If an issue has more than 10 comments, render the first 10 (chronologically earliest, since we sort ascending), then append one trailing line `*[N more comments truncated]*` where N is the count beyond 10.
- **Rationale:** The cap exists as a safety net — realistic issues in this repo have 0–5 comments. First-N is chosen over last-N so chronology in the rendered text always reads top-to-bottom oldest-to-newest.
- **Rejected:** Last-N (recent context first; rejected because it inverts chronology in rendered text). No marker (silent drop is invisible to the reader). Configurable cap (YAGNI — nothing in scope reads a cap config).

### Helper extraction: `_render_body_with_comments(body, comments)`

- **Decision:** The rendering logic lives in a private module-level function `_render_body_with_comments(body: str, comments: list[dict]) -> str` in `_gh_issues.py`. `fetch()` calls it for each issue before returning.
- **Rationale:** Keeps `fetch()` thin (it stays as "shell-out + parse"). The rendering helper is the only non-trivial logic in this change; isolating it makes the test assertion meaningful and lets the function be re-used if a future caller wants to render a single issue's body with comments without going through `fetch()`.
- **Rejected:** Inline the logic in `fetch()` (smaller diff, but couples the two concerns).

## Technical context

**Files in play (all in `plugins/mill/scripts/`):**

- `_gh_issues.py` — only file with code changes. ~125 lines today; grows by ~30 lines for the helper + the comments parameter on the gh CLI call + docstring updates.
- `mill-fetch-issues.py` — unchanged. CLI wrapper that prints the path to the JSON dump.
- `_subprocess_util.py` — provides `run()`. Already used by `_gh_issues.py`. No changes.

**Files in `plugins/mill/skills/`:**

- `mill-ghissues-to-tasks/SKILL.md` — unchanged. The Step 1 `python -c` snippet reads the comments via `_gh_issues.fetch(limit=100)` automatically.

**Test infrastructure:**

- `plugins/mill/unit_tests/test-mill-fetch-issues.py` — patches `mill_fetch_issues._gh_issues.fetch` to return `_FIXTURE_ISSUES` directly, then asserts the JSON dump equals the fixture. Fixture issues today have empty `labels: []` and no comments. To exercise the new behavior end-to-end (CLI through to file), add a comments-bearing fixture issue and assert the rendered body contains the comment text.
- A more focused unit test for `_render_body_with_comments()` itself (table-driven over: empty list, single comment, exactly 10 comments, 11+ comments with truncation marker, deleted author) belongs alongside the fixture update — but in the same `test-mill-fetch-issues.py` file, not a new file. Group the new assertions under a separate "Test: comment rendering" section in the existing `main()`.

**Pattern conventions to follow:**

- `_gh_issues.fetch()` raises `GhError` for any failure mode. Don't introduce a new error class for comment-rendering bugs — they should be impossible (gh is the source of truth for comment shape; a malformed comment dict means gh changed its API and `fetch()` itself would already be broken).
- Module-level docstring lists the public API; private helpers like `_render_body_with_comments` don't go in that list.
- Existing fixture-mock pattern uses `unittest.mock.patch` on the symbol that the script imports. To intercept the gh call inside `_gh_issues.fetch()`, patch `_gh_issues._subprocess_util.run`. The existing test mocks at `mill_fetch_issues._gh_issues.fetch` — it never reaches the subprocess layer. New `_render_body_with_comments` tests can call the helper directly with synthetic comment dicts (no mocking needed).

**No CONSTRAINTS.md** at the hub root.

**Live verification done:**

- `gh issue list --repo Knatte18/millhouse --json number,title,body,labels,createdAt,comments --limit 3 --state all` returned the expected shape on 2026-04-28; comments appear on issues 61–63 with the field set documented above.

## Testing

**TDD candidate:** `_render_body_with_comments(body, comments) -> str` is a pure function (string in, string out, no I/O). All test cases are deterministic. Write the helper test first.

**Test cases for `_render_body_with_comments`** (table-driven, in `test-mill-fetch-issues.py`):

1. Empty comments list → returns `body` unchanged (verify exact equality, including no trailing whitespace added).
2. Single comment → returns body + separator + one rendered block. Assert the separator (`---`) appears exactly once.
3. Three comments, out-of-order `createdAt` → assert rendered order matches ascending `createdAt`, not the input order.
4. Exactly 10 comments → all 10 rendered, no truncation marker.
5. 11 comments → first 10 rendered, trailing line `*[1 more comments truncated]*` present. Assert the 11th comment's body is *not* in the output.
6. 15 comments → first 10 rendered, marker says `*[5 more comments truncated]*`.
7. Comment with `author: None` → rendered author reads `[deleted]`.
8. Comment with empty `body: ""` → rendered block still has the header + an empty body line. (Don't drop empty comments — gh wouldn't have returned them if they didn't exist on GitHub.)

**Test cases for the existing fixture flow** (extend `_FIXTURE_ISSUES`):

9. Add at least one fixture issue whose `body` is `"original"` and that has 2 comments. Assert the JSON written to `.scratch/issues.json` contains that issue with `body` matching a regex like `^original.*Comment by .*` (i.e. comments concatenated). The existing fixture-based test still patches `_gh_issues.fetch`, so the rendering must be applied before the test mock would catch it — therefore for this assertion to be meaningful, **drop the patch on `_gh_issues.fetch` and patch `_gh_issues._subprocess_util.run` instead**, returning a fake gh-CLI stdout. Only one of the existing tests needs this change; the `--out` and `GhError` tests can keep mocking at the `fetch` boundary.

**Run tests with:**

```bash
python plugins/mill/unit_tests/test-mill-fetch-issues.py
```

(or via `python plugins/mill/unit_tests/run-all.py` for the full suite — should pass before and after the change).

**Integration tests:** none. The change does not touch `git`, `claude`, or any flow exercised by `plugins/mill/integration_tests/`.

## Q&A log

- **Q:** Bulk via `gh issue list --json comments`, per-issue `gh issue view`, or two-phase? **A:** Bulk — confirmed it works in one call.
- **Q:** Per-comment field selection — verbatim pass-through, or trim to `{author, body, createdAt}`? **A:** Trim. Hold det minimalt.
- **Q:** Author shape — flat login string, or nested `{login: "..."}` object? **A:** Flat string.
- **Q:** Per-issue cap on rendered comments? **A:** Cap at 10. Realistic load is far below this, but a safety net is wanted.
- **Q:** Should the new data live in a separate `comments` field on the returned dict, or inline in `body`? **A:** Inline in `body` — comments are extra paragraphs that should have been part of the body.
- **Q:** Rendered Markdown format? **A:** Horizontal rule + per-comment `**Comment by <author> (<createdAt>):**` header + body, blank lines between blocks.
- **Q:** Truncation policy when over the cap? **A:** First 10 + trailing `*[N more comments truncated]*` marker. Chronology stays ascending so the rendered text reads oldest-to-newest top-to-bottom.
- **Q:** Tests scope — extend existing fixture, add a dedicated `test-gh-issues.py`, or skip? **A:** Extend existing fixture + add table-driven helper tests in the same file. No new test file.
- **Q:** Doc updates? **A:** Update `_gh_issues.py` docstrings only. No SKILL.md or proposal updates.
- **Q (decided without prompting):** Helper extraction? **A:** Yes — `_render_body_with_comments` as a private module-level function, for testability.
- **Q (decided without prompting):** Deleted-author handling (`author == None` from gh)? **A:** Render as literal `[deleted]`.
- **Q (decided without prompting):** Comment ordering — rely on gh's default, or sort? **A:** Sort by `createdAt` ascending defensively.
