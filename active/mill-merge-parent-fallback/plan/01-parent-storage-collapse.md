# Batch: parent-storage-collapse

```yaml
task: "(bug 1) Worktree context-fixes: parent.txt fallback + path resolution"
batch: parent-storage-collapse
cards: 4
verify: python plugins/mill/unit_tests/test-mill-worktree.py && python plugins/mill/unit_tests/test-cleanup.py
depends-on: []
```

## Batch Scope

Drop `.millhouse/parent.txt` from the codebase. The file was written by `mill-worktree create` only and was never read by any consumer (the original GitHub-issue ask was to add a reader; we're going the other direction and removing the writer instead). The batch also closes the loop on the two consumer scripts that the file was supposedly there for: `mill-merge`'s SKILL gets an early-halt path for unclaimed worktrees (because there's nothing left to fall back to), and `mill-cleanup`'s orphan-worktree report message gets a hint pointing the user at `mill-worktree remove`.

This batch is purely about removing dead writes and tightening operator-facing prose. No new helpers, no signature changes. It does not depend on the status-md-self-describing batch and could equivalently run after it.

## Cards

### Card 1: Drop parent.txt write from mill-worktree

- **Reads:**
  - `plugins/mill/scripts/mill-worktree.py`
  - `plugins/mill/scripts/_spawn_core.py`
- **Modifies:**
  - `plugins/mill/scripts/mill-worktree.py`
- **Creates:** none
- **Requirements:** Remove the parent-branch capture and the trailing `parent.txt` write block in `_cmd_create`. Specifically: delete the `parent_branch = _spawn_core.capture_parent_branch(git_root)` line and the three-line block at the end of the function that writes `parent.txt`. Also strip the docstring's references — drop the multi-line `# TODO(mill-merge,mill-cleanup)` comment block at the top of the module, drop the entire `# Parent-branch tracking` section (heading plus its 4-line body) from the module docstring, drop step "3. Capture hub's current HEAD branch (for parent.txt)." AND step "9. Write `.millhouse/parent.txt`." from the numbered list inside `_cmd_create`'s docstring (renumber the remaining steps so the list stays 1..N consecutive). The remaining function body (worktree create, copy `.millhouse/`, recreate junctions, write `.vscode/settings.json`) is unchanged. Drop the bare `import _spawn_core` line at the top of the module — after removing the `_spawn_core.capture_parent_branch(...)` call, the bare import has no remaining users; the existing `from _spawn_core import WORKTREE_COLOR_NAME_TO_HEX, pick_worktree_color` line covers everything else mill-worktree references from that module.
- **Commit:** `refactor(mill-worktree): drop parent.txt write — parent now lives only in status.md`

### Card 2: Drop parent.txt assertion from test-mill-worktree

- **Reads:**
  - `plugins/mill/unit_tests/test-mill-worktree.py`
- **Modifies:**
  - `plugins/mill/unit_tests/test-mill-worktree.py`
- **Creates:** none
- **Requirements:** Remove the parent.txt verification block (the `parent_txt = ...`, `if rc == 0 and not parent_txt.exists(): ...`, content read, content equality check, and the matching `PASS:` line). Strip the trailing `# Test: create subcommand calls git worktree add and writes parent.txt` comment fragment that mentions parent.txt. Also clean up the now-dead `capture_parent_branch` mock plumbing inside the `capture_run` helper: drop the `# Delegate real git calls (rev-parse HEAD for capture_parent_branch)` comment, drop the `original_run = _subprocess_util.run` assignment, and drop the unreachable fallback `return original_run(argv, **kwargs)` at the end of `capture_run` — after Card 1 removes `capture_parent_branch`, the fallback path is never taken and the assignment becomes unused. The other assertions in the create test (worktree directory exists, branch is checked out, `.vscode/settings.json` written) stay untouched.
- **Commit:** `test(mill-worktree): drop parent.txt assertion — file no longer written`

### Card 3: Update mill-cleanup orphan-worktree message + assertion

- **Reads:**
  - `plugins/mill/scripts/mill-cleanup.py`
  - `plugins/mill/unit_tests/test-cleanup.py`
- **Modifies:**
  - `plugins/mill/scripts/mill-cleanup.py`
  - `plugins/mill/unit_tests/test-cleanup.py`
- **Creates:** none
- **Requirements:** In `mill-cleanup.py`, update the orphan-worktree branch (the `to_report.append(...)` call inside the `for w in worktrees:` loop in `build_plan`) so the appended message mentions `mill-worktree remove <path>` as the cleanup avenue. The exact string format: `f"orphan worktree: {w['path']} (no matching active/<slug>/ dir; run 'mill-worktree remove {w['path']}' to clean up)"`. In `test-cleanup.py`'s "orphan worktree" test case, add an assertion that the produced message contains `mill-worktree remove` so the new hint stays in place under future edits. Other orphan tests (orphan Home.md marker, orphan active dir) are unchanged — only the worktree-orphan branch gets the hint.
- **Commit:** `feat(mill-cleanup): orphan-worktree report mentions mill-worktree remove`

### Card 4: mill-merge SKILL — early halt for unclaimed worktrees

- **Reads:**
  - `plugins/mill/skills/mill-merge/SKILL.md`
  - `plugins/mill/scripts/_active.py`
- **Modifies:**
  - `plugins/mill/skills/mill-merge/SKILL.md`
- **Creates:** none
- **Requirements:** In Step 1 of the entry section (the paragraph beginning "Resolve mode + load config."), replace the current `_active.ActiveError → mode='worktree'` branch with an early halt. Today the prose reads "On `_active.ActiveError` (no marker / malformed), set `active_data = None` and `mode = 'worktree'` (legacy behaviour)." It becomes: on `_active.ActiveError`, halt immediately with the message *"This worktree has no wiki claim — `mill-merge` needs `status.md` to know the parent branch. Run `mill-claim` to convert this worktree to a tracked task, or merge manually."* The follow-up halt at the end of Step 1 that currently handles `active_data is None` from the main worktree (the `When `active_data is None` → halt with: "No active in-place task found …"` bullet) is removed entirely — it is unreachable after the early halt. Importantly, the `mode='worktree'` label and its associated paths (Step 10's "Worktree mode" subsection, the stale-worktree edge in Step 1) **remain** in place — they are the correct labels for **claimed**-task worktrees that aren't in-place, and only the unclaimed-worktree branch is being removed. After the change, every reachable mill-merge invocation has `active_data` set: it is either `mode='inplace'` or `mode='worktree'` (claimed). No code script changes are needed (this is a SKILL.md edit only); the operator-facing flow is what shifts.
- **Commit:** `docs(mill-merge): halt early when worktree has no wiki claim`

## Batch Tests

The batch's `verify:` runs `test-mill-worktree.py` (covers Card 1 + 2: the create test now passes without the parent.txt assertion) and `test-cleanup.py` (covers Card 3: the orphan-worktree assertion now requires the new hint). Card 4 is a SKILL.md prose change with no executable surface; it is reviewable on its own and has no test coverage by design — the skill is not loaded by Python tests.
