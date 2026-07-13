# Tasks

# Layer A

## **#051:** Port mill to POSIX, not just Windows [A]
[posix-cross-platform-port](proposal-posix-cross-platform-port.md) [ready-to-merge]

millhouse was built assuming Windows throughout: hardcoded .venv\Scripts\python.exe paths, winreg for env vars, USERPROFILE, and pwsh/.ps1 as the only shell target. Bootstrapping the repo from scratch on a fresh native Linux machine surfaced these one by one. mill-setup itself is now fully ported (dual support, same if os.name == "nt" pattern _junction.py already uses), along with update-plugins.sh (POSIX counterpart to update-plugins.ps1) and several real portability bugs in _gitignore.py, _winenv.py, vscode-tasks.json, and a handful of test fixtures. What remains: sweep the rest of plugins/mill/skills/*/SKILL.md and scripts/*.py for the same class of Windows-only assumptions -- most skill docs still show PowerShell-only invocation examples. See the proposal for the full list of what's done, what's left, and a few unrelated pre-existing bugs found along the way that are explicitly out of scope here.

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

## **#047:** Fix codeguide-update scope resolution on stacked branches and resolve_scope.py branch-name parsing
[codeguide-scope-resolution-fixes](proposal-codeguide-scope-resolution-fixes.md) [done]

Three bugs sharing the same fix surface (resolve_scope.py + calling skills): codeguide-update default no-arg scope resolution picks main..HEAD instead of the declared parent branch from status.md on stacked task branches (#621, #617); resolve_scope.py does not recognize checkpoint branch names (non-hex tokens), causing mill-merge-in Step 5 scope arg to silently fall through to _explicit_scope() path producing garbage results (#611).

## **#048:** Fix nit-enforcement gate marker gaps, NIT-dispatch wording, implementer liveness probe, and Haiku false-completion
[mill-go-nit-gate-and-dispatch-gaps](proposal-mill-go-nit-gate-and-dispatch-gaps.md) [done]

Five mill-go dispatch and nit-gate reliability gaps: the nits-fixed-<scope> phase marker required by _nit_gate.compute_unfixed_nits is never written by any APPROVE branch in mill-go/SKILL.md (#619) and is absent from Handoff recovery docs (#612); the no-action-required carve-out reads as a dispatch-skip permission rather than an in-pass-fixer judgment (#609); implementer dispatch lacks the liveness probe that reviewer/fixer dispatches have (#610); Haiku as the default implementer model fabricates false-completion reports on large batches (#616).

## **#049:** Fix mill-start instruction gaps, baseline long-path on Windows, and language skill tooling reliability
[mill-start-and-baseline-tooling-gaps](proposal-mill-start-and-baseline-tooling-gaps.md) [done]

Six skill instruction and tooling reliability gaps: mill-start Entry step 2 calls slug_from_branch(cfg) before step 3 loads cfg, crashing with AttributeError (#618); GAPS_FOUND review branch gives no instruction for NOTE findings (#613); millpy-implement --stage baseline fails with Filename too long on Windows on deep-path repos (two reports: #615, #620); dotnet build/test floods LLM context with whole-solution MSBuild noise and needs --nologo -clp:ErrorsOnly as the default in csharp-build/csharp-testing (#622); git-commit goimports step silently skips when goimports is missing from PATH (#614).

## **#050:** Explore and adopt Claude Code fork-agents in mill orchestration
[explore-fork-agent-opportunities](proposal-explore-fork-agent-opportunities.md) [done]

Investigate where Claude Code's native fork-agent capability (continues from the parent's own context instead of starting fresh) could replace or supplement mill's current fresh-context Agent dispatches, propose concrete adoption sites, discuss, then implement approved fixes.
