# Tasks

# Layer A

## **#057:** Wiki daemon error-log leak and stale plugin-cache config validation produce misleading noise [A]
[mill-background-noise-and-stale-config](proposal-mill-background-noise-and-stale-config.md) [active]

The daemon's top-level empty-payload JSONDecodeError guard is fixed, but the same stderr line still leaks through the outer generic except-Exception handler at ERROR severity from several different call paths (review prepare, implement finalize, review-discussion prepare) -- reproduced live repeatedly. Separately, _config.resolve_plugin_template_path still reads the installed plugin cache with no dev-checkout override, so warn_unknown_keys false-positives on config keys that landed in the worktree's own template but not yet in the cached one.

## **#059:** mill-plan review severity counting and validation schema gaps [A]
[mill-plan-review-validation-gaps](proposal-mill-plan-review-validation-gaps.md)

parse_blocking_count only recognizes BLOCKING/NIT -- MAJOR/MINOR and MEDIUM/HIGH severity labels are invisible to both counters, so mill-plan's step 4c auto-approves rounds containing real compile breaks as if cosmetic-only. Separately, _plan_validate._REQUIRED_CARD_FIELDS unconditionally requires Commit, with no `none` literal accepted the way Edits/Creates/Deletes/Moves already allow, so a verification-only card can't be expressed.

## **#060:** Skill doc/table accuracy gaps across mill-groom, mill-start/mill-plan, and implementer-brief [A]
[mill-skill-docs-and-tooling-accuracy](proposal-mill-skill-docs-and-tooling-accuracy.md) [active]

mill-groom's Entry checks still verify the stale .millhouse/wiki/ junction path instead of .wiki. mill-start's Agent-mode dispatch section never names the --agent-output flag that millpy-review-discussion.py --stage finalize unconditionally requires. Neither implementer-brief.md nor python-build/SKILL.md mentions uvx for ephemeral lint invocations, risking an accidental uv add mutation. mill-start's step 4b appends phase discussion-fix-rN on a fix-round loop-break, but mill-plan's entry table has no row for it, leaving an interrupted task stuck with no recognized entry point.

## **#061:** Batch review/verify pipeline doesn't account for cross-batch state changes [A]
[mill-review-verify-pipeline-state-gaps](proposal-mill-review-verify-pipeline-state-gaps.md) [active]

millpy-review-code.py's holistic prepare discards the sources half of compute_moves_union()'s return value instead of merging it into deletes_union as the helper's own docstring requires, so a Context ref pointing at a batch's pre-move path hard-fails resolve_ref_paths once a later batch has moved it away. _plan_dag.iter_batch_verifies() unconditionally walks every batch in topo order with no notion of a later batch reverting an earlier one's target, so millpy-fix.py's holistic finalize replays a now-deleted build target's verify command and fails. mill-merge-in's Step 4 calls that same iter_batch_verifies() with no phase/implementation gate, so invoking merge-in before any batch is implemented dispatches a vacuous verify-fix.

# Layer B

## **#058:** mill-go CLI dispatch robustness, wiki-RPC stalls, and briefs_dir path-resolution gaps [B]
[mill-go-cli-dispatch-and-path-gaps](proposal-mill-go-cli-dispatch-and-path-gaps.md)
Depends on: #057, #061

millpy-implement.py's default stage still falls through to subprocess/psmux dispatch with no dispatch==agent guard, hanging bare invocations to the Bash tool timeout. mill-go's Resume section for state=running resets to a fresh batch start with no partial-commit check. Every review CLI's prepare() round-trips through the wiki daemon's _dispatch() retry loop (4x30s + backoff, ~134s worst case) via find_active_slug/load_task_title, which is the real root cause behind several independently-diagnosed ~2min hang reports; the daemon's single-threaded accept loop also serializes concurrent callers, which one report misdiagnosed as a stale lock. resolve_hub_path's fallback still escapes to the main worktree instead of the local task worktree at 5 remaining briefs_dir call sites.

# Layer C

## **#062:** Agent-tool dispatch discards the effort tier already encoded in mill-agents.yaml (opushigh/opusmedium/opusmax) [C]
[mill-agent-dispatch-effort-tier-not-forwarded](proposal-mill-agent-dispatch-effort-tier-not-forwarded.md)
Depends on: #058

Under dispatch: agent, mill-go SKILL.md step 3 explicitly documents that the resolved reviewer/implementer spec effort field (e.g. opushigh -> high, opusmedium -> medium, opusmax -> max, from mill-agents.yaml) has no corresponding Agent-tool call parameter to forward it to -- the Agent tool call only takes subagent_type, model, prompt, and optionally isolation. This is called out as a documented, intentional gap, not a silent one, but it means every dispatch actual reasoning effort is whatever the invoking session default is (or whatever the mill-implementer.md / mill-reviewer.md agent definitions default to), regardless of which alias (opushigh vs opusmedium vs opusmax vs sonnethigh vs sonnetmax) mill-config.yaml roles.*.reviewer / roles.implementer.model actually names.

Confirmed via Claude Code own sub-agent documentation (code.claude.com/docs/en/sub-agents.md): subagent definition frontmatter DOES support an effort key (low/medium/high/xhigh/max) that overrides the session default per subagent-type when spawned via the Agent tool -- this is a real, usable mechanism, just not wired up. Fix direction: either (a) maintain per-effort-tier agent definition files (e.g. mill-reviewer-high.md, mill-reviewer-medium.md, mill-reviewer-max.md, each with a fixed effort: in frontmatter) and have mill-go SKILL.md step 3 pick subagent_type based on the resolved spec effort field instead of always using mill:mill-reviewer, or (b) some other mechanism that actually threads mill-agents.yaml per-alias effort tier through to the spawned subagent instead of silently dropping it. Same gap applies to mill-implementer.md for roles.implementer.model / roles.fixer.model tiers.

## **#063:** Agent-tool dispatch discards the effort tier already encoded in mill-agents.yaml (opushigh/opusmedium/opusmax) [C]
[mill-agent-effort-gap](proposal-mill-agent-effort-gap.md)
Depends on: #058

Under dispatch: agent, mill-go SKILL.md step 3 explicitly documents that the resolved reviewer/implementer spec effort field (e.g. opushigh -> high, opusmedium -> medium, opusmax -> max, from mill-agents.yaml) has no corresponding Agent-tool call parameter to forward it to -- the Agent tool call only takes subagent_type, model, prompt, and optionally isolation. This is called out as a documented, intentional gap, not a silent one, but it means every dispatch actual reasoning effort is whatever the invoking session default is (or whatever the mill-implementer.md / mill-reviewer.md agent definitions default to), regardless of which alias (opushigh vs opusmedium vs opusmax vs sonnethigh vs sonnetmax) mill-config.yaml roles.*.reviewer / roles.implementer.model actually names.

Confirmed via Claude Code own sub-agent documentation (code.claude.com/docs/en/sub-agents.md): subagent definition frontmatter DOES support an effort key (low/medium/high/xhigh/max) that overrides the session default per subagent-type when spawned via the Agent tool -- this is a real, usable mechanism, just not wired up. Fix direction: either (a) maintain per-effort-tier agent definition files (e.g. mill-reviewer-high.md, mill-reviewer-medium.md, mill-reviewer-max.md, each with a fixed effort: in frontmatter) and have mill-go SKILL.md step 3 pick subagent_type based on the resolved spec effort field instead of always using mill:mill-reviewer, or (b) some other mechanism that actually threads mill-agents.yaml per-alias effort tier through to the spawned subagent instead of silently dropping it. Same gap applies to mill-implementer.md for roles.implementer.model / roles.fixer.model tiers.

# Someday

## **#000:** Autonomous orchestrator pipeline
[mill-orchestrator](proposal-mill-orchestrator.md)

Split the pipeline. Thread A (Opus) writes discussion.md and exits. Thread B (Sonnet) is a pure orchestrator: spawns subagents per phase, reads only JSON verdicts, never reads source files. Planning becomes a separate Opus subagent.

## **#001:** Autonomous claim-to-merge wrapper (mill-autorun)
[mill-autorun](proposal-mill-autorun.md)

Operator-facing skill that wires Thread A (mill-start, Opus) to Thread B (orchestrator from #0). One-shot pipeline from claim to merge, ~50 lines of glue. Depends on #0.

## **#002:** Handler/cluster reviewer
[cluster-reviewer](proposal-cluster-reviewer.md)

Add `_reviewer_cluster.py`: N parallel single-reviewers share a cached-content upload; a handler aggregates their outputs into one verdict. Builds on `_llm_gemini.py` so Flash can be a worker.

## **#003:** Add Ollama as a local LLM provider for Mill implementation
[implementer-ollama](proposal-implementer-ollama.md)

Add Ollama as a local LLM backend for the implementer. Generic `_llm_ollama.py` + per-machine `base_url` override so GPU-less workstations can point to a shared inference host.

## **#004:** Route Gemini reviews through subscription quota, not API key
[gemini-subscription-billing](proposal-gemini-subscription-billing.md)

Route Gemini reviews through the Google One Premium subscription (via Gemini CLI / OAuth) instead of pay-per-token API key — or document why it can't be done.
