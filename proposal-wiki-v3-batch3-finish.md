# Finish wiki-v3-adoption batch 3 — background

## Why

The `wiki-v3-adoption` task got batches 1 and 2 to green and committed 31 commits' worth of batch 3, but did not complete batch 3. The implementer's `claude -p` headless print sessions kept hitting context limits part-way through (see issue [#371](https://github.com/Knatte18/millhouse/issues/371)). Four sequential dispatches landed 9 + 5 + 3 + 4 cards before the fourth timed out at 1800 s with WIP in the worktree.

Branch `hanf/wiki-v3-adoption` is the basis for this follow-up — **do not start from `main`**. All 31 batch-3 commits are real and reviewable; reusing them avoids redoing work that was already approved per-card by the implementer's own gate. Full status of every card (done / partial / not done) is enumerated in `_mill/handoff.md` on that branch.

## What needs to happen

This task picks up where `wiki-v3-adoption` left off. The remaining work, grouped:

**1. Shipping-code port — finish.** Four cards from the original plan:

- **Card 25** — port `millpy-spawn.py`: drop `import _tasks_md` and `import _wiki`, drop the `wiki_cfg = resolve_wiki_path(repo_root) / "config.yaml"` branch, replace `_wiki.sync_pull(...)` + `_tasks_md.parse(home_text)` with `wiki.list_tasks_brief(wiki_path)`, propagate `_spawn_core` dict-shape change to all consumers.
- **Card 26 — finish** — `_spawn_core.py` port: the WIP committed in `a1f7aac` (Task→dict helper at `pick_task_single`) is partial. Remaining: the `wiki.merge_tasks(...)` atomic op in `multi_select_groom_then_claim`, replacing `wiki_lock` + read-modify-write windows, `_tasks_md.claim` → `wiki.set_phase`, `_tasks_md.parse(new_text)` → `wiki.get_task`, the `claim_in_wiki` flat sequence, and the full grep-end-to-end conversion of `t.<attr>` to `t["<attr>"]` across every iteration variable in the file. Drop the `[s]` (spawn-ready) phase fast-paths.
- **Card 28** — port small CLIs: `millpy-inspect.py`, `millpy-status.py`, `millpy-terminal.py`, `millpy-vscode.py` (each is one `import` and one `_tasks_md.parse(...)` call to replace with `wiki.list_tasks_brief(wiki_path)`); plus the `millpy-wikipush.py` sliver (remove `import _wiki`, unwrap the `wiki_lock(...) as lock_handle` context manager, drop `LockBusy` except — push logic stays direct).
- **Card 29** — docstring/error-text refresh: `_paths.py` lines 125 / 140 / 407 (drop `_wiki.write_commit_push` mentions in error messages), `_junction.py:239` (docstring), `_worktree.py:207` (docstring). Surface-only; no behaviour change.

**2. Test sweep.** Three cards across ~25 test files:

- **Card 36** — pass 1: delete every `import _wiki` / `import _tasks_md` / `import _sidebar` in unit/integration tests; replace direct calls (`_tasks_md.parse`, `_tasks_md.set_phase`, `_wiki.write_commit_push`, `_wiki.sync_pull`, `_sidebar.regenerate`, `wiki_lock` context) with their V3 equivalents.
- **Card 37** — pass 2: retarget `mock.patch("...")` strings from V2-module paths to V3 (`mill_<cli>.wiki.<fn>`); delete `mock.patch("mill_<cli>._sidebar.regenerate")` patches outright (daemon handles sidebar).
- **Card 38** — pass 3: replace `_tasks_md.Task(slug=..., ...)` fixture builders with `dict` literals carrying the same keys plus `id` and `has_proposal`; delete tests that exercised now-removed semantics (LockBusy, OP_READ round-trip, wiki/config.yaml fallback); re-route text-Home.md fixtures through `wiki._client.upsert_tasks_batch`.

The full per-file enumerations for cards 36/37/38 are in the original `_mill/plan/03-v2-deletion-and-port.md` on the parent branch — the new planner should consult that as authoritative for which files each card touches.

**3. Daemon-startup investigation (conditional).** After the prerequisite (`wiki-v3-verify-isolation`) lands, rerun verify. If `test-millpy-claim.py` (and friends) still report "daemon did not start within timeout", the issue is a real V3 bug — root-cause it as a separate card before doing more test fixture work. If verify-isolation alone makes the cluster pass, no further action needed.

## Suggested batch shape for mill-plan

This task is the kind of work that pushed the planner over its context limit in `wiki-v3-adoption`. The planner should prefer **smaller batches** here. A defensible split:

- **Batch A — daemon-bug investigation (conditional).** Empty if verify-isolation resolves it; otherwise 3–5 cards rooting out the V3-daemon timeout issue. ~0–5 cards.
- **Batch B — shipping-code port finish.** Cards 25, 26-finish, 28, 29. ~6 cards.
- **Batch C — test sweep pass 1+2.** Cards 36/37 across ~25 files. The implementer should `git -c diff.colorMoved=plain` per file and commit per file to keep cards small. ~10–15 cards.
- **Batch D — test sweep pass 3 + final green-verify.** Card 38 + a smoke run. ~8–12 cards.

This is a recommendation; the planner owns the final batching. The **non-negotiable**: no single batch should plan more than ~12–15 cards (see issue [#371](https://github.com/Knatte18/millhouse/issues/371) for the rationale on implementer context budgets).

## Dependencies / open questions

- **Hard prerequisite**: `wiki-v3-verify-isolation` must land first. Without it, tests fail for environmental reasons that mask the real work.
- **Branch base**: this task must be spawned **from** `hanf/wiki-v3-adoption` (the branch on this repo), not from `main`. Discuss with mill-spawn how to express that — typical mill-spawn flow assumes parent = `main`. If branching off a non-main parent is awkward, an alternative is to merge `hanf/wiki-v3-adoption` into `main` first as a *partial* PR labeled "WIP — batch 3 incomplete, see follow-up"; but that is the worse option (lands broken state on main).
- **Plan-fix budget**: the planner produced a workable plan for `wiki-v3-adoption` in 5 rounds. The same budget should be sufficient here; if not, increase rather than ship a half-formed plan.

## Related

- `wts/wiki-v3-adoption/_mill/handoff.md` — full diagnostic of where the prior task stopped.
- Issue [#371 — planner produces oversized batches](https://github.com/Knatte18/millhouse/issues/371).
- Sibling task `wiki-v3-verify-isolation` — prerequisite.
- `wts/wiki-v3-adoption/_mill/plan/03-v2-deletion-and-port.md` — authoritative source for per-file scope of cards 25–38.
