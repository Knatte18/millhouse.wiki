## Summary

mill-go committer og pusher wiki etter hver state-transisjon (running, reviewing r1, fixing r1, ...) → 40+ wiki-commits per task, uleselig historikk. Forslag (lett): commit lokalt per transisjon, push kun ved batch-completion. Forslag (tungt, fra kommentar på #34): split wiki vs ephemeral storage — wiki for delt task-state, hub/`.scratch/` for review-filer og micro-transisjoner. Bør designes som plan-task.

## Scope

Løsningsvalget avgjør størrelsen.

### Alternativ A: lett fix

Commit lokalt per state-transisjon (krasj-recovery beholdes), push kun ved batch-completion (state=`approved`). Bundler alle batch-commits + review-filer i én push.

### Alternativ B: tungt redesign (fra kommentar)

Split:
- **Wiki repo** — kun delt task-state (`Home.md`, `status.md`, plan-filer, `_Sidebar.md`)
- **Hub repo / dedikert path** — ephemeral session-data (review-filer, drafts, micro-transisjoner)

Designes som plan-task — start med å avgjøre A vs B.

## Original GitHub issues (verbatim)

### Issue #34 — wiki: reduce commit noise — push only at batch-completion, not every state transition

**Labels:** enhancement

## Problem

mill-go commits and pushes the wiki after every state transition: `running`, `reviewing r1`, `fixing r1`, `reviewing r2`, `approved`. A single 9-batch task produces 40+ wiki commits. Review files are written to disk but not committed at all (separate issue). The result: remote wiki history is unreadable, and untracked review files are invisible to other machines.

## Proposed model

- **Commit locally** after every state transition (crash-resilience preserved on disk)
- **Push only at batch-completion** (state=`approved`), bundling all local batch commits + review files into the push

Remote history becomes: one meaningful entry per approved batch. Crash-recovery still works locally; remote is clean.

## Open design question

Local squash before push creates a problem on multi-machine setups: if the remote has already received some of the local commits (e.g. from a prior push on another machine), a squash+force-push will conflict. Options:

1. Never push mid-batch — local commits only until `approved`. Simple, but means mid-batch crash on machine B cannot resume from remote.
2. Push a squashed commit with `--force-with-lease` — safe if only one machine runs at a time (enforced by builder lock), but requires wiki to not have diverged.
3. Separate "checkpoint" command for explicit cross-machine sync — user calls it manually before switching machines. No auto-push until then.

Option 3 (explicit checkpoint) is the safest and most predictable. It pairs well with the builder lock: only one machine runs mill-go at a time, so the checkpoint is always called from the machine that holds the lock.

## Context

- **Source repo:** https://github.com/Knatte18/millhouse.git
- **Branch:** small_enchancements
- **Timestamp:** 2026-04-26T17:51:26Z

#### Comment from Knatte18

## Alternative design: split wiki vs ephemeral storage

The wiki repo's original purpose was cross-branch task visibility â€” all branches see all tasks. But review files, discussion drafts, and status micro-transitions are ephemeral working data that no other branch needs.

**Proposed split:**

- **Wiki repo** â€” shared task state only: `Home.md`, `status.md`, plan files, `_Sidebar.md`. Low volume, clean history, meaningful commits.
- **Hub repo (or dedicated path)** â€” ephemeral session data: review files, discussion files, `.scratch`-equivalents. Lives in the working repo, gitignored or on a per-task branch. No other branches need it.

**Consequence:** `review_file:` pointers in `status.md` would reference a path in the hub repo, not the wiki. Resume logic (`mill-resume`, crash-recovery in mill-go) needs to know where to find review files â€” either a convention (`<hub>/.reviews/<slug>/`) or a configurable path.

**Why this is a deep change:** The current design assumes wiki holds everything task-related. Splitting requires updating every component that reads or writes review files (`mill-review-code.py`, `mill-go`, `mill-resume`, status.md schema). Not a quick fix â€” but worth tracking as the correct long-term direction if wiki commit noise becomes a real pain point.
