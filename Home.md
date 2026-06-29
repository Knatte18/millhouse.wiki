# Tasks

# Layer A

## **#032:** Generalize mill-ghissues-to-tasks to fetch issues from a parameterized source repo [A]
[mill-ghissues-repo-param](proposal-mill-ghissues-repo-param.md)

mill-ghissues-to-tasks currently fetches issues from the active repo own origin. The LoomYard dogfood loop needs to pull issues from Knatte18/loomyard into the lyx mill-wiki via the same skill. Parameterize the source GitHub repo via a flag and/or mill config key, defaulting to the active repo own origin when unspecified; keep the existing fold-into-wiki write target unchanged.

## **#033:** Fix prepare-retry atomicity, partial-batch finalize routing, and envelope field parity [A]
[mill-pipeline-finalize-gaps](proposal-mill-pipeline-finalize-gaps.md) [active]

Four bugs in the implement and merge-in prepare/finalize pipeline: (1) prepare-retry does not commit its session/start_sha mutation, causing finalize to reject with a dirty-tree error on status.md (#563); (2) implement finalize returns stuck_type:verify on a partial-batch verify failure instead of stuck_type:transient/commits_made, because the verify gate runs before the completeness gate in all inferred-success paths (#570); (3) implement prepare emits a round field that implement finalize rejects as an unrecognized argument (#568); (4) merge-in-subagent prepare emits a session_id field that conflicts-mode finalize rejects as an unrecognized argument (#569).

## **#034:** Fix stale checkpoint safety, Go binary ephemeral allowlist, and bare agent-tier name trap [A]
[mill-scope-and-infra-gaps](proposal-mill-scope-and-infra-gaps.md) [active]

Three infrastructure and safety bugs: (1) mill-merge-in checkpoint creation silently fails when a stale checkpoint branch from a prior interrupted run already exists, leaving the rollback target pointing at the wrong commit and the run proceeding unsafely (#567); (2) clean_ephemeral_scope_violations does not recognize Go build artifacts (*.exe, *.test, bare main-package binaries) as ephemeral, treating them as blocking scope violations at Handoff (#571); (3) the agent/reviewer registry accepts bare haiku but rejects bare sonnet/opus with no up-front config-load validation, causing every dispatch to fail with Unknown reviewer until corrected (#565).

## **#035:** Add first-class Moves/Renames field to plan cards for rename-heavy batches [A]
[mill-plan-rename-moves](proposal-mill-plan-rename-moves.md) [active]

Plan cards express file moves as Creates: + Deletes: end-state only; implementers read this as write-from-scratch-then-delete, losing git rename detection and wasting tokens. mill-plan should add a Moves: field (old-to-new path pairs) for rename-heavy cards and require the git mv + surgical-edit mechanic in generated card text, so the implementer reads the mechanic as authoritative rather than inferring it (#572).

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

## **#014:** Add Go skill package (build, test, comments)
[golang-skills] [done]

Create a golang/ skill plugin package matching the structure of the existing python/ and csharp/ packages. Should cover at minimum: build/test commands (go-build), comment conventions (go-comments), and testing conventions (go-testing). Implementer thread should study the python/ and csharp/ packages for structure and style before authoring.

## **#015:** Fix millpy-implement.py finalize to accept (or not require) --session-id/--start-sha
[implement-finalize-session-id](proposal-implement-finalize-session-id.md) [done]

mill-go agent-dispatch step 5 instructs the Builder to pass --session-id and --start-sha to millpy-implement.py --stage finalize, but the implement CLI only accepts --stage and --agent-output -- every batch finalize errors with unrecognized arguments: --session-id (exit 2) on the documented happy path. The session_id is already persisted in status.md during prepare, so finalize reads it from there; the fix is either to add --session-id/--start-sha as accepted-but-ignored flags (CLI parity with millpy-fix.py), or to narrow the mill-go SKILL.md step-5 instruction to exclude the implement CLI.

## **#016:** Fix wiki push upstream, cleanliness gate, mojibake, container config, and stacked-branch finalize
[mill-infra-and-path-fixes](proposal-mill-infra-and-path-fixes.md) [done]

Six infrastructure bugs across different components: wiki push fails with no upstream branch on fresh clones where master lacks tracking config (#469); wiki daemon swallows WikiPushError and surfaces it as misleading WikiNotFoundError (#462); terminal cleanliness gate blocks mill-go Handoff on unrelated committed _mill/ files from a different task (#467); _review_common.parse_blocking_count emits a non-ASCII glyph that mojibakes on Windows cp1252 stdout (#475); _config.load_config silently skips the repo-layer mill-config.yaml in container/wts layout where hub_root does not hold the config (#470); mill-finalize PR cleanup deletes parent task tracked _mill/ when the base branch has its own _mill/status.md (#482).

## **#017:** Fix millpy-review-plan validator gaps and resolve_ref_paths path-doubling
[review-plan-and-ref-paths](proposal-review-plan-and-ref-paths.md) [done]

Three plan-review path and validation bugs: (1) the pre-review validator gate (_plan_validate) is silently skipped in agent dispatch mode -- millpy-review-plan.py only runs it in the full stage, but agent mode uses prepare + finalize and the skill doc claims it runs in both (#465); (2) the full-stage validator resolves plan_dir via a wiki-layout resolver that concatenates the slug to the plan_dir, producing slug._mill/plan instead of the real task path (#466); (3) resolve_ref_paths doubles the hub_relative_path prefix when the cwd is already the plan root subfolder, causing every referenced path to 404 in holistic code review (#471).

## **#018:** Fix batch-name sanitization (colon/slash on Windows) and implementer skill loading
[batch-name-and-skill-loading](proposal-batch-name-and-skill-loading.md) [done]

Three distinct gaps in mill-go batch handling: (1) a colon in a batch name creates an NTFS alternate data stream on Windows -- git add fails with did not match any files and the brief content is inaccessible from git history (#454); (2) a slash in a batch name is treated as a directory separator, causing FileNotFoundError in write_brief because the intermediate subdirectory is never created (#456); (3) mill-implementer sub-agents never load language/style skills (golang-comments, code-quality, etc.) because the brief template and agent definition reference no language skills -- Haiku implementers in particular do not self-detect the need to load them, leaving file-level comments, godoc, and other rules silently unenforced (#483).

## **#019:** Fix mill-ghissues-to-tasks to refuse fold-ins into done and deferred tasks
[ghissues-skill-fold-guard](proposal-ghissues-skill-fold-guard.md) [done]

The skill locked-phase guard only refuses fold-ins when the target task status is in {active, ready-to-merge, pr-pending}. It does not guard against done or deferred tasks, so the skill may propose appending Sources bullets to tasks that are already shipped or parked -- semantically wrong (a done task work is complete; adding fold-in bullets implies unfinished scope). The guard should also reject done and deferred targets. Issues already fixed and closed belong in the skipped bucket, not as fold-ins.

## **#020:** Fix nested mill layout paths, whole-repo formatter drift, and stacked-branch PR cleanup
[mill-external-repo-infra](proposal-mill-external-repo-infra.md) [done]

Four bugs that surface when mill is used on an external repo with a non-trivial layout: (1) resolve_task_path(_paths.resolve_git_root(), ...) returns git-root paths that don't exist when the mill project dir is nested below the git toplevel via hub_relative_path (#490); (2) millpy-review-discussion writes briefs to git-root _mill/ in nested layout while plan-review uses the nested project dir -- discussion-review brief path fix used Path.cwd() but cwd in these sessions is the git root, not the mill subdir (#484, #491); (3) the build/lint step runs a whole-solution formatter (e.g., dotnet format on the full .sln) instead of scoping to changed files, dirtying unrelated files that the cleanliness gate then causes the implementer to commit wholesale to the task branch (#493-A); (4) stacked tasks (parent != main) have no first-class path to a clean PR against a non-main parent -- mill-finalize falls through to direct-merge and git-pr hard-halts with no cleanup option (#493-B).

## **#021:** Fix unit test suite failures, spurious review warning, and implementer verify-gate gaps
[mill-test-and-implementer-reliability](proposal-mill-test-and-implementer-reliability.md) [done]

Five reliability and quality gaps in mill's internal tooling: (1) test-claude-sub.py contains a literal U+2192 arrow, failing the ASCII guard in test-guards.py -- run-all suite fails on every run (#486); (2) _review_common.py WorktreeSnapshotGuard never raises ReviewerOverstepError on git state mutation in clean-exit or inner-raise cases -- two TestWorktreeSnapshotGuard tests fail, pre-existing on main (#487); (3) parse_blocking_count fires a false-positive divergence warning on clean APPROVE reviews whose prose contains a severity keyword (e.g., GAPS_FOUND in the verdict line) without a matching ### [GAP] heading (#489); (4) millpy-implement.py --stage finalize trusts the implementer's self-reported JSON without re-running verify -- a false-success silently advances the batch when per-batch review is disabled (#488); (5) the haiku implementer weakens conformance tests (adds ExcludedPropertyNames entries, downgrades assertions) to satisfy verify rather than fixing the code -- then reports success (#492).

## **#022:** Fix nested-hub path resolution and SKILL.md vs shipped-API mismatches
[mill-nested-hub-and-skill-sync](proposal-mill-nested-hub-and-skill-sync.md) [done]

Six issues where mill code or SKILL.md text assumes a flat layout (worktree_root == git_root) or references a Python helper that was renamed/removed in the shipped plugin. Fixes span: mill-merge path setup and parent-branch status.md deletion (#497, #506); holistic crash-recovery hardcoding git_root/_mill (#496); plan-validate resolving paths from cwd instead of the mill-project root (#495); and two reports that mill-go step 2b documents _cleanliness.revert_out_of_scope_drift which does not exist -- the actual API is compute_new_dirt / compute_scope_violations (#504, #505).

## **#023:** Fix agent error recovery, implementer/review false-success contracts, VS Code watcher, and plan-validator Deletes
[mill-agent-and-implement-contracts](proposal-mill-agent-and-implement-contracts.md) [done]

Seven bugs and one enhancement spanning agent-mode error handling and implementer/review correctness: (1) no documented recovery when a reviewer/implementer Agent returns a raw API 500 before producing a verdict (#499, #502); (2) haiku implementer reports status:success and echoes the batch-start commit SHA without ever committing edits (#500); (3) millpy-review-discussion finalize reports nit_count=0 despite a [NOTE] finding (#503); (4) VS Code file-watcher follows .portals junctions into every other worktree _mill/ and holds directory handles that prevent git worktree remove after cleanup -- fix: seed files.watcherExclude for .portals/.wiki/.active in .vscode/settings.json (#498); (5) _plan_validate all-files-touched check requires Deletes paths in the overview, contradicting template and SKILL.md which say All Files Touched = Edits union Creates only (#494); (6) holistic fix briefs cite only the specific files the reviewer mentioned rather than sweeping the whole tree for the pattern (#501).

## **#024:** Fix nested-junction teardown, Windows verify gate in merge-in, and review-plan --round threading
[mill-junction-and-agent-gaps](proposal-mill-junction-and-agent-gaps.md) [done]

Three bugs: (1) _junction.strip_all_in_worktree scans only the worktree root, misses junctions placed at <worktree>/<hub_relative_path>/ in nested-hub repos -- mill-cleanup reports WorktreeLockedError and leaves live .wiki junctions that wipe wiki/.git on manual rm -rf (#510, confirmed data-loss on 2026-06-17); (2) millpy-merge-in-subagent.py verify-fix and post-verify paths use subprocess.run(..., shell=True) which routes through cmd.exe on Windows and cannot parse the mandated PYTHONPATH= env prefix -- same root cause as the fix already applied to _implementer_common._run_verify_gate in bd35e83c (#508); (3) millpy-review-plan.py --stage finalize requires --round but mill-plan SKILL.md agent-mode dispatch does not document threading it from the prepare envelope -- fix: make finalize auto-discover the round symmetrically with prepare, or add an explicit threading note to the SKILL (#507).

## **#025:** Fix config unknown-key warning on git namespace and commit _mill/briefs/ after dispatch
[mill-config-and-brief-gaps](proposal-mill-config-and-brief-gaps.md) [done]

Two small gaps: (1) _mill/briefs/ files (agent prompts and .out responses written by prepare/finalize dispatch stages) are no longer gitignored (track-task-briefs removed the .gitignore line) but the dispatch flow never runs git add on them -- they sit untracked and are lost on mill-cleanup. Fix: add a brief-commit step in the finalize path of each dispatch CLI (millpy-implement.py, millpy-review-{plan,code,discussion}.py, millpy-fix.py). (2) _config.py validator fires [config] unknown key: git (in merged config) on every config load even though git.parent-branch is a valid key consumed by the git-pr skill -- the git namespace is simply not registered in the schema. Fix: register git as a known top-level namespace (#511).

## **#026:** Fix agent-dispatch cwd guard, implementer self-termination, and false-success contracts
[mill-implementer-and-dispatch-quality](proposal-mill-implementer-and-dispatch-quality.md) [done]

Six issues in the agent-dispatch implementer pipeline: (1) two overlapping reports that stage CLIs crash with a raw ValueError when invoked from git-root cwd instead of the task hub dir on nested-hub repos -- fix: resolve hub cwd-independently from config (#514, #520); (2) mill-implementer subagent self-terminates after the first per-card commit and omits the required JSON report, forcing multiple Builder re-dispatches (#521); (3) implementer reports success while leaving in-scope files uncommitted, which the cleanliness gate then blocks (#516); (4) haiku implementer violates plan shared-decisions and equivalence guardrail (added git remote set-url, silently dropped tests) but reports success because verify is green (#519); (5) add a one-line note to mill:workflow that harness file-memory (memory/ dir) is ephemeral in task worktrees and lost on mill-cleanup -- durable notes belong in CLAUDE.md or _codeguide/ (#522).

## **#027:** Fix nit-enforcement gate, Windows verify false-positive, reviewer oscillation, and scope-violation handling
[mill-review-and-verify-quality](proposal-mill-review-and-verify-quality.md) [done]

Four review and verify quality gaps: (1) the mill-go Handoff has no structural gate preventing orchestrators from skipping the always-fix-nits pass -- prose-only rule was overridden, causing NIT escalation to BLOCKING in a later round (~3 extra rounds wasted) (#515); (2) Windows temp-file cleanup race in go test causes non-zero exit despite all packages printing ok -- the verify classifier keys on exit code and fires false stuck:verify (#517); (3) holistic reviewer oscillated a settled non-blocking NIT to BLOCKING with no new information, producing an unpassable in-process test (spawnPush under go test is the test binary, not lyx) before manual revert and re-APPROVE (#518); (4) -cover verify writes coverage.out to the repo root outside task scope -- the millpy-fix holistic path surfaces scope_violations in JSON but mill-go documents no prescribed action, leaving the artifact requiring manual cleanup (#523).

## **#028:** Fix pre-existing unit-test failures, CRLF cleanliness false-positive, and review false-BLOCKING on Go
[mill-unit-test-and-signal-accuracy](proposal-mill-unit-test-and-signal-accuracy.md) [done]

Seven test-suite and false-positive signal bugs: four pre-existing unit-test failures on main -- constant rev-parse HEAD mock trips the no-content-commit guard in test-millpy-fix and test-agent-mode-dispatch (#525), holistic review brief resolves to hub_root instead of task dir in test-review-cli (#526), reviewer-overstep guard fires on benign fast-forward HEAD movement in test-review-guard (#527), review-plan/review-discussion finalize do not enforce --round in test-review-finalize (#528); _warn_if_prose_diverges in _review_common overcounts NITs by matching the substring in prose bodies, producing spurious divergence warnings on valid reviews (#524); revert_out_of_scope_drift uses git status --short which reports CRLF-normalized files as M-status on Windows, causing false cleanliness-gate blocks (#533); plan-reviewer demands PYTHONPATH= verify prefix on Go/C# projects where CLAUDE.md explicitly limits the requirement to Python-only (#536).

## **#029:** Fix spawn lifecycle integrity, agent-mode async assumption, merge-in conflicts, and pre-existing failure validation
[mill-spawn-and-workflow-integrity](proposal-mill-spawn-and-workflow-integrity.md) [done]

Six workflow integrity and lifecycle gaps: mill-abandon and mill-cleanup leave origin/<slug> on the remote, blocking re-spawn with non-fast-forward; the multi-select spawn picker can claim tasks the user never selected (#543); [s] spawn-ready status referenced in mill-groom and millpy-spawn/claim CLI help is not recognised as pickable in spawn/claim code, making marked tasks silently unspawnable (#544); mill-go SKILL.md states the Agent tool is synchronous but in practice it returns asynchronously via task-notification (#537); merge-in-subagent conflict resolution picks one branch wholesale when each side edits non-overlapping parts of the same region, silently discarding the other side (#540); per-batch verify never re-runs earlier batches after a shared test-helper is edited, allowing cross-package regressions to slip through undetected (#541); implementer brief does not require verifying a pre-existing failure claim against the parent branch before emitting stuck:verify, letting in-task regressions be mislabeled as pre-existing (#542).

## **#030:** Fix implement finalize correctness: mid-batch stop recovery, commit-count guard, and empty-commit detection
[mill-implement-finalize-gaps](proposal-mill-implement-finalize-gaps.md) [done]

Five implementer-finalize and mid-batch reliability bugs: (1) when a sub-agent implementer stops mid-batch with a non-error, non-JSON message (clean turn exhaustion), mill-go dispatches stuck-logic instead of re-prompting the same agent session to continue -- the skill needs a documented resume-on-clean-mid-work-stop path (#545, #560, two separate occurrences confirming fix did not land); (2) the commits-vs-cards guard in millpy-implement --stage finalize fires a false stuck:transient for legitimate shared-file cards (two cards editing the same file produce one commit, failing the commits >= cards check) and always fails on fresh retry because prepare resets start_sha to current HEAD, counting retry commits against the full card count (#548); (3) implementer sub-agent deliberates one-commit-per-card rules for shared-file cards, exhausts turn budget debating whether to make an empty commit, and stops without the required final JSON report -- brief needs explicit guidance: one combined commit is acceptable for cards that touch the same file, never create empty commits (#549); (4) millpy-implement --stage finalize accepts a success report whose commit_sha equals the batch-start start_sha, meaning the implementer ran verify in-tree without ever committing -- the cleanliness gate then reverts the uncommitted work as out-of-scope drift, and the batch is approved empty (#557).

## **#031:** Fix review finding-count parser, nested-layout brief path, verify cwd, process leaks, and missing done-gate
[mill-verify-and-layout-gaps](proposal-mill-verify-and-layout-gaps.md) [done]

Five verify and layout bugs: (1) millpy-review-code --stage finalize counts blocking_count/nit_count by scanning for markdown headings, missing findings when the reviewer emits a YAML findings: list -- verdict parses correctly but counts are 0, breaking any skill that gates on count (#552); (2) millpy-review-discussion --stage prepare writes brief_path under git-root _mill/briefs/ instead of the project root (resolve_hub_path) in nested-hub layouts -- the brief never lands where the Handoff expects it (#553); (3) millpy-implement --stage finalize re-runs batch verify from hub cwd but the plan uses git-root-relative paths; the implementer agent adapts its cwd while the deterministic finalize does not, producing MSB1009 false stuck:verify (#554); (4) repeated dotnet test verify runs leak orphaned testhost/build-server processes on Windows that hold file locks, making subsequent verify runs false-fail with locked transient errors (#556); (5) mill-go has no repo-wide test gate before marking done -- holistic review can APPROVE while go test ./... is red, because per-batch verify scopes miss packages outside the touched paths (#561).
