# Plan: 3 — par-A — _gh_issues.fetch() inkluderer kommentarer

```yaml
task: 3 — par-A — _gh_issues.fetch() inkluderer kommentarer
slug: gh-issues-comments
approved: false
started: 20260428-122326
parent: main
root: ""
verify: null
```

## Batch Index

```yaml
batches:
  - name: comments-rendering
    file: 01-comments-rendering.md
    depends-on: []
    verify: python plugins/mill/unit_tests/test-mill-fetch-issues.py
```

## Shared Decisions

### Decision: rendering format for comments inside `body`

- **Decision:** Comments are rendered as Markdown text and appended to the issue's `body` string. The rendered block uses this exact format:

  ```
  <original body>

  ---

  **Comment by <author> (<createdAt>):**
  <comment body>

  **Comment by <author> (<createdAt>):**
  <comment body>
  ```

  - The `---` horizontal rule appears exactly once, between the original body and the first rendered comment.
  - One blank line above the rule, one blank line below.
  - Each comment block is preceded by a `**Comment by <author> (<createdAt>):**` header line and followed by the comment body verbatim.
  - Exactly one blank line separates consecutive comment blocks.
  - `<author>` is the comment author's `login` string (e.g. `HenrikNORCE`). When gh returns `author == None`, render the literal string `[deleted]`.
  - `<createdAt>` is the raw ISO-8601 string gh returns (e.g. `2026-04-27T07:07:10Z`); no reformatting.
  - `<comment body>` is the comment's `body` field verbatim, including any internal newlines.
- **Rationale:** Reads cleanly when proposal-*.md files quote the issue body verbatim. Horizontal rule visually separates "what the reporter said" from "follow-up context".
- **Applies to:** all batches.

### Decision: per-issue comment cap

- **Decision:** Cap rendered comments per issue at **10**. If an issue has more than 10 comments, render the first 10 (chronologically earliest, after sorting), then append exactly one trailing line `*[N more comments truncated]*` where `N` is the count beyond 10. The marker line is preceded by exactly one blank line.
- **Rationale:** Realistic load is 0–5 comments per issue; the cap is a safety net. First-N preserves chronological top-to-bottom reading.
- **Applies to:** all batches.

### Decision: comment ordering

- **Decision:** Sort the comments list by `createdAt` ascending before rendering or applying the cap. Do not rely on gh's default order.
- **Rationale:** Defensive against gh changing default ordering. Stable chronological ordering is what the rendering format assumes.
- **Applies to:** all batches.

### Decision: empty-comments behavior

- **Decision:** When the comments list for an issue is empty, return `body` unchanged. No separator, no header, no trailing newline added.
- **Rationale:** Keeps issues without comments byte-identical to the previous behavior.
- **Applies to:** all batches.

### Decision: rendering helper extraction

- **Decision:** The rendering logic lives in a private module-level function `_render_body_with_comments(body: str, comments: list[dict]) -> str` in `plugins/mill/scripts/_gh_issues.py`. `fetch()` calls it once per issue before returning.
- **Rationale:** Keeps `fetch()` thin (shell-out + JSON parse). Isolates the rendering policy behind a pure function that can be unit-tested directly without mocking subprocess.
- **Applies to:** all batches.

### Decision: gh CLI invocation

- **Decision:** `_gh_issues.fetch()` invokes a single `gh issue list --repo <repo> --state open --json number,title,body,labels,createdAt,comments --limit <N>` call. No fan-out, no per-issue `gh issue view`.
- **Rationale:** Verified live during discussion that `gh issue list --json comments` returns the full comments array for every issue in one call.
- **Applies to:** all batches.

### Decision: returned dict shape unchanged

- **Decision:** `_gh_issues.fetch()` returns `list[dict]` where each dict has the same keys as before: `number, title, body, labels, createdAt`. No new top-level `comments` key. The `body` value now contains the original body plus rendered comments per the format above.
- **Rationale:** Comments are conceptually extra paragraphs of the issue; consumers want them inline with the body, not in a separate field they would have to learn about.
- **Applies to:** all batches.

### Decision: no changes outside `_gh_issues.py` and its test

- **Decision:** This plan touches `plugins/mill/scripts/_gh_issues.py` and `plugins/mill/unit_tests/test-mill-fetch-issues.py`. No changes to `mill-fetch-issues.py`, `mill-ghissues-to-tasks/SKILL.md`, or `proposal-gh-issues-comments.md`.
- **Rationale:** Per discussion's Scope.Out — `mill-fetch-issues.py` is shape-agnostic, the SKILL.md prose says "summary of body" which now includes comments naturally, and the proposal is a stub not authoritative once a plan is committed.
- **Applies to:** all batches.

## All Files Touched

- `plugins/mill/scripts/_gh_issues.py`
- `plugins/mill/unit_tests/test-mill-fetch-issues.py`
