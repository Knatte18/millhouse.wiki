# Autonomous bug-fix pipeline (mill-autofix) — background

## Why

Mill now has multiple mechanisms for filing bugs to GitHub (mill-self-report, mill-issue, manual `gh issue create` from CC sessions). Backlog grows fast. But the *fixing* still requires manual steps per bug:

1. User reads issue list
2. User triages into wiki tasks (mill-ghissues-to-tasks)
3. User picks a task and runs mill-spawn
4. User runs mill-start (discussion)
5. User runs mill-plan
6. User runs mill-go
7. User runs mill-merge

For **most bugs** the work is mechanical and the fix is obvious from the issue body. Forcing an interactive triage + plan loop is wasteful when the bug is "rename this constant" or "add this missing field". Enhancements still need human judgment, but bugs typically don't.

Goal: a single entrypoint the user invokes in a fresh thread that drains the GitHub bug queue and fixes them autonomously.

## What needs to happen

New skill `mill-autofix` (or similar). Invoked in a new thread with no prior conversation context — must be self-contained.

### Pipeline

1. **Fetch open issues** filtered by `label:bug` via `_gh_issues.fetch(label_filter=["bug"])`. Skip enhancements, skip unlabeled.
2. **Group/triage** — for each bug or cluster of related bugs:
   - Auto-derive slug from title (no user prompt)
   - Auto-write proposal file with verbatim issue body + comments
   - Run `mill-add` with the constructed fields
3. **Per-task autonomous execution** — for each new task in the resulting backlog:
   - `mill-spawn --slug <slug>` (no picker)
   - `mill-start` (autonomous — write discussion.md from issue body without user back-and-forth; the `mill-start` skill needs an `--autonomous` mode that skips clarifying questions)
   - `mill-plan` (autonomous — already designed to run without user input once discussion is committed)
   - `mill-go` (already autonomous)
   - `mill-merge` (already autonomous)
4. **Stop conditions:**
   - Plan-review can't converge after N rounds → leave task in `[active]`, move on, report at end
   - Code-review can't converge after N rounds → same
   - Any unrecoverable error → log to `.scratch/autofix-report.md`, move on

### Output

A summary report at `.scratch/autofix-report.md`:

- Bugs successfully fixed and merged (with PR/commit refs)
- Bugs that got stuck (in which phase) — left as `[active]` for manual continuation
- Bugs that errored unrecoverably

## Dependencies

- **mill-start needs an `--autonomous` mode** — currently mill-start asks the user clarifying questions before producing discussion.md. For mill-autofix it must construct discussion.md straight from the issue body without prompts.
- **Bug-only filter in `_gh_issues.fetch`** — currently fetches all open issues. Add `label_filter` parameter.
- **Conservative grouping** — don't auto-merge bugs that touch different subsystems. Cross-cutting bugs become single tasks; isolated bugs stay separate. Heuristic: same file-path prefix or same module → merge candidate.
- **Lock concurrency** — autofix shouldn't fight other CC sessions. Acquire wiki lock during the triage phase, release between tasks.

## Open questions

1. **How aggressive should grouping be?** Too aggressive → mega-tasks (the "mill-polish was too big" problem). Too conservative → too many small tasks. Maybe default to one task per bug, with a `--group` flag for explicit clustering.
2. **What if a bug fix introduces another bug?** Holistic review should catch it; otherwise the next mill-autofix run picks it up.
3. **Enhancements:** out of scope. But should mill-autofix at least *list* enhancements it skipped, so the user knows the queue size?
4. **Killswitch:** how does the user abort mid-run? Probably write a flag file `.scratch/autofix-stop` that the autofix loop checks between tasks.
5. **Cost:** running mill-go autonomously across N bugs costs real $$. Should mill-autofix have a `--max-bugs N` cap? `--dry-run` mode that shows the plan without executing?

## Related

- Existing skills wired together: `mill-ghissues-to-tasks`, `mill-spawn`, `mill-start`, `mill-plan`, `mill-go`, `mill-merge`
- `_gh_issues.fetch` (already exists, may need filter param)
- Memory: bug backlog is currently growing faster than manual fix throughput
