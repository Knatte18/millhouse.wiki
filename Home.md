# Tasks

# Layer A

## **#001:** Prefix session names with repo short name; add MH:orch session [A]
[session-name-short-prefix](proposal-session-name-short-prefix.md) [active]

Session names are machine-global, so worktree sessions <slug>:<phase> can collide across repos. Name them <short_name>:<slug>:<phase> (lower-cased at assembly, config short_name unchanged), add an orch session to the hub tasks (<short_name>:orch), and make sure every repo has an explicit repo.short_name.

# Done

## **#000:** Remove batch review (plan-review.batch / code-review.batch)
[remove-batch-review](proposal-remove-batch-review.md) [done]

Per-batch plan and code review were disabled almost immediately because they were too expensive, and are never used. Remove them permanently from code, config, templates, skills and tests; the holistic reviews stay.
