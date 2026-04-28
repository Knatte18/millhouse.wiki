# Batch: need-context-resume-fallback

```yaml
task: 7 — par-B — Bug-rydding i review-subsystem
batch: need-context-resume-fallback
cards: 4
verify: python plugins/mill/unit_tests/run-all.py
depends-on: [manifest-and-bulk-expansion]
```

## Batch Scope

Add the resume-based NEED_CONTEXT fallback to every reviewer call site that produces findings. On a first-pass `NEED_CONTEXT` verdict, the backend parses the `## Missing context` section out of the review text, resolves the listed paths against `project_root` / `wiki_root` via `resolve_existing_paths` (defined in batch 04 Card 15 and available in `_review_common` by the time this batch runs), and re-fires the SAME reviewer module with `resume=True, session_id=<from prior call>`. The retry message is a SHORT follow-up that contains ONLY the `## Re-attached files (you said these were missing)` block plus a one-line instruction — NOT the full original `prompt_text`. The warm session already holds the original prompt server-side; re-sending the bulk would double the token cost and defeat the point of resume. If the second pass still returns NEED_CONTEXT, the verdict propagates to the caller (mill-go's existing skill-side branch handles a third pass with `--extra-file`). Two attempts max per call site.

This batch consumes the reviewer-interface change from batch 03 (session_id capture, `resume=True` support) and the manifest + `resolve_existing_paths` helper from batch 04 (pre-prevention layer). It is the safety net for residual hallucinations after prevention.

Discussion review is NOT changed — discussion has no refs path and no NEED_CONTEXT semantics in practice.

## Cards

### Card 20: add `parse_missing_context` and `build_reattached_section` helpers

- **Reads:**
  - `plugins/mill/scripts/_review_common.py`
  - `plugins/mill/templates/review-plan-batch.md`
- **Modifies:**
  - `plugins/mill/scripts/_review_common.py`
- **Creates:** none
- **Requirements:** Add two helpers to `_review_common.py`.

  Helper A — `parse_missing_context(review_text: str) -> list[str]`:

  ```python
  def parse_missing_context(review_text: str) -> list[str]:
      """Extract path strings from a `## Missing context` section.

      The reviewer's NEED_CONTEXT output uses the convention:

          ## Missing context

          - `path/a` — reason text
          - `path/b` — reason text

      Returns the list of raw path tokens (NOT resolved Paths). Empty
      list if the heading is absent or no bullet matches the expected
      shape. Multi-line bullets are not supported — paths must appear
      backtick-wrapped on their own bullet line.
      """
  ```

  Implementation:
  - Find `## Missing context` heading (case-sensitive, line-start match).
  - From the next line until the next `## ` heading or EOF, scan bullet lines matching `^\s*-\s+\`([^\`]+)\``.
  - Return the captured paths in order. Filter case-insensitive `none` token defensively.

  Helper B — `build_reattached_section(file_paths: list[Path]) -> str`:

  ```python
  def build_reattached_section(file_paths: list[Path]) -> str:
      """Return a `## Re-attached files (you said these were missing)` block
      with the listed files inlined via bulk_files.

      Used by the NEED_CONTEXT resume retry: the missing-context paths
      from the prior round are re-attached at the top of the new prompt
      so the reviewer cannot claim absence again without contradicting
      itself. The section is appended to the existing artefact section.
      """
  ```

  Implementation:
  - Empty input → return `""` (no section emitted).
  - Non-empty: header `## Re-attached files (you said these were missing)`, blank line, then `bulk_files(file_paths)` output. No trailing newline.

  Both helpers go in `_review_common.py` after `build_manifest_section`. Update the module's public-API docstring.
- **Commit:** `feat(review-common): parse_missing_context + build_reattached_section helpers`

### Card 21: NEED_CONTEXT resume fallback in `_review_code.run`

- **Reads:**
  - `plugins/mill/scripts/_review_common.py`
  - `plugins/mill/scripts/_review_code.py`
- **Modifies:**
  - `plugins/mill/scripts/_review_code.py`
- **Creates:** none
- **Requirements:** Wrap the reviewer invocation block in `_review_code.run` with the resume-fallback retry. Currently `_review_code.run` (around lines 209–215):

  ```python
  try:
      raw, session_id = reviewer.run(prompt_text)
  except LLMError as exc:
      raise ReviewError(f"Code reviewer failed: {exc}") from exc
  verdict = parse_verdict(raw)
  ```

  Change to:

  ```python
  try:
      raw, session_id = reviewer.run(prompt_text)
  except LLMError as exc:
      raise ReviewError(f"Code reviewer failed: {exc}") from exc
  verdict = parse_verdict(raw)

  if verdict == "NEED_CONTEXT":
      missing_raw = parse_missing_context(raw)
      missing_paths = resolve_existing_paths(
          missing_raw, project_root, root, wiki_root=wiki_root
      )
      if missing_paths:
          retry_prompt = (
              build_reattached_section(missing_paths)
              + "\n\n"
              + "Please continue your review using the re-attached files above. "
              + "The original prompt is already in your session context."
          )
          print(
              f"[_review_code] NEED_CONTEXT round-1; retrying with resume "
              f"({len(missing_paths)} re-attached file(s)) session={(session_id or '?')[:8]}",
              file=sys.stderr,
          )
          try:
              raw, session_id = reviewer.run(
                  retry_prompt, session_id=session_id, resume=True
              )
          except LLMError as exc:
              raise ReviewError(f"Code reviewer failed on resume: {exc}") from exc
          verdict = parse_verdict(raw)
          # Second NEED_CONTEXT propagates to caller untouched.
  ```

  Notes:
  - The retry happens AT MOST ONCE. A second NEED_CONTEXT returns to the caller; mill-go's skill-side branch handles fresh re-fire.
  - If `parse_missing_context` returns an empty list (reviewer emitted NEED_CONTEXT but the section is missing or malformed), there's nothing to re-attach. Skip the retry and propagate verdict — that's a reviewer bug, not a recovery target.
  - If `resolve_existing_paths` returns empty (every claimed-missing path is missing on disk too), skip the retry — those paths weren't bulkable anyway, the orchestrator must add them via `--extra-file`.
  - Use `session_id` from the captured tuple. The retry `reviewer.run(retry_prompt, session_id=session_id, resume=True)` reuses the warm session.
  - **The retry message MUST NOT re-include the original `prompt_text`.** With `resume=True`, the warm session already holds the original conversation server-side; re-sending the bulk doubles token cost and erases the speed benefit of warm-session resume. The retry message contains ONLY the `## Re-attached files` block plus the one-line continuation instruction shown above.
  - Add `parse_missing_context`, `build_reattached_section`, `resolve_existing_paths` to the imports from `_review_common`. (`resolve_existing_paths` was added to `_review_common` in batch 04 Card 15 and is available by the time this batch runs.)
  - The eventual `path = write_review_file(...)` call uses `raw` from whichever attempt ran last (first or retry). The retry's text overwrites — only the final review is persisted on disk. The first-pass review text is discarded; this matches the NEED_CONTEXT-as-non-terminal-state semantics.
  - The reviews[] entry's `session_id` is set to the post-retry value (so a third pass via mill-go can resume the same session if desired).
- **Commit:** `feat(review-code): NEED_CONTEXT resume fallback (1 retry, warm session)`

### Card 22: NEED_CONTEXT resume fallback in `_review_plan._review_one_batch` and holistic block

- **Reads:**
  - `plugins/mill/scripts/_review_common.py`
  - `plugins/mill/scripts/_review_plan.py`
  - `plugins/mill/scripts/_review_code.py`
- **Modifies:**
  - `plugins/mill/scripts/_review_plan.py`
- **Creates:** none
- **Requirements:** Mirror Card 21's logic in two places inside `_review_plan.py`.

  Part A — `_review_one_batch` (around the `raw, session_id = batch_reviewer.run(prompt_text)` call from batch 03):

  After `verdict = parse_verdict(raw)`, add the same retry block. The arguments differ:
  - `caller_label` for `_review_plan` is `"_review_plan"` but `parse_missing_context` doesn't need one.
  - `resolve_existing_paths(missing_raw, project_root, root, wiki_root=wiki_root)` — same args.
  - The retry prompt is `build_reattached_section(missing_paths) + "\n\n" + "Please continue your review using the re-attached files above. The original prompt is already in your session context."` — NOT the full `prompt_text` (warm session already holds it; re-sending wastes tokens).
  - Stderr log line: `f"[_review_plan] batch {batch_path.stem} NEED_CONTEXT round-1; retrying with resume ({len(missing_paths)} re-attached file(s)) session={(session_id or '?')[:8]}"`.
  - On LLMError during retry: convert to a per-scope ERROR entry. The dict shape MUST match the existing first-pass ERROR shape in `_review_one_batch` (which carries `{"scope", "verdict", "file", "error", "session_id"}` after batch 03 added the session_id field). The retry-path ERROR uses the same fields:
    ```python
    return {
        "scope": batch_path.stem,
        "verdict": "ERROR",
        "file": None,
        "error": f"resume retry failed: {exc}",
        "session_id": None,
    }
    ```
    Do NOT add a `round` field unless batch 01's Card 2 already mandates one across both first-pass and retry paths (it does — the per-batch `"round"` key is included in the success dict; mirror it consistently in both ERROR forms or in neither). Verify by reading the post-batch-01 success-case dict in `_review_one_batch` and matching its key set exactly.
  - The function signature must already have access to `wiki_root` and `creates_union` (from batch 02 Card 8 step 3); verify the closure / parameter list.

  Part B — holistic block in `run()` (the analogous reviewer call from batch 03):

  Same retry block, but:
  - Uses `holistic_reviewer.run` for the first call and the retry.
  - `wiki_root`, `project_root`, `root` are in scope already.
  - The `resolve_existing_paths` call uses the same args as Part A.
  - The retry message form matches Part A's (re-attached block + one-line continuation; NOT the full `prompt_text`).
  - Stderr log line: `f"[_review_plan] holistic NEED_CONTEXT round-1; retrying with resume ({len(missing_paths)} re-attached file(s)) session={(session_id or '?')[:8]}"`.
  - On LLMError during retry: append an ERROR entry to `reviews` matching the existing first-pass LLMError dict shape (same key set as the first-pass ERROR added in batch 03). Use `error=f"resume retry failed: {exc}"`. Do NOT add fields not present in the first-pass shape.

  Notes:
  - Discussion review is NOT changed — its call site in `_review_discussion.py` does not get a retry.
  - The `parse_verdict` call after the retry uses `raw` from the retry (not the first call). Same for `session_id` and the dict-entry's `"session_id"` field.
  - Both call sites use the same one-retry-then-propagate semantics.
- **Commit:** `feat(review-plan): NEED_CONTEXT resume fallback in per-batch + holistic`

### Card 23: unit test the new helpers; smoke-test the retry with a stub-style fixture

- **Reads:**
  - `plugins/mill/scripts/_review_common.py`
  - `plugins/mill/unit_tests/test-review-common.py`
- **Modifies:**
  - `plugins/mill/unit_tests/test-review-common.py`
- **Creates:** none
- **Requirements:** Tests for `parse_missing_context` and `build_reattached_section` in `test-review-common.py`. Update the import block to include both.

  `parse_missing_context` tests:
  - No `## Missing context` heading → `[]`.
  - One path bullet `- \`a/b.py\` — reason` → `["a/b.py"]`.
  - Two path bullets across two lines → list of both in order.
  - Empty section (heading present, no bullets) → `[]`.
  - Section terminated by next `## Verdict` heading → only paths between headings are captured.
  - Bullet without backticks (just `- a/b.py — reason`) → not captured (current behaviour matches the convention in the prompt template).
  - Bullet with `\`none\`` token → filtered (case-insensitive).
  - Bullet with `\`None\`` token → filtered.

  `build_reattached_section` tests:
  - Empty input → returns `""`.
  - One path → output contains the heading `## Re-attached files (you said these were missing)`, a blank line, and the file's `--- FILE: <path> ---` delimiter from `bulk_files`.
  - Two paths → output has both delimiters in order.
  - File-content correctness: `bulk_files` is the existing helper, so just assert the heading + that `bulk_files` was invoked (verify by checking the path string appears in the output).

  Each assertion: `print("PASS: ...")`.

  Do NOT add an in-process retry test here — that belongs in batch 06's stub-driven flow tests where the full `_review_code.run` / `_review_plan.run` paths are exercised end-to-end.
- **Commit:** `test(review-common): parse_missing_context + build_reattached_section`

## Batch Tests

`verify: python plugins/mill/unit_tests/run-all.py` covers the new helpers via Card 23's tests. The retry logic itself is exercised end-to-end in batch 06's stub-driven flow tests.

After this batch:
- Every reviewer call site that produces findings retries once on `NEED_CONTEXT` with the warm session and re-attached files.
- The retry uses the same reviewer module — no auto-promote to a different model.
- A second `NEED_CONTEXT` returns the verdict to the caller; mill-go's skill-side branch handles the third pass with `--extra-file`.
- Discussion review is exempt.
