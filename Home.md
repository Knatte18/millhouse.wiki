# Tasks

# Layer A

## **#014:** Add Go skill package (build, test, comments) [A]
[golang-skills] [ready-to-merge]

Create a golang/ skill plugin package matching the structure of the existing python/ and csharp/ packages. Should cover at minimum: build/test commands (go-build), comment conventions (go-comments), and testing conventions (go-testing). Implementer thread should study the python/ and csharp/ packages for structure and style before authoring.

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

# Done

## **#005:** Fix millpy-bg EXIT marker and implementer reliability
[millpy-bg-and-implement-fixes](proposal-millpy-bg-and-implement-fixes.md) [done]

Samler alle kjente feil i millpy-bg og millpy-implement: EXIT-markøren skrives ikke konsekvent (Windows/psmux), hardkodet 600s timeout, startup-race som krasjer første batch, og stuck-JSON sendt selv om commits lyktes. Implementer-tråden laster ned alle 7 GitHub-issues og løser dem samlet.

## **#006:** Fix infrastructure bugs across merge, wiki-daemon, config, plan, and cleanup
[mill-infra-bug-fixes](proposal-mill-infra-bug-fixes.md) [done]

Samler 8 infrastruktur-bugs: manglende _archive_tag.py i cache, ConnectionResetError/ConnectionRefusedError uten retry i wiki-daemon, --slug ikke videresendt i mill-start, merge-in-subagent som rapporterer success uten å fikse noe, manglende fase-flip i mill-plan, ukjent config-nøkkel for psmux.shell_path, og stale bash poll-loops i mill-cleanup. Implementer-tråden laster ned alle 8 GitHub-issues.

## **#007:** Revise mill-ghissues-to-tasks to present all at once
[revise-ghissues-to-tasks] [done]

Nåværende SKILL.md krever issue-for-issue interaksjon. Brukeren ønsker at skillen i stedet: (1) viser alle issues samlet med assistent-forslag til gruppering/folding, (2) ber om én samlet godkjenning, (3) oppretter tasks med issue-referanser i body slik at implementer-tråden kan laste ned dem via gh issue view. Antall tasks bør styres av naturlig gruppering — typisk 2-3 uavhengig av antall issues. Revider SKILL.md tilsvarende.

## **#008:** Fix millpy-bg EXIT marker missing on wrapper crash
[mill-bg-exit-marker](proposal-mill-bg-exit-marker.md) [done]

millpy-bg.py spawns a worker and should write [mill-bg] EXIT to the log when it finishes. If the wrapper process dies (or throws) after the worker exits but before writing EXIT, check_bg_status sees a dead PID with no EXIT marker and signals failure -- even though the worker completed successfully. Fix: wrap the EXIT-write in try/finally so it is always written. Optionally add a belt-and-suspenders fallback in the polling skill: if PID is dead but the review JSON is in the log, treat it as successful completion. Sources: #420

## **#009:** Replace subprocess dispatch with Claude Code Agent tool
[subprocess-to-agents](proposal-subprocess-to-agents.md) [done]

psmux-routed subprocess spawning is unreliable on Windows: EXIT markers go missing, wrapper PIDs die before flushing, and the skill polling loop has no safe fallback. Replace millpy-bg.py and all its call sites with Claude Code Agent-tool calls so background review and implement work is dispatched as inline subagents rather than subprocesses. Retire millpy-bg.py, _bg.py, and check_bg_status once all call sites are migrated.

## **#010:** Track _mill/briefs/ instead of gitignoring them
[track-task-briefs](proposal-track-task-briefs.md) [done]

Agent-dispatch prepare/finalize stages render briefs and agent responses to _mill/briefs/ (the prompts each sub-agent saw and its raw reply), but the directory is gitignored (.gitignore:40), so they are never committed and get discarded on /mill-cleanup. The rest of _mill/ (status.md, plan/, reviews/) is tracked on the task branch -- briefs are the odd exception. Track them too: drop the .gitignore line and have the dispatch flow commit briefs. Open question is size -- review briefs are ~100KB each because they bulk in reviewed source, which is likely why they were ignored originally; may want to track only the .out responses and non-review briefs.

## **#011:** Fix agent-dispatch prepare stage to emit namespaced subagent_type
[agent-dispatch-namespace-fix](proposal-agent-dispatch-namespace-fix.md) [done]

Every prepare stage (millpy-implement.py, millpy-review-code.py, millpy-review-plan.py, millpy-review-discussion.py, millpy-fix.py) emits a bare subagent_type (mill-implementer / mill-reviewer). The Agent tool only resolves the plugin-namespaced form (mill:mill-implementer / mill:mill-reviewer) and rejects the bare name. All recent mill-go agent-mode sessions hit this on every dispatch; the workaround is to manually prepend mill:. Also update mill-go SKILL.md Agent-mode dispatch section to require the description parameter.

## **#012:** Fix millpy-review-discussion to write briefs to the task worktree
[review-discussion-brief-path](proposal-review-discussion-brief-path.md) [done]

millpy-review-discussion prepare stage resolves project_root via resolve_hub_path() instead of Path.cwd() / the task worktree, causing briefs and .out files to land in the hub _mill/briefs/ rather than the task worktree. This causes cross-task collisions when two tasks run discussion reviews concurrently. All sibling CLIs (millpy-review-plan.py, millpy-review-code.py, millpy-implement.py) use the task worktree correctly.

## **#013:** Fix agent-pipeline reliability gaps in finalize/success contract
[agent-pipeline-reliability](proposal-agent-pipeline-reliability.md) [done]

Five distinct reliability gaps: (1) millpy-fix reports success without modifying code for a BLOCKING finding; (2) millpy-implement reports success with uncommitted working-tree changes; (3) millpy-review-discussion finalize envelope reports nit_count=0 with [NOTE] findings present; (4) millpy-implement/fix finalize reports worktree junctions (.portals, .wiki) as scope_violations on every run; (5) mill-plan leaves phase as plan-fix-rN after post-approval plan-fix, which mill-go phase gate does not recognize.
