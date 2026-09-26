# Tasks

# Layer A

## **#000:** mill-merge: run the deterministic path as one script [A]
[mill-merge-script](proposal-mill-merge-script.md) [ready-to-merge]

Replace the 591-line mill-merge SKILL.md turn-by-turn path with millpy-merge.py that runs entry checks, PR-state gate, lock, cleanup commit, archive tag, Home.md done, lock release and report in one call, returning JSON; the model is only called for mill-merge-in conflicts, dead-parent confirmation and halts. Adds per-step timing.
