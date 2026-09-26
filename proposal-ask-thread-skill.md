A small on-demand skill that tells the running session to take every question to another session over the messaging channel instead of asking the user, and to follow the answer.

## Behaviour

- Invoked as `/ask-thread [thread-name]` (final skill name to be settled in discussion; keep it short).
- With no argument the target is the session named in `status.md` `parent_thread`.
  With an argument, the target is that session name instead, so any live named session can act as the advisor (`mh:orch`, a dedicated `mh:review`, a peer task session).
- From then on, for the rest of the session, questions and blockers go to the target with `SendMessage`, in numbered batches, each question with the asker's own recommendation and the alternatives.
  The target can answer briefly (accept/override per number).
- The asker treats the answer as the decision and continues, instead of asking the user.
- Fallbacks: no `parent_thread` and no argument, target not found in `ListAgents`, or no reply within a timeout -> ask the user directly, exactly as today.

## Why a skill

The mechanic is switched on per session (by the user, by spawn, or by another skill), so it belongs in its own on-demand skill with a short name, not inlined in `mill-start`/`mill-plan`/`mill-go`.

## Relation to other tasks

- `parent-thread-escalation` builds the send / wait / timeout / fallback machinery for stuck escalations.
  This task should reuse that machinery, and it may make sense for that machinery to be exposed through this skill; settle in discussion which side owns the shared code.
- The file-based `--orch` flow (`orch-wait` / `orch-review`) stays for now; replacing it with a messaging dialogue is a separate, later decision.

## Open points for discussion

- Does a message wake an idle target session, and can the asker wait for the reply?
  Unverified; test before relying on it.
- Whether spawn (`--parent <name> --follow`) can switch the skill on for a new task, so the user does not have to invoke it per session.
- How long the target's context may grow before it needs a restart; answers should stay short.
- Exact name of the skill and how it is indexed in `SKILLS.md`.
