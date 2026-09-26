An on-demand skill that tells the running session to take its questions to another session over the messaging channel, and to follow the answers.
It is for ANY question, not just a fixed set of outcomes.

## Behaviour

- Invoked as `/ask-thread [thread-name]` (final skill name to be settled in discussion; keep it short and clearly different from `ask-parent`).
- With no argument the target is the session named in `status.md` `parent_thread`.
  With an argument, the target is that session name instead, so any live named session can act as the advisor (`mh:orch`, a dedicated `mh:review`, a peer task session).
- From then on, for the rest of the session, the asker sends its questions to the target with `SendMessage` in numbered batches, each question with the asker's own recommendation and the alternatives.
- The reply is free text (markdown) in a reply file, answered per question number where that fits.
  There is no fixed answer set: no retry/approve/halt enum, no halt suffix.
  The asker reads the reply, treats it as the decision, and continues instead of asking the user.
- Fallbacks: no `parent_thread` and no argument, target not found (`SendMessage` error), or no reply within the timeout -> ask the user directly, exactly as today.

## Reuse, do not duplicate

`ask-parent` (merged with `parent-thread-escalation`) already has the send / wait-for-reply-file / timeout / consume machinery in `_ask_parent.py` and `millpy-ask-parent.py`.
It is built for a converted HALT at a fixed site, so it hard-codes the accepted actions (`retry`, `approve`, `halt`) in `build_message` and the site table `SITES`.
This task adds an open mode next to it: same mechanics, but a free-text question batch in and a free-text reply out, with no site and no action validation.
Settle in discussion whether that is one skill with two modes or two skills over shared code; either way the mechanics live in one place.

## Why a skill

The mechanic is switched on per session (by the user, by spawn, or by another skill), so it belongs in its own on-demand skill with a short name, not inlined in `mill-start`/`mill-plan`/`mill-go`.

## Relation to other tasks

- The file-based `--orch` flow (`orch-wait` / `orch-review`) stays for now; replacing it with a messaging dialogue is a separate, later decision.

## Open points for discussion

- Delivery: `harness-tool-contracts.md` says it is unverified whether a `SendMessage` wakes an idle peer session.
  The reply-file design bounds a missed message with the timeout but does not fix it, so test it early in the first real use (a child sends to the orchestrator while it is idle) and decide whether the asker also needs a request file the target can poll.
- Case: the target name must match the live session name; `--parent`/argument values are used verbatim, never case-folded, and name lookup case-sensitivity is unverified.
- Whether spawn (`--parent <name> --follow`) can switch the skill on for a new task, so the user does not invoke it per session.
- How long the target's context may grow before it needs a restart; answers should stay short.
