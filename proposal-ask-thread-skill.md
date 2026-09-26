One skill for "ask another thread": turn the merged `ask-parent` into `ask-thread`, so a session can ask ANY named session for help, defaulting to its parent.
There must not be two skills that do the same thing.

## One skill, two ways in

- **Automatic (today's behaviour):** loaded by `mill-plan`, `mill-go-base`, `mill-quick` and `mill-start --auto`/`--orch` just before a halt, with `site`, `reason` and `actions`; returns `retry` / `approve` / `halt`.
  This stays exactly as it is, so the halt sites do not change behaviour.
- **Direct:** invoked as `/ask-thread [thread-name]` by the user, by spawn, or by another agent.
  The target is `thread-name` when given, otherwise `status.md` `parent_thread`.
  From then on the session sends its questions to the target in numbered batches (each question with the asker's own recommendation and the alternatives), takes the free-text reply (delivered as a message) as the decision, and continues instead of asking the user.
  Any question is allowed: there is no fixed answer set, no retry/approve/halt enum and no halt suffix.

Both go through the same send / wait / timeout machinery in `_ask_parent.py` and `millpy-ask-parent.py`.

## Reply protocol: a message, with a file as an optional attachment

The reply is ONE `SendMessage` back to the asker, not a mandatory file.

- Short answers ("what do I do, I am stuck") are delivered entirely in the message.
- Long answers (a review, a long list) may be written to a file by the answering thread, which then replies with a message saying it has answered and giving the path.
  The file is an attachment; the message is always the reply.
- The asker tells the target who to reply to in its first message: the asker's own session name.
  Scripts cannot read their own session name, so the agent takes it from `ListAgents` ("This session is ...") or derives it from the naming convention `<short>:<slug>:<phase>`.

Waiting must not depend on the unverified wake behaviour.
The asker waits with `Monitor` and a timeout, and may also poll a signal file as a safety net.
A reply message ends the wait.
If no message arrives, the timeout falls back (ask the user in direct mode, halt as today in automatic mode).
If it is later verified that a message wakes an idle asker, the file poll can be dropped.
Fallbacks in both: no target, `SendMessage` error (session not found), or no reply within the timeout -> ask the user directly (direct mode) or halt as today (automatic mode).

## Rename and scope

`ask-parent` is renamed `ask-thread` (the target is not always the parent).
References to update, from a grep:

- `plugins/mill/skills/ask-parent/SKILL.md` (moves to `ask-thread/`, loses "not invocable directly", gains the optional thread-name argument and the direct mode)
- `plugins/mill/scripts/_ask_parent.py`, `plugins/mill/scripts/millpy-ask-parent.py` (module and CLI names; `build_message` gets an open mode next to the action-list mode)
- the callers `mill-go-base/SKILL.md`, `mill-go-base/handoff.md`, `mill-go-base/holistic-review.md`, `mill-plan/SKILL.md`, `mill-quick/SKILL.md`, `mill-start/SKILL.md`
- `plugins/mill/docs/harness-tool-contracts.md`, `SKILLS.md`
- `plugins/mill/unit_tests/test-ask-parent.py`, `test-millpy-ask-parent.py`

Decide in discussion whether to keep `ask-parent` as a thin alias for one release; otherwise a plain rename.

## Open points for discussion

- Delivery, both directions: `harness-tool-contracts.md` says it is unverified whether a `SendMessage` wakes an idle peer session.
  Two things to test early: (1) a child's question reaches an idle target; (2) a reply message reaches an asker that is waiting in `Monitor`, or has ended its turn.
  The timeout bounds a missed message but does not fix it; decide from the test results whether the asker also needs a request file the target can poll, and whether the reply-file safety net stays.
- The target name must match the live session name; `--parent` and the argument are used verbatim, never case-folded, and name lookup case-sensitivity is unverified.
- Whether spawn (`--parent <name> --follow`) can switch direct mode on for a new task, so the user does not invoke it per session.
- How long a target's context may grow before it needs a restart; answers should stay short.
- The file-based `--orch` flow (`orch-wait` / `orch-review`) stays for now.
