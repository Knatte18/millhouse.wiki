## Review-code quality improvements — background

### #95 — holistic reviewer hardcodes --effort max, no per-call tuning

Holistic review runs with `--effort max` always. On large tasks (e.g. 26-card container-restructure) the holistic prompt bundles the entire task diff — most expensive call mill makes. Combined with `--effort max`, this is first to trip rate-limit. Per-batch reviews on the same window succeeded; holistic failed.

Fix: add `review.code.holistic_effort` to wiki/config.yaml (default `max`). `_reviewer_sonnetmax.run_bulk` already accepts an effort override. Optionally: on `LLMRateLimitError`, auto-retry holistic with effort dropped to `medium`, mark review file frontmatter as degraded.

### #96 — per-batch reviewer doesn't scope reads via start_sha

`mill-go` records `start_sha = git rev-parse HEAD` per batch and stores it in status.md. The per-batch code reviewer does NOT use it — bundles whole-file content for all modified paths. On batches with many cards over mid-sized files, the prompt approaches holistic-review size.

SKILL.md already notes: `start_sha` is "reserved for future per-batch diff scoping — not used by the refactored code reviewer but kept for traceability." The future is now.

Fix: `_review_code.run` reads `start_sha` from status.md (given slug + batch_name), bundles `git diff <start_sha>..HEAD -- <file>` instead of full file content for files where diff < `review.code.diff_scope_threshold` (default 0.25) of file. Full file for new/wholly-rewritten files.

## Fix locations

- `plugins/mill/scripts/_review_code.py` — diff-scoping logic
- `plugins/mill/scripts/_reviewer_sonnetmax.py` — effort override pass-through
- `wiki/config.yaml` — add `review.code.holistic_effort` and `review.code.diff_scope_threshold`
