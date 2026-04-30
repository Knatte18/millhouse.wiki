## mill-fold-issues skill — background

### Why

The user asks to fold GitHub issues into the wiki backlog after every task merge. Each time, CC re-derives the workflow from scratch: fetch issues, read bodies, decide fold-vs-new-task, edit 3+ files, close issues. A skill would encode the judgment and mechanics once so CC can execute reliably.

### What the skill should do

1. **Fetch**: call `gh issue list --state open --limit 50` (or `_gh_issues.fetch()`).
2. **For each issue** (parallel read of bodies):
   - Classify label: `bug` → look for existing bug tasks to fold into; `enhancement` → look for enhancement tasks or create new.
   - Match issue text to existing task scope (slug + proposal body keywords).
   - Decide: FOLD (into which task) | NEW (new mill-add call) | FIXED-IN-DONE (close with commit ref).
3. **Execute folds**: append `Folded: #N (short description)` to the task's entry in both Home.md and proposal-*.md. Never fold into a task that has `[active]` in Home.md or has a live worktree.
4. **Execute new tasks**: run mill-add with derived slug + title + summary + proposal body.
5. **Close issues**: `gh issue close N --comment "Folded into task X / Tracked as task Y / Fixed in commit SHA."`.
6. **Report**: list what was folded where, what new tasks were created.

### Judgment rules (accumulated from sessions)

- Multiple sightings of the same bug → fold into the existing bug task that already tracks it.
- Issues filed against features of done tasks → close as "fixed in task N (commit SHA)".
- Issues clearly within an existing task's scope (same files, same mechanism) → fold.
- Issues orthogonal to all existing tasks OR large enough to warrant their own proposal → new task.
- Related issues with the same root cause → group into one new task rather than one task per issue.
- Never fold into `[active]` tasks — those are in-flight and folding complicates the implementer's scope.

### Implementation options

**Option A — SKILL.md only**: CC follows a structured prompt, no new Python code. Fastest to ship. Judgment stays in CC's reasoning.

**Option B — Python helper `millpy-fold-issues.py`**: accepts `--dry-run` flag, outputs triage proposal for CC to confirm, then executes. Handles the mechanical edits (Home.md, proposal files) programmatically. CC only does the judgment step.

Option B is recommended for reliability; Option A is a useful first step.

### Dependencies

- `_gh_issues.fetch()` already exists (task 3 shipped this).
- mill-add already exists.
- No blockers.

### Parallel with task 16 (mill-autofix)

mill-autofix is about FIXING bugs autonomously. mill-fold-issues is about TRIAGING and ORGANIZING. They're complementary: fold-issues populates the backlog; autofix drains it.
