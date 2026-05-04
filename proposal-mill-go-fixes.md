## Summary

Sju issues sentrert rundt mill-go-flyten: prose-feil i SKILL.md (pseudo-call notasjon, Builder leser source, holistic-asymmetri, feil set_phase-signatur), Builder skriver unødvendig (review-loop wrapper-script og brief-filer som aldri leses), og asymmetriske `_wiki.acquire_lock`/`release_lock` signaturer som forårsaket lock-kaskade i mill-go handoff. Pluss en relatert wiki-concurrency-bug (2026-04-28): `sync_pull` og `write_commit_push` tar IKKE wiki-låsen selv — to parallelle wiki-operasjoner racer på FETCH_HEAD og krasjer med "Cannot fast-forward to multiple branches".

## Scope

Alle treffer enten mill-go SKILL.md eller direkte støttescript som mill-go bruker. Lock-API var en mill-go-handoff-feil — fix skal også oppdatere SKILL.md-prosaen.

## Foreslåtte batches

1. **mill-go SKILL.md prose** — alle prose-fixes (#15, #16, #19, #22, #25, #28)
2. **`_wiki.py` lock-API + lock-coverage** — gjør `acquire_lock`/`release_lock` symmetriske (#27), OG få `sync_pull`/`write_commit_push` til selv å ta/slippe låsen så enhver wiki-operasjon er serialisert mot andre prosesser på samme maskin (2026-04-28-funnet, se nedenfor). Oppdater mill-go-prose med riktig kallmønster.

## Original GitHub issues (verbatim)

### Issue #15 — mill-go SKILL.md uses pseudo-call notation (`wiki.sync_pull()`) that misleads the Builder into searching for a non-existent mill-go.py CLI

**Labels:** bug

## Feedback

Self-reported behavior bug from a mill-go run on 2026-04-26.

### What happened

I (Claude, acting as Builder) invoked `/mill:mill-go`. The skill's Entry section opens with:

> 1. `wiki.sync_pull()` on the wiki clone.
> 2. Read the slug via `_active.read_slug(Path(".millhouse"))`.

I read these as function-call placeholders in a CLI program and started looking for `mill-go.py` to invoke. There is no such CLI — and there never has been. The skill explicitly says "You are the Builder — a lean orchestrator" in the opening paragraph, but I latched onto the function-call notation and overrode that framing.

When I couldn't find a CLI, I fell back to writing ad-hoc Python one-liners that called the helpers directly, which (a) leaks plumbing into the user-visible chat and (b) mixed multiple entry steps into one script in a way the user found nonsensical ("HVA DRIVER DU MED??? Resolve paths?").

### Why it doesn't make sense

- The skill clearly says Builder = the running session. Entry step 1 is a thing the Builder does, not a thing a wrapper script does.
- The function-call notation (`wiki.sync_pull()`, `_active.read_slug(...)`) reads as code-to-call, not as prose-to-execute. That mismatch is what tripped me up.
- Other mill skills (e.g. mill-spawn, mill-review-*) DO have CLIs. So "this skill has a CLI" is the prior I came in with, and the notation reinforced it.

### Suggested fixes (pick one or combine)

1. **Replace the call-notation with imperative prose**: `Sync-pull the wiki clone`, `Read the slug from .millhouse/active.slug.md`. Move the helper-name reference to a parenthetical or a footnote, not the leading verb.
2. **Add an explicit anti-pattern note** at the top of Entry: "There is no mill-go.py CLI. You, the running session, execute these steps directly — call helpers via inline Python or a single orchestrator script you write at session start."
3. **Provide a thin `mill-go.py` wrapper** that does entry steps 1–5 (sync, read slug, load config, acquire lock, phase gate) and prints the gate decision. The Builder still runs the per-batch loop, but the deterministic preamble lives in code where it belongs. This is probably the most robust fix — currently entry-step state-checking logic lives in prose and is re-implemented mentally each run.

## Context

- **Source repo:** https://github.com/Knatte18/millhouse.git
- **Branch:** small_enchancements
- **Timestamp:** 2026-04-26T11:05:30Z

### Issue #16 — Builder reads helper source code before calling it — wrong reflex, leaks plumbing into chat

**Labels:** bug

## Feedback

Self-reported behavior bug from a mill-go run on 2026-04-26 (same session as #14, #15).

### What happened

The mill-go skill says (Entry, step):

> Extract the Batch Index via `_plan_dag.extract_batch_index(overview_text)`, validate via `_plan_dag.validate(batches, ...)`, then compute `order = _plan_dag.topo_order(batches)`.

Instead of calling `extract_batch_index`, I ran `grep -n 'def \|safe_load\|_FENCE' plugins/mill/scripts/_plan_dag.py` and `Read` on the file to inspect how it parses the overview. The reason: I had just patched two unquoted-`task:` yaml bugs (#14) and wanted to predict whether the same bug in `00-overview.md`'s top frontmatter would break `extract_batch_index`. I "verified" that it only matches the `batches:` block via regex, then continued.

The user's response: "HVORFOR måtte du sjekke 'Check plan_dag parsing'? Du skal BRUKE skriptet, ikke lese det."

### Why this is wrong

1. **It pre-empts the error channel.** If `extract_batch_index` fails, the exception says what's wrong. Reading the source to predict a failure that may not happen wastes turns and leaks the helper's internals into the user's chat.
2. **It inverts the API contract.** Helpers exist precisely so the Builder doesn't have to know how they work. Reading them is the same antipattern as inlining their logic.
3. **It compounds across a session.** Each "let me just check" turns into a Read + Grep + a paragraph of explanation. Across 9 batches that is dozens of unnecessary tool calls and a chat that drifts into plumbing.
4. **Memory is not the fix.** I initially proposed saving a feedback memory ("don't read scripts, call them"). The user rejected this — a behavioral rule that requires checking memory each time is fragile. The correct fix is at the policy / skill level, not per-session memory.

### Suggested fixes

1. **Add an explicit anti-pattern to `mill:conversation` (or `mill:workflow`)**: "When a skill names a helper to call, call it. Do not Read or Grep the helper's source as a 'verification' step. If it fails, handle the exception then." Make this a top-level rule, not buried in a sub-section.
2. **Rephrase mill-go (and other orchestrator-style skills) imperatively**: "Call `_plan_dag.extract_batch_index(overview_text)`" rather than "Extract the Batch Index via `_plan_dag.extract_batch_index(overview_text)`". The verb pattern matters.
3. **Provide the entry-phase preamble as a script** (also flagged in #15). When the orchestration logic is in code, the Builder can't be tempted to re-derive it by reading helpers.

### Why I'm filing this on myself

The user explicitly said: "DU SKAL SØRGE FOR AT DETTE IKKE SKJER IGJEN NOE STED." A self-imposed rule lasts one session; a documented rule in a skill survives across sessions and across model rebases. So the issue is the durable form of the corrective.

## Context

- **Source repo:** https://github.com/Knatte18/millhouse.git
- **Branch:** small_enchancements
- **Timestamp:** 2026-04-26T11:05:30Z

### Issue #19 — Builder wrote a review-loop wrapper script — the per-batch review loop is supposed to stay inline

**Labels:** bug

## Feedback

Self-reported behavior bug from the same mill-go run on 2026-04-26 (related to #15, #16, #18).

### What happened

After the implementer succeeded on batch `doc-polish`, instead of executing the review loop inline as the skill describes, I wrote `.scratch/mill-go-review-loop.py` (~200 lines) that:

- Calls `mill-review-code.py` via subprocess
- Parses the JSON verdict
- Branches on `APPROVE` / `REQUEST_CHANGES` / `NEED_CONTEXT`
- On `REQUEST_CHANGES`, dispatches the implementer fix via `_implementer_sonnet.run(resume=True)` with a fix-prompt
- Updates `status.md` per state transition
- Loops up to `review.code.rounds` times

The user pushed back: "DU skal kjøre implementasjon. Når implementason er ferdig: DU skal kjøre review. ... Hvis ikke approved: DU Skal starte opp igjen implementer-tråden og la den lese reviewet og fixe. Du skal da ikke trenge et script for denne loopen?"

They are right. The mill-go skill describes the loop as **Builder-inline** behavior, and the skill principles section says explicitly:

> **Lean Builder.** You never read card bodies, diffs, or source files unless responding to a stuck-logic event on a specific batch.

A wrapper script bundles the whole loop into one tool call, which means the Builder isn't actually executing the loop — a script is. The chat shows nothing per round; the user can't intervene mid-loop; and the "lean Builder" promise is hollow because all the orchestration lives in `.scratch/` instead of being visible behavior.

### Why I did it

Same root cause as #15 / #16: when the skill describes a sequence of operations in pseudo-code-like prose ("Set batch state → reviewing", "Invoke mill-review-code.py", "Branch on verdict"), I parse it as "write a script that does this" rather than "execute these steps as inline tool calls". The user's running counter-correction across three issues now (#15, #16, #18, this one) is: **the Builder is the loop, not a wrapper around the loop**.

### Suggested fix

Pile this onto the corrective in #16 — when the **conversation** or **mill-go** skill is updated to spell out "do not Read or Grep helper internals", add the corresponding rule:

> **Do not write wrapper scripts for orchestration steps the skill describes inline.** If the skill says "for each round N do X, Y, Z", execute X, Y, Z as separate tool calls per round. The user must be able to see and interrupt each round. Bundling rounds into a `.scratch/` script defeats the orchestration model.

The boundary line is clearer than it sounds in practice: a script that packages **one transactional operation** (e.g., the implementer-spawn step in #18) is fine because the operation is a unit. A script that packages a **loop** is not, because the loop is the orchestrator's behavior.

### What I did to recover

Deleted `.scratch/mill-go-review-loop.py`. Continuing the review loop inline as the skill prescribes — one `python -c` for state mutation, one Bash for `mill-review-code.py`, one inline branch on verdict.

## Context

- **Source repo:** https://github.com/Knatte18/millhouse.git
- **Branch:** small_enchancements
- **Timestamp:** 2026-04-26T11:05:30Z

### Issue #22 — Builder writes redundant brief files to .scratch/briefs/ — dead weight for Agent-tool batches, undeclared subdirectory

**Labels:** bug

## Feedback

Self-reported during mill-go run on 2026-04-26 (related to #18, #19, #20).

### What happened

Across nine batches, the Builder is persisting two kinds of files in \`.scratch/briefs/\`:

1. \`<slug>-<batch>-r<N>.md\` — the rendered implementer-brief template (token-substituted)
2. \`<slug>-<batch>-r<N>.out.txt\` — the raw implementer stdout blob

These were established by \`.scratch/mill-go-batch.py\` (the ad-hoc CLI orchestrator from #18) and the Builder kept producing them even after switching to Agent-tool implementer dispatch for batches 3, 5, 7, 9.

The user pushed back on two things:

> Hvorfor driver du og skriver så utrolig mye til "briefs"? Hvis du først skal skrive slikt mellomlagringsting, HVORFOR i undermappa "briefs" under .scratch, og ikke bare rett i ".scratch"?

### Weaknesses

#### 1. Brief file is dead weight for Agent batches

When the implementer is spawned via Agent-tool, the prompt is passed inline as the Agent's \`prompt\` argument. The persisted \`.scratch/briefs/<slug>-<batch>-r1.md\` is never read by anything afterwards — not by the Agent (which has the prompt in-arg already), not by the Builder (the JSON report comes back via the Agent tool result), not by replay (Agent tool sessions can't be replayed from a brief file). It is generated, written to disk, never opened.

#### 2. Brief file is borderline-useful for CLI batches

For CLI flow, \`_implementer_sonnet.run(prompt_text, ...)\` passes the prompt to \`claude.EXE\` via stdin — also from memory. The on-disk copy was meant for human inspection if a run went sideways, but in practice when a run goes sideways the operator wants the *output* (\`.out.txt\`), not the input. The brief is reproducible by re-running \`_render.render\` against the template.

#### 3. \`briefs/\` subdirectory is undeclared

Nothing in any spec says brief files go under a \`briefs/\` subdirectory. The Builder made it up and kept using it. \`.scratch/\` policy says:

> Subdirectories (e.g. test-review-<id>/, plans/, briefs/) are created as needed and may be cleaned up at will.

\`briefs/\` is parenthetically mentioned but only as an example, not as a contract. So it is permitted but unjustified — adds a level of nesting for no organizational benefit when the count is ~9 files per task.

#### 4. Pattern carry-over without re-examination

Same anti-pattern as #16 / #19: the Builder transplanted habits from one workflow (CLI via mill-go-batch.py) to another (Agent tool) without asking "does this still serve a purpose?" The brief-file write is a hangover from the CLI design and should be conditional on the dispatch mode — or removed entirely.

### Suggested fix

When the per-batch CLI from #18 ships, drop the brief-file write entirely. The implementer prompt is the template + token map; both are reproducible. If a debugging hook is desired, log the SHA-256 of the rendered prompt alongside the session_id in \`status.md\` so the operator can confirm the prompt matches what was sent without persisting a copy.

For the implementer's \`.out.txt\`: keep, but rename to \`<slug>-<batch>-r<N>.implementer.log\` and put it in \`.scratch/\` directly — no \`briefs/\` subdirectory — since it is the run-artifact, not the prompt-artifact.

### What I did to recover (for the rest of this run)

Stopping the brief-file write for Agent batches starting with batch 8. CLI batches still write via \`mill-go-batch.py\` until that script gets replaced.

## Context

- **Source repo:** https://github.com/Knatte18/millhouse.git
- **Branch:** small_enchancements
- **Timestamp:** 2026-04-26T13:00:00Z
- **Cross-refs:** #16 (read-before-call), #18 (missing per-batch CLI), #19 (wrapper-script anti-pattern).

#### Comment from Knatte18

**Empirical data from the run: brief files were never read by anything after being written.**

\`.scratch/briefs/\` accumulated the following files during the mill-polish run:

\`\`\`
mill-polish-doc-polish-r1.md             (CLI batch â€” written by mill-go-batch.py)
mill-polish-doc-polish-r1.out.txt        (CLI batch â€” implementer stdout, used by parser)
mill-polish-helper-modules-r1.md         (CLI)
mill-polish-helper-modules-r1.out.txt    (CLI)
mill-polish-mill-setup-phases-r1.md      (Agent â€” written but Agent received the prompt inline; never read)
mill-polish-skill-redesigns-r1.md        (CLI)
mill-polish-skill-redesigns-r1.out.txt   (CLI)
mill-polish-spawn-core-r1.md             (Agent â€” never read)
mill-polish-mill-claim-multiselect-r1.md (CLI)
mill-polish-mill-claim-multiselect-r1.out.txt (CLI)
mill-polish-merge-abandon-inplace-r1.md  (Agent â€” never read)
mill-polish-repo-shortname-vscode-title-r1.md (CLI)
mill-polish-repo-shortname-vscode-title-r1.out.txt (CLI)
\`\`\`

(I stopped writing brief files for Agent batches starting from batch 8 \`repo-shortname-vscode-title\` per this issue's recommendation; the four Agent-side brief files above were written before that switch. None were read.)

For the CLI batches, only the \`.out.txt\` files were consumed (parsed by \`mill-go-batch.py\` to extract the implementer's JSON report). The \`.md\` brief files were not opened by any tool after being written. Filesystem mtime / atime confirms.

So the original recommendation in this issue â€” drop the brief-file write entirely, log a SHA-256 instead â€” is empirically supported. The brief is a write-only artifact.

### Additional point: \`.out.txt\` parser bugs revealed by these files

Two of the \`.out.txt\` files contained JSON wrapped in \`\`\`json\` ... \`\`\` fences:

- \`mill-polish-helper-modules-r1.out.txt\`
- \`mill-polish-skill-redesigns-r1.out.txt\` (probably â€” same implementer-prompt template)

\`mill-go-batch.py\`'s parser looked at the very last non-blank line, saw \`\`\`\` (the closing fence), and reported \`REPORT_PARSE_ERROR\` even though the JSON was perfectly valid one line up. The fix (look for the last JSON-shaped line, not the last non-blank line) is trivial but worth bundling into the per-batch CLI from #18 alongside the brief-file removal.

So when this issue's fix lands:

1. Drop brief-file write entirely.
2. Rename \`<slug>-<batch>-r<N>.out.txt\` â†’ \`<slug>-<batch>-r<N>.implementer.log\`.
3. Move both out of \`.scratch/briefs/\` into \`.scratch/\` directly.
4. Fix the JSON-line parser to handle fenced output (or update the implementer template to forbid fences around the report â€” the template already says \"single JSON object, no surrounding fences, no surrounding text\" but not all implementers honored it).

### Issue #25 — mill-go skill blocks auto-dispatch of holistic-review fixes — no clear reason for the asymmetry

**Labels:** bug

## Feedback

Self-reported during mill-go run on 2026-04-26.

### What the skill says

mill-go SKILL.md, "Holistic code review":

> Same review-loop mechanics as per-batch, except there is no implementer resume — on \`REQUEST_CHANGES\` the orchestrator is the one that must dispatch fixes to the most relevant batch's implementer session. **Simplification for v2.0:** on holistic \`REQUEST_CHANGES\`, do not auto-dispatch — surface the findings to the user with a two-option prompt: (A) manually fix + re-run holistic, (B) treat as approved and self-report the gap. Record the decision in status.md.

### Why this is questionable

Per-batch reviews auto-dispatch fixes. The user has no problem with that pattern — and explicitly objects to the holistic-review carve-out:

> "Skal du ikke? Det var merkelig. Jeg ser ingen grunn til ikke å gjøre det."

The "v2.0 simplification" rationale isn't documented anywhere. The two cited differences from per-batch flow are:

1. **No implementer resume** — true, but already-trivial-to-work-around: spawn a fresh implementer agent with the review file pointer, same way the merge-abandon-inplace fix cycle handled it (cf. #23). The "no resume" caveat is a CLI-implementer-only constraint anyway; under Agent dispatch, no fix cycle has session continuity.
2. **"Most relevant batch's implementer session"** — assumes findings cluster around one batch. In practice the holistic review's findings span multiple files / multiple batches; the right dispatch target is "an implementer-shaped agent with access to the whole worktree," which is exactly what mill-go already spawns per batch.

So neither difference justifies the manual-only carve-out. The cost of the carve-out:

- Forces a halt at the most natural "almost done" moment in the run.
- Treats holistic findings (often more architectural / cross-cutting than per-batch ones) as second-class — they either get fixed manually or get dropped into a self-report that the user has to chase later.
- Inconsistent UX with per-batch flow.

### This run

Holistic review returned REQUEST_CHANGES with one BLOCKING (\`_spawn_core.write_initial_status\` taking a wiki lock on a per-task file, in violation of a Shared Decision) plus three NITs. The BLOCKING is a 1-line fix. The user picked: ignore the carve-out, auto-dispatch the fix anyway.

### Suggested fix

Drop the \"do not auto-dispatch\" rule. Treat holistic REQUEST_CHANGES the same as per-batch REQUEST_CHANGES:

- \`_status.set_batch_field(\"holistic\", \"state\", \"fixing\")\` (treat \"holistic\" as a synthetic batch).
- Spawn a fresh implementer (Agent or CLI) with the review file pointer.
- Run the same review-fix loop until APPROVE or rounds-exhausted.
- Only on rounds-exhausted, surface to user with a halt prompt.

Or, if there's a real reason for the asymmetry that I'm missing, document it in the skill so the next Builder doesn't have to ask.

## Context

- **Source repo:** https://github.com/Knatte18/millhouse.git
- **Branch:** small_enchancements
- **Timestamp:** 2026-04-26T17:00:00Z
- **Cross-refs:** #19 (Builder review-loop ownership), #23 (Agent fix-dispatch model already established).

### Issue #27 — _wiki.acquire_lock / release_lock have asymmetric signatures — caused stale lock + LockBusy cascade in mill-go handoff

**Labels:** bug

## Feedback

Self-reported during mill-go handoff on 2026-04-26.

### What happened

`_wiki.acquire_lock(wiki_path, slug)` and `_wiki.release_lock(wiki_path)` have asymmetric signatures:

- `acquire_lock(wiki_path, slug)` — takes wiki_path + slug; returns *something* (the call has a return value visible at the Python interactive prompt — appears to be a metadata object).
- `release_lock(wiki_path)` — takes only wiki_path. Ignores the acquire's return value.

mill-go SKILL.md prose says: "acquire the wiki shared lock first (`_wiki.acquire_lock` … `_wiki.release_lock`) since Home.md is shared across tasks." No signature, no example. So a Builder calling these for the first time has to guess.

### The cascade

During the handoff for batch `mill-polish`, three sequential failures:

1. **First attempt:** `lock = _wiki.acquire_lock(wiki_path)` (no slug arg) → `TypeError: acquire_lock() missing 1 required positional argument: 'slug'`. Builder corrected to `acquire_lock(wiki_path, slug)`.
2. **Second attempt:** `_wiki.release_lock(lock)` (passing the return value) → `TypeError: unsupported operand type(s) for /: 'NoneType' and 'str'` inside release_lock's `lock_path = wiki_path / ".mill-lock"`. The "lock" object isn't a path; release_lock's first positional must be wiki_path. The lock was acquired but never released. **The .mill-lock file remained on disk.**
3. **Third attempt:** correct `acquire_lock(wiki_path, slug)` saw the stale .mill-lock from step 2, waited timeout (~30s), then raised `LockBusy: Wiki lock held by 'mill-polish' (age 36s); timed out waiting`. Builder had to manually `rm` the lock file before re-attempting.

Total: ~90s wasted on what should be a single lock-flip-release operation.

### Why this is a bug

- **Asymmetric signatures.** Either acquire's return value is meant to be passed to release (token-based locking pattern, e.g. `_subprocess_util` or context-manager flavor), or it isn't (just a side-effect-on-disk pattern, in which case acquire shouldn't return anything visible). Pick one.
- **Self-stale-lock.** acquire_lock with the same slug as the existing lock holder should detect that the holder is itself (or stale by PID) and either auto-clear or fail-fast with a clearer message. Currently it sees its own slug, doesn't recognize that, and waits the full timeout.
- **No example in mill-go SKILL.md.** The prose mentions the lock pair without showing the call shape. Given the surface is non-obvious (asymmetric signatures, hidden return value), an example is load-bearing.

### Suggested fix

Pick a pattern and stick to it. Two clean options:

**Option A — Context manager:**

```python
with _wiki.lock(wiki_path, slug):
    _tasks_md.set_phase(...)
    _wiki.write_commit_push(...)
```

Eliminates the asymmetry entirely. Implements both `__enter__` and `__exit__`.

**Option B — Token returned and passed back:**

```python
token = _wiki.acquire_lock(wiki_path, slug)
try:
    ...
finally:
    _wiki.release_lock(token)
```

Token contains the wiki path and any other state release needs. Caller doesn't have to remember to thread wiki_path back through.

Either is better than the current state where acquire and release have different first arguments and one's return value is ignored.

### Stale-lock detection (separately)

When acquire_lock encounters a lock file held by *the same slug* that the caller is asking for, special-case it: print "stale self-lock detected (held by <slug>, age <N>s); reclaiming" and overwrite. The caller is the only legitimate writer for its own slug; a self-lock means a previous invocation crashed without releasing.

## Context

- **Source repo:** https://github.com/Knatte18/millhouse.git
- **Branch:** small_enchancements
- **Timestamp:** 2026-04-26T17:30:00Z

### Issue #28 — mill-go SKILL.md handoff prose says set_phase(home_path, ...) — actual signature is set_phase(text, ...) -> text

**Labels:** bug

## Feedback

Self-reported during mill-go handoff on 2026-04-26.

### What the skill says

mill-go SKILL.md, Handoff section:

> Flip Home.md's task line to `[done]` via `_tasks_md.set_phase(home_path, slug, "done")` — acquire the wiki shared lock first (`_wiki.acquire_lock` … `_wiki.release_lock`) since Home.md is shared across tasks.

### What `_tasks_md.set_phase` actually is

```python
def set_phase(text: str, slug: str, phase: str | None) -> str:
```

It takes a `text` string and returns a transformed `text` string. It does NOT take a path and does NOT do the read/write itself.

### What happens when the prose is followed literally

```python
home_path = wiki_path / "Home.md"
_tasks_md.set_phase(home_path, slug, "done")
```

→ `TypeError: expected string or bytes-like object` inside `_HEADING_RE.sub(_rewrite, text)` — the regex receives a `Path` object instead of a string.

The Builder has to figure out the actual contract by inspecting the helper:

```python
text = home_path.read_text(encoding="utf-8")
new_text = _tasks_md.set_phase(text, slug, "done")
home_path.write_text(new_text, encoding="utf-8")
```

This is three lines instead of one, and the inferred contract isn't documented anywhere user-facing.

### Why this is a bug

API/doc drift. Either:

1. The skill prose was correct at one point and the helper signature was changed without updating the prose, OR
2. The helper was always text-based and the skill prose has always been wrong, OR
3. There used to be a path-based wrapper that got removed.

Whichever cause: the documented call shape doesn't work, and following the docs literally breaks the run.

### Suggested fix

Two ways to resolve:

**Option A — Add a path-based wrapper to `_tasks_md`** that does the read/transform/write:

```python
def set_phase_at(path: Path, slug: str, phase: str | None) -> None:
    text = path.read_text(encoding="utf-8")
    new_text = set_phase(text, slug, phase)
    path.write_text(new_text, encoding="utf-8")
```

Update mill-go SKILL.md to call `set_phase_at(home_path, slug, "done")`. Keep the lower-level `set_phase(text, ...)` for callers that already have the text in hand (e.g. test fixtures).

**Option B — Update mill-go SKILL.md prose to show the three-line read/transform/write pattern.**

Option A is better because it puts the right abstraction at the right level — the orchestrator skill shouldn't be describing read/write boilerplate when the natural unit is "flip the phase."

### Cross-ref

Same skill section caused the lock-API confusion in #27. The handoff section of mill-go SKILL.md is the single biggest doc-drift hotspot encountered this session.

## Context

- **Source repo:** https://github.com/Knatte18/millhouse.git
- **Branch:** small_enchancements
- **Timestamp:** 2026-04-26T17:30:00Z

---

### Bug (2026-04-28) — _wiki.sync_pull / write_commit_push do not acquire the lock; concurrent git operations race on FETCH_HEAD

**Labels:** bug

#### What happened

User spawned worktree A, started `mill-go` inside worktree A, and WHILE mill-go was starting up, ran `mill-spawn` again from the main worktree to start a second task. The second `mill-spawn` crashed with:

```
WikiPushError: git pull --ff-only failed: 'fatal: Cannot fast-forward to multiple branches.'
  File "_wiki.py", line 230, in sync_pull
  File "mill-spawn.py", line 118, in main
```

After the crash, the wiki repo state was clean (FETCH_HEAD held only `master`, single branch on remote, manual `git pull --ff-only` succeeded). The error happened only at the moment two processes were both running git fetches against the wiki clone simultaneously.

#### Root cause

The wiki clone is shared across every worktree on the developer's machine (per the module docstring of `_wiki.py`). The lock model documented at `_wiki.py:10–20` says writers must serialize via `acquire_lock` / `release_lock`. But neither of the two main wiki-touching helpers actually acquires the lock itself:

- `_wiki.sync_pull(wiki_path)` — runs `git pull --ff-only` directly. No lock.
- `_wiki.write_commit_push(wiki_path, paths, msg)` — runs `git add` → `git commit` → `git push`, and on push-rejection does `git pull --rebase`. No lock.

Callers like `mill-spawn.py:118`, `mill-claim.py:177`, `mill-cleanup.py:406` call `sync_pull` BEFORE doing any state mutation, which means the pull happens entirely outside the lock window. mill-go's per-batch state writes go through `write_commit_push` — also unlocked.

When two processes overlap — one in `sync_pull`, another in `write_commit_push`'s rebase fallback (or two `sync_pull`s back-to-back) — both run `git fetch` concurrently. Git's FETCH_HEAD file is rewritten by both processes; one of them sees a partially-updated FETCH_HEAD with multiple "for-merge" entries, and `git pull --ff-only` then dies with `Cannot fast-forward to multiple branches.` (this exact error string is from `git/builtin/pull.c` when `merge_heads.nr > 1`).

This is a coverage bug in the wiki concurrency model, not just a signature bug like #27. The lock infrastructure exists; the helpers that need it just don't take it.

#### Why it doesn't surface in single-worktree single-process flows

In normal single-process work, `sync_pull` and `write_commit_push` run sequentially within one process, so there is no race. The bug only manifests when:

1. Two `mill-*` invocations overlap in wall-clock time, OR
2. mill-go in one worktree is doing per-batch wiki commits (state transitions) while the operator runs `mill-spawn` / `mill-claim` / `mill-cleanup` from another worktree

Both scenarios are entirely legitimate workflows — the whole point of the worktree model is to do tasks in parallel. So the bug will get hit again the moment the operator spawns a second worktree while a long-running mill-go is active in the first.

#### Suggested fix

Move lock acquisition INTO `sync_pull` and `write_commit_push` themselves. Every entry into the wiki clone (read-via-pull or write-via-commit-push) should be wrapped in `acquire_lock` → operation → `release_lock`. The `slug` argument can be derived from the active.slug.md of the calling worktree, OR passed explicitly.

This subsumes #27's lock-API rework: if the helpers manage the lock themselves, callers never need to think about acquire/release at all, and the asymmetric-signature trap from #27 disappears because callers stop touching the lock API directly.

Alternative: keep the lock external, but require every caller to bracket sync_pull/write_commit_push with `acquire_lock`/`release_lock`. Fragile (easy to forget — exactly the failure mode here) and doesn't fix #27's API trap.

Recommended: helpers own the lock. Update mill-go SKILL.md, mill-spawn, mill-claim, mill-cleanup to drop their own acquire/release calls. The helpers are the right level of abstraction for the lock contract.

#### Open questions

- Is there any wiki operation that legitimately wants to NOT take the lock? (E.g. a read-only `git log` query.) — if yes, expose those as separate helpers that document their unlocked status. If no, the lock-everywhere rule is unconditional.
- Should the lock auto-detect "I'm already held by my own slug" and reclaim instead of waiting? (Cf. #27's stale-self-lock recommendation.) Yes — same fix benefits both bugs.

#### Cleanup

After the crash the wiki was already in a clean state, so the operator just re-ran `mill-spawn` and it succeeded. No data loss; the second mill-spawn just had to be retried manually.

#### Cross-refs

- #27 — same `_wiki.py` lock subsystem, signature side. Fix this together.
- mill-spawn.py:118, mill-claim.py:177, mill-cleanup.py:406 — current call sites of unlocked `sync_pull`.
- _spawn_core.py:475, _spawn_core.py:605, _spawn_core.py:712, mill-add.py:178, mill-cleanup.py:387, mill-abandon.py:97 — current call sites of unlocked `write_commit_push`.

#### Context

- **Source repo:** https://github.com/Knatte18/millhouse.git
- **Branch:** main (post bug-1 merge)
- **Timestamp:** 2026-04-28
- **Reproduction:** spawn worktree A → start mill-go in A → run mill-spawn from main while A is starting up → crash in `_wiki.sync_pull`.

---

### Issue #55 — mill-start SKILL.md Entry step 1: prose 'wiki.sync_pull()' is ambiguous and tempts cd-into-junction

**Labels:** bug
**Filed:** 2026-04-28T08:29:31Z

#### Feedback

mill-start SKILL.md (Entry step 1) writes `wiki.sync_pull()` as prose with no module qualifier, no argument, and no Python-call framing. Read literally that says nothing about how to invoke it. In a 2026-04-28 mill-start run on the `yaml-colon-quoting` task the implementer read it as "do a git pull on the wiki" and ran `cd .millhouse/wiki && git pull` — wrong on two counts at once: (a) treats `.millhouse/wiki` as a real path when it is an IDE-only junction, violating CLAUDE.md's "Path invariants" section, and (b) bypasses the `_wiki.sync_pull(wiki_path)` helper that already wraps the operation with junction-aware path resolution.

Suggested fix: replace the prose `wiki.sync_pull()` with the concrete Python invocation the SKILL expects, e.g.:

```python
from pathlib import Path
import sys; sys.path.insert(0, "plugins/mill/scripts")
from _paths import resolve_git_root, resolve_wiki_path
import _wiki
wiki_path = resolve_wiki_path(resolve_git_root(Path.cwd()))
_wiki.sync_pull(wiki_path)
```

Same fix shape applies to every SKILL that opens with a `wiki.sync_pull()` line. Audit candidates: mill-start, mill-plan, mill-go (any skill that reads wiki state at entry).

Secondary observation, same root cause: every SKILL that mentions `.millhouse/wiki` in prose risks tempting the reader to treat the junction as a real path. CLAUDE.md "Path invariants" already documents the rule, but the SKILLs themselves don't repeat it at the call site. Worth considering a one-line "(via `_paths.resolve_wiki_path`, never `.millhouse/wiki` directly)" reminder next to every wiki-reference in a SKILL Entry section.

#### Why this fits Batch 1 (mill-go SKILL.md prose)

Same bug class as #15 (pseudo-call notation `wiki.sync_pull()` in mill-go SKILL.md misled the Builder into searching for a non-existent CLI). #55 is the same prose pattern bleeding into mill-start. Fix together: audit ALL skill Entry sections for `wiki.sync_pull()` (and similar pseudo-calls), replace with concrete Python invocation OR imperative prose with explicit junction-warning. mill-start, mill-plan, mill-go all need the audit.

#### Context

- **Source repo:** https://github.com/Knatte18/millhouse.git
- **Branch:** hanf/yaml-colon-quoting
- **Timestamp:** 2026-04-28T08:29:31Z

---

### Issue #61 — mill-go: SKILL.md Handoff calls _tasks_md.set_phase(path, slug, phase) but signature is (text, slug, phase)

**Labels:** bug
**Filed:** 2026-04-28T10:05:07Z (third sighting; cf. #28 original, #49 second-sighting from bug-1 implementer-tråd)

#### Feedback

mill-go SKILL.md Handoff section instructs `_tasks_md.set_phase(home_path, slug, "done")`, but the function signature is `set_phase(text, slug, phase) -> str` — it operates on the file's text contents, not a Path. Calling as documented raises:

```
TypeError: expected string or bytes-like object, got 'WindowsPath'
```

This fires at every successful task handoff. Workaround: read Home.md, pass text to `set_phase`, write back. Either fix SKILL.md to read/write around the call, or extend `_tasks_md` with a path-taking wrapper.

#### Why this is the third sighting

#28 was the original report from mill-polish (2026-04-26). #49 was the second sighting from bug-1 implementer-tråd (2026-04-28 morning). #61 is the third sighting from worktree-sibling-audit-run (2026-04-28 mid-day). Three independent runs all hit the exact same TypeError on Handoff. The fix is in #28's "Suggested fix" — add `set_phase_at(path, slug, phase)` wrapper that does read/transform/write, update SKILL.md to call it.

#### Context

- **Source repo:** https://github.com/Knatte18/millhouse.git
- **Branch:** hanf/worktree-sibling-audit
- **Timestamp:** 2026-04-28T10:05:07Z

---

### Issue #71 — mill-go: implementer JSON session_id is implementer-chosen string, not builder UUID

**Labels:** bug
**Filed:** 2026-04-28 (fourth sighting; cf. #44 original, #51 second sighting)

#### Feedback

Builder passes UUID as `--session-id`; implementer returns a self-chosen human-readable string in `session_id`. Builder uses `returned_session` for resume, so harmless today, but a footgun for any future code expecting the UUID to round-trip. Fix: either document that session_id is implementer-chosen, or enforce that the implementer echoes back the input UUID.

---

### Issue #72 — mill-go: builder lock released after mill-self-report instead of before

**Labels:** bug
**Filed:** 2026-04-28

#### Feedback

Handoff sequence holds builder lock across auto-report and auto-merge invocations. Both operations interact with shared wiki resources — holding the lock this long risks downstream contention. Fix: release builder lock immediately after state-write + Home.md flip, before invoking `auto_report` / `auto_merge`.

---

### Issue #65 + #67 — mill-plan SKILL + _status.update_field: cannot insert absent keys

**Labels:** bug
**Filed:** 2026-04-28

#### Feedback

- **#65**: mill-plan SKILL calls `_status.update_field(status_path, "plan", ...)` but `status-discussing.md` template has no `plan:` key → `ValueError: Key 'plan' not found`.
- **#67**: Root cause — `_status.update_field` can only update existing keys, not insert new ones.

Two-part fix: (1) add empty `plan:` and `discussion:` slots to `status-discussing.md` template, OR change `update_field` to upsert. (2) Confirm mill-plan SKILL.md call shape is correct after the template fix.

---

### Issue #69 — mill-plan SKILL.md: contradictory instruction for flipping approved:true

**Labels:** bug
**Filed:** 2026-04-28

#### Feedback

Phase: Plan Review says: "`_status.update_field(overview_path_rel_to_wiki, "approved", "true")` via direct Edit (the field is in the overview's fenced-yaml frontmatter, not status.md)." Three inconsistent instructions in one sentence. Fix: pick one approach — recommended: direct Edit of `00-overview.md`'s fenced yaml, since `_status.update_field` has the key-absence footgun from #67.

---

### Issue #74 — mill-go: invokes review scripts from worktree PROJECT_ROOT, not installed plugin

**Labels:** bug
**Filed:** 2026-04-28

#### Feedback

mill-go invokes `python plugins/mill/scripts/mill-review-code.py` relative to the worktree. When a task renames those scripts (as `rename-scripts-to-millpy` did), the builder can no longer invoke the reviewer — self-referential failure. Violates CLAUDE.md "Plugin scripts reference `${CLAUDE_PLUGIN_ROOT}`". Fix: update mill-go SKILL.md to resolve review-script paths via the installed plugin cache, not the worktree source tree.

---

### Issue #76 — mill-go skill: set_phase pseudocode calls it with Path, real API takes str (fifth sighting)

**Labels:** bug
**Filed:** 2026-04-29T07:19:25Z (fifth sighting; cf. #28, #49, #51, #61)

#### Feedback

The mill-go skill's Handoff section uses pseudocode `_tasks_md.set_phase(home_path, slug, "done")` (passing a `Path`), but the actual function signature is `set_phase(text: str, slug: str, phase: str | None) -> str`. This caused a `TypeError: expected string or bytes-like object, got 'WindowsPath'` during handoff in a NORCE-DrillingAndWells/Models run.

New angle from this sighting: the fix could alternatively make `set_phase` accept a `Path` and handle I/O internally — rather than requiring every caller to do the read+write dance. Either approach works; the current gap between SKILL.md pseudocode and real API is the root cause.

#### Context

- **Source repo:** https://github.com/NORCE-DrillingAndWells/Models.git
- **Branch:** collapse-rediscretization-trio
- **Timestamp:** 2026-04-29T07:19:00Z

---

### Issue #81 — mill-go SKILL.md: Builder reads helper modules — signatures missing in skill

**Labels:** enhancement
**Filed:** 2026-04-29T07:59:24Z

#### Feedback

Builder reads `_implementer_sonnet.py` to verify call signature — info already in SKILL.md. Fix: add explicit signature line and note "do not inspect helper modules — all interfaces are fully documented here."

---

### Issue #82 — _wiki.py acquire_lock: stale lock on uncaught exception in set_phase caller

**Labels:** bug
**Filed:** 2026-04-29T07:59:24Z

#### Feedback

`acquire_lock` followed by `set_phase(home_path, ...)` throwing `TypeError` left the lock file behind; next `acquire_lock` failed with `LockBusy`. Fix: expose `wiki_lock(wiki_path, slug)` context-manager so lock is always released on exception.

---

### Issue #88 — mill-go: CLI subprocess crash has no codified transient-retry path

**Labels:** bug
**Filed:** 2026-04-29T11:34:32Z

#### Feedback

When `_llm_claude._invoke` raises `LLMError` (subprocess crashed before JSON report), mill-go's Stuck tree has no path for it — halts batch. Fix: either catch `LLMError` in implement step and map to `stuck_type: transient`, or add a "subprocess crash" row to the Stuck escalation table in SKILL.md.

---

### Issue #89 — implementer-brief: session_id hallucinated (nth sighting)

**Labels:** enhancement
**Filed:** 2026-04-29T11:34:32Z (4th sighting; cf. #44, #51, #71)

#### Feedback

Implementer returned `"session_id":"regression-fixtures-and-docs-batch2-round1"` instead of the UUID passed via `--session-id`. Builder ignores JSON's session_id (uses python-side UUID), so harmless today, but footgun. Fix: drop field from report shape, or tighten brief to require literal echo.

---

### Issue #91 — mill-go: Builder doesn't strip HTML comment from implementer-brief.md

**Labels:** bug
**Filed:** 2026-04-29T13:06:19Z

#### Feedback

`implementer-brief.md` header (lines 1–22) says "Strip this HTML comment before sending." Builder feeds `_render.render()` output directly to `_implementer_sonnet.run`; comment goes verbatim (~600 tokens wasted per call). Fix: strip `<!--…-->` in `_render.render()` (option A) or in mill-go's render call (option B). Option A preferred.

---

### Issue #92 — implementer-brief: report-shape and git-commit-skill protocol not enforced

**Labels:** bug
**Filed:** 2026-04-30T06:01:18Z

#### Feedback

Two Builder-side gaps: (1) implementer returned wrong JSON shape (missing `status`/`commit_sha` keys) — mill-go would have treated success as stuck. (2) `git-commit` skill bypassed on 4 of 5 cards (raw `git commit` instead). Fix: (1) looser shape-check in mill-go: require `status` + `commit_sha`, ignore extras. (2) Stronger system-prompt prelude; or Builder observes tool-use stream for bare `git commit` calls.

---

### Issue #97 — mill-go: implementer commit path broken — git-commit skill unreachable, codeguide-update never runs

**Labels:** bug
**Filed:** 2026-04-30T07:55:00Z

#### Feedback

`_llm_claude.run_implementer` spawns session with `allowed_tools="Read,Edit,Write,Bash,Grep,Glob"` — no `Skill` tool. Implementer cannot invoke `@git-commit` regardless of brief instructions; falls back to raw `git commit`, skipping lint + `codeguide-update`. Codeguide drifts on every mill-go batch. Three fixes: (A) add `Skill` to `run_implementer`'s allowedTools, (B) create `millpy-git-commit.py` CLI wrapper the implementer calls via Bash, (C) move `codeguide-update` to mill-go post-batch. Recommendation: option B.

---

### Issue #98 — mill-go SKILL.md: _tasks_md.set_phase called with Path, but helper takes text (sixth sighting)

**Labels:** bug
**Filed:** 2026-04-30T17:59:45Z (sixth sighting; cf. #28, #49, #51, #61, #76)

#### Feedback

mill-go SKILL.md Handoff section uses `_tasks_md.set_phase(home_path, slug, "done")` (passing a Path), but the actual signature is `set_phase(text: str, slug: str, phase: str | None) -> str`. Raises `TypeError: expected string or bytes-like object, got 'WindowsPath'` at every successful handoff. Fix: add `set_phase_at(path, slug, phase)` path-taking wrapper, OR update SKILL.md to show the read/transform/write pattern explicitly.

---

### Issue #99 — mill-go SKILL.md: status.md commit path conflicts with CLAUDE.md path invariants

**Labels:** bug
**Filed:** 2026-04-30T17:59:45Z

#### Feedback

mill-go SKILL.md "Board discipline" and all Prepare/Execute/Handoff sections instruct `_wiki.write_commit_push(...)` for `status.md` mutations. But CLAUDE.md "Path invariants" and `_spawn_core.write_initial_status` make clear that `status.md`, `discussion.md`, `plan/`, and `reviews/` live at the worktree root on the task branch — not in the wiki. Following the skill verbatim either commits to the wrong repo or no-ops. Fix: update all status.md mutation steps to use `git -C <worktree> add status.md && git commit` on the task branch (no push). Reserve `_wiki.write_commit_push` for the Handoff Home.md flip only.

---

### Issue #101 — millpy-validate-plan: TypeError on standalone CLI invocation

**Labels:** bug
**Filed:** 2026-04-30T18:50:38Z

#### Feedback

Running `python plugins/mill/scripts/millpy-validate-plan.py` directly crashes at line 32 with `TypeError: resolve_path() takes 2 positional arguments but 3 were given`. The call is `resolve_path(cfg["paths"]["plan_dir"], slug, wiki_root)` but the function accepts 2 args. The validator works internally when triggered by the review-plan CLI (different code path), but the standalone CLI is broken.

---

### Issue #102 — mill-plan SKILL.md references obsolete wiki/active/<slug>/plan/ path

**Labels:** enhancement
**Filed:** 2026-04-30T18:50:38Z

#### Feedback

mill-plan SKILL.md line ~93 instructs the validator-fix commit via `_wiki.write_commit_push(wiki_path, [f"active/{slug}/plan/"], ...)`. But plans live on the task branch at `<worktree>/plan/`, not in the wiki. CLAUDE.md "Path invariants" states working state never goes to the wiki. Fix: replace with `git -C <worktree> add plan/ && git commit`. Same legacy-path pattern may exist elsewhere in mill-plan/mill-go SKILL.md — worth a sweep alongside the existing API-audit work.

---

### Issue #105 — implementer-brief: session_id field in JSON report is unreliable (nth sighting)

**Labels:** bug
**Filed:** 2026-04-30T19:53:15Z (cf. #44, #51, #71, #89)

#### Feedback

Across all 5 batches in `migrate-to-uv`, the Sonnet implementer returned synthetic strings in the JSON `session_id` field instead of echoing the UUID passed via `--session-id`. mill-go ignores the field today (uses the UUID it generated), so harmless — but the contract is broken every run. Suggested fix: drop `session_id` from the implementer-report JSON shape and from the brief template since mill-go is the source of truth, OR clarify the brief that the field is optional/informational only.
