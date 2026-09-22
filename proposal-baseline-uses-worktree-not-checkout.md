# compute_baseline: use the task worktree's own pre-edit state -- background

GitHub issue (full writeup, prior art, suggested fix): https://github.com/Knatte18/millhouse/issues/1130

## Why

The premise behind /home/hanf/.claude/plugins/cache/millhouse/mill/2.0.0/scripts/_verify_baseline.py's compute_baseline is wrong: it treats the before-state as "the parent branch", checked out fresh, rather than "this worktree before the first edit", which is what a task worktree already is on disk. Every symptom in the issue (wrong commit via tip-not-merge-base, full-cost cold builds for compiled languages, no cross-run persistence, dedicated cleanup/long-path surface) follows from that one wrong premise.

## What needs to happen

Per the issue's suggested fix: capture the verify commands' results in the task worktree itself, before the first edit -- either at mill-spawn time, or as mill-go's first action ahead of batch 1. This makes the capture incremental (the tree is already built) and the reference correct by construction, and removes the checkout, its cleanup surface, its long-path handling, and its dependency-reuse list entirely.

If a second checkout is kept for some reason mill-start's discussion surfaces, it must at minimum resolve 'git merge-base HEAD <parent>' instead of the parent's tip -- but the issue's own analysis is that removing the checkout is the actual fix, not patching its commit resolution.

## Dependencies / open questions

- Where the in-worktree capture should run: mill-spawn (once, before any task-specific state exists) vs. mill-go's first action (closer to batch 1, but re-run per mill-go invocation unless cached). mill-start's discussion should settle this against how mill-go currently calls compute_baseline (baseline_prepare_cmd, baseline_verify_timeout_minutes in mill-config.yaml) and _implementer_common.py / millpy-implement.py's call sites.
- Whether millpy-cleanup.py's .scratch/verify-baseline-* reaping and the core.longpaths handling in _checkout_parent_branch can be deleted outright once the checkout itself is removed, or need a compatibility window.
