# Review: mill v2 housekeeping: fix, cleanup, and convenience — 03-spawn-core

```yaml
verdict: APPROVE
reviewer_model: sonnetmax
reviewed_file: 03-spawn-core
date: 2026-04-26
```

## Findings

### [NIT] `BacklogEmpty` class absent from Card 8 formal Requirements
**Step:** Card 8 Requirements list (10 items)
**Issue:** `BacklogEmpty(Exception)` appears only in the test spec (Req 10) and Card 9's `except _spawn_core.BacklogEmpty` — never as a requirement to *define* in Card 8.
**Fix:** Add "Define public `BacklogEmpty(Exception)` in `_spawn_core.py`" as an explicit requirement item (between Req 1 and Req 2).

### [NIT] `_junction.remove` existence at line 134 unverifiable
**Step:** Card 8 Req 9
**Issue:** Batch asserts `_junction.remove` exists at `_junction.py:134` and directs implementer to skip tests; `_junction.py` was not provided.
**Fix:** If the function does not exist, Req 9's "no addition needed / skip tests" guidance is wrong — implementer should be told to add and test it then. Low risk since a missing function produces an immediate ImportError.

### [NIT] Empty-backlog message silently redirects stdout → stderr
**Step:** Card 9 Req 1b
**Issue:** Current `mill-spawn.py` prints the "No pickable tasks" message to stdout; the replacement uses `file=sys.stderr`. Callers piping stdout are affected; change is undocumented.
**Fix:** Note the intentional behavior change in Req 1b ("intentional improvement: move to stderr") so the change is explicit rather than implied.

## Verdict

APPROVE — no BLOCKINGs; three minor spec-completeness NITs, all self-correcting during implementation.