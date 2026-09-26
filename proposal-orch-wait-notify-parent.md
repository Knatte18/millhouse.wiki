In `mill-start --orch`, the worker tells its parent session that `discussion.md` is ready for review, instead of relying on the parent having pre-armed `orch-review` for the slug.
Only `--orch` is affected; plain `--auto` has no human review and stays as it is.

## Today

`orch-wait` (loaded by `mill-start --orch` for discussion-review round 1) waits for `_mill/orch-review.md`.
The orchestrator only writes it if it armed `/orch-review <slug>` beforehand, which starts a Monitor wait per slug on `discussion.md`.
If the orchestrator forgets or arms late, the worker sits until the timeout.

## Change

- After `discussion.md` is written and committed, and before waiting for `orch-review.md`, `orch-wait` sends ONE message to `parent_thread` with `SendMessage`, along the lines of: `discussion.md for <slug> is ready for your review at <worktree>/_mill/discussion.md -- run /orch-review <slug>`.
  It is a one-way notification: no `ask-id`, no reply parsing.
- The worker then waits for `orch-review.md` exactly as it does today, with the same timeout and the same round-1-only, two-consecutive-APPROVE rules.
- On the orchestrator side nothing new is needed: `/orch-review <slug>` arms a Monitor on `discussion.md`, which already exists, so it goes straight to the fork that writes the review.
- Fallbacks, all identical to today: no `parent_thread` in `status.md`, `SendMessage` returns an error (session not in `ListAgents`, renamed, closed), or nobody acts on the message.
  Then the worker just waits as now and the orchestrator can still arm `orch-review` by hand.
  A failed notify must never abort the run.

## Delivery is verified

The user reports that a `SendMessage` to an idle peer session works as long as the session is listed by `ListAgents`.
Update the "unverified" bullet about waking an idle peer in `plugins/mill/docs/harness-tool-contracts.md` accordingly (name lookup case-sensitivity stays unverified: use `parent_thread` verbatim).

## Where

- `plugins/mill/skills/orch-wait/SKILL.md` (the new notify step, before the wait)
- `plugins/mill/skills/mill-start/SKILL.md` "## Orch mode" section (mention the notification)
- `plugins/mill/docs/harness-tool-contracts.md` (SendMessage section)
- Possibly `plugins/mill/skills/orch-review/SKILL.md` (note that a peer message can be the trigger)
- A test if `orch-wait`'s wording or the SendMessage call is covered by an existing skill/doc test.

## Care points

- `--parent <name>` must be passed by whoever spawns (the orchestrator), otherwise `parent_thread` is unset and the notify is skipped; the pool spawns without it and does not use `--orch`.
- `SendMessage` is a deferred tool: load it with `ToolSearch` (`select:SendMessage`) before calling, as `ask-thread` does.
- Keep the message plain ASCII and self-describing, like `ask-thread`'s.
