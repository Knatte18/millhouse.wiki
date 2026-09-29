# Tasks

# Layer A

## **#001:** Migrate mill's generic skills to the shared scribe plugin [A]
[scribe-migration](proposal-scribe-migration.md) [ready-to-merge]

Issue #1170, millhouse side: delete mill's generic prose/conversation/code-quality/code-comments/testing/handoff, move the csharp and python plugins' skills into scribe and drop the golang/csharp/python plugins, keep a thin mill-specific layer building on scribe:<skill>, rewrite mill:<skill> references to scribe:<skill>, and make mill-setup check scribe@scribe is installed.

# Done

## **#000:** mill-merge: run the deterministic path as one script
[mill-merge-script](proposal-mill-merge-script.md) [done]

Replace the 591-line mill-merge SKILL.md turn-by-turn path with millpy-merge.py that runs entry checks, PR-state gate, lock, cleanup commit, archive tag, Home.md done, lock release and report in one call, returning JSON; the model is only called for mill-merge-in conflicts, dead-parent confirmation and halts. Adds per-step timing.
