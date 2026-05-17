# Tasks

## ⚠ Wiki/config.yaml er delt resource

Wiki er et separat repo som oppdateres fortløpende — pushes til wiki er øyeblikkelig live på alle maskiner. Plugin-kode, derimot, deploys per-maskin via `update-plugins.ps1`. Tasks som endrer schemaen på `wiki/config.yaml` (rename keys, restrukturere blokker, fjerne keys andre kode leser) MÅ enten:

- **Kjøres alene (egen layer)** — ingen parallelle tasks som leser samme config
- **OG bruke backwards-compat-rollout:** Implementer kode som leser BÅDE gammel og ny schema (med ny som kanonisk hvis tilstede). Squash til main + deploy på alle maskiner FØRST. Først DA flip wiki til ny schema. Cleanup-commit som fjerner gammel-schema-fallback kommer senere.

Fanget etter at task 34 ble pushet til wiki uten matching main-deploy 2026-05-09 og blokkerte alle parallelle worktrees med `KeyError: 'review'`.

---

# Layer A (parallel)

## 64 (A) — Small infra fixes batch 9
[[mill-misc-fixes-9]](proposal-mill-misc-fixes-9.md)

Config-load warnings, review-code error handling, subprocess log verbosity, test helper layout, mill-go SKILL.md bugs, reviewer hallucination, rounds=0 misleading error, wiki health-check obsolete premise.
- Sources: #320 — _config: warns 'unknown key: hub_relative_path' but key is documented in CLAUDE.md
- Sources: #321 — mill-plan: pre-quoted TASK_TITLE token produces literal quotes in plan-overview.md H1 heading
- Sources: #322 — mill-go: SKILL.md step 3 calls load_config with wrong arg order (wiki_path instead of worktree_root)
- Sources: #323 — plan-review: reviewer hallucinates corruption in review-discussion.md template across rounds
- Sources: #324 — _config.load_config: spurious 'unknown key: hub_relative_path' warning on every invocation
- Sources: #325 — _test_helpers._make_task_worktree layout incompatible with resolve_wiki_path
- Sources: #326 — review-code holistic reviewer hallucinated identical BLOCKING three rounds without re-reading file
- Sources: #327 — millpy-review-code: rounds=0 raises misleading 'Round 1 exceeds max 0' instead of skipped/disabled
- Sources: #328 — mill-go wiki health-check has obsolete premise after config migration
- Sources: #329 — _config warn_unknown_keys: hub_relative_path and pipeline.autonomous_mode flagged as unknown despite being consumed
- Sources: #330 — _review_common.load_config: crashes with NoneType when mill-config.yaml has bare 'roles:' key
- Sources: #331 — _config.load_config: spurious '[config] unknown key: hub_relative_path' warning on every script invocation
- Sources: #332 — Pre-existing unit test failures on main: test-vscode-processes.py and test-review-common.py
- Sources: #333 — mill-go holistic: no recovery when reviewer subprocess exits without writing review file
- Sources: #334 — Reviewer hallucination not caught by sandbox-guard
- Sources: #335 — _llm_claude._build_argv: empty allowed_tools drops --allowedTools, defeating sandbox
- Sources: #336 — worktree_snapshot_guard: exception inside block short-circuits the after-snapshot check
- Sources: #337 — _wiki.write_commit_push: confusing empty-stderr error when set_phase_at is a no-op
- Sources: #338 — millpy-review-code.py: bare stderr exit instead of verdict:ERROR envelope on parse failure
- Sources: #339 — _subprocess_util: log output is too verbose, clutters orchestrator logs

## 57 (A) — Move config.yaml and agents.yaml from wiki to hub worktree
[[config-move-to-hub]](proposal-config-move-to-hub.md) [done]

Wiki should contain only task state (Home.md, proposal-*.md). config.yaml and agents.yaml move to a committed location in the hub worktree, so concurrent machines never conflict on config during task runs. Config changes become ordinary git commits on the main branch.

## 63 (A) — Reviewer tool-sandbox: git snapshot guard + fix --allowedTools
[[review-sandbox-guard]](proposal-review-sandbox-guard.md) [done]

Bulk-mode reviewer violated its no-edit contract in plan-review rounds 4/5: `--allowedTools ''` silently enables full tool access, reviewer used Edit/Write/Bash and made git commits. Three-part fix: (1) git snapshot guard in `_review_plan.py`/`_review_code.py`/`_review_discussion.py` — snapshot HEAD before/after LLM call, raise `ReviewerOverstepError` if changed; (2) fix tool-sandbox argv in `_llm_claude.py` — skip `--allowedTools` when empty, add `--disallowedTools Edit,Write,Bash,NotebookEdit`; (3) prepend read-only reviewer identity to all `templates/review-*.md`.
- Sources: #310 — plan-review reviewer made auto-commits instead of producing review file (rounds 4/5 broke parse_verdict)

## 62 (A) — mill-go: self-modifying repo + absent worktree venv silently uses stale scripts
[[self-modifying-repo-venv]](proposal-self-modifying-repo-venv.md) [done]

When a millhouse task edits plugin scripts AND their consumed wiki schema in the same branch, mill-go's holistic review falls back to the cache's old code (venv absent) and crashes on the new schema. Triggered twice: `implementer-model-config` (agents.yaml rename) and `config-env-interpolation` (_reviewers.py + agents.yaml extends: schema). Fix: mill-go Step 0 SKIP branch auto-runs `uv sync --project plugins/mill` when the worktree plugin dir exists but venv is absent, instead of printing a hint and continuing with stale code.
- Sources: #299 — mill-go: self-modifying repo + absent worktree venv causes holistic review to silently use stale cache scripts
- Sources: #313 — mill-go: self-modifying repo with edits to both _reviewers.py and wiki/agents.yaml breaks holistic review because parent PLUGIN_ROOT runs stale code

## 61 (A) — Review pipeline fixes (avhenger av 60)
[[mill-review-pipeline-fixes]](proposal-mill-review-pipeline-fixes.md) [active]

Bugs i review-subsystemet: review-filnavn bruker lokal tid og feil prefix (holistic vs. code), parse_verdict feiler ved prose-preamble, millpy-review-discussion skriver til feil hub-sti i subdirectory-oppsett, .ipynb-bulker inkluderer output-celler, mill-go mangler rate-limit-fallback og EXIT1+no-JSON-branch for holistic.
- Sources: #300 — mill-go: holistic review EXIT 1 with no JSON line has no handling branch in skill instructions
- Sources: #306 — millpy-review-discussion writes review file to git_root/_mill/reviews instead of hub_path/_mill/reviews (wrong base in subdirectory-hub layout)
- Sources: #308 — review bulker includes raw .ipynb (output cells blow prompt past context limit)
- Sources: #315 — millpy-review-code: parse_verdict fails when bulk reviewer prepends prose summary
- Sources: #316 — millpy-review-code: holistic review filename uses '-holistic-review-' instead of '-code-review-'
- Sources: #317 — review file naming uses local time, not UTC
- Sources: #319 — mill-go: no auto-fallback when holistic reviewer hits rate-limit

## 60 (A) — Branch/slug/claim fixes
[[mill-branch-slug-fixes]](proposal-mill-branch-slug-fixes.md) [done]

Bugs i slug-resolusjon, branch-naming og oppstart av review-subprosesser: slug_from_branch hard-failer på prefix-mismatch selv om slug finnes i Home.md, review-scripts eksiterer uten JSON ved startup-feil, millpy-implement pusher stale branch, millpy-claim adderer extra slash, mill-plan mangler cwd-validering før millpy-bg-launch.
- Sources: #297 — slug_from_branch: review scripts crash when branch lacks configured prefix
- Sources: #298 — mill-plan: no handler when review subprocess exits without producing JSON
- Sources: #301 — millpy-implement: push uses stale branch from status.md, fails silently after branch rename
- Sources: #302 — _marker.slug_from_branch: hard-fails on prefix mismatch even when slug exists in Home.md
- Sources: #304 — millpy-claim.py: branch_name construction inconsistent with mill-spawn (adds extra slash)
- Sources: #312 — mill-plan: bash cwd mismatch silently fails first millpy-bg launch in Windows VS Code

## 59 (A) — Small infra fixes batch 8
[[mill-misc-fixes-8]](proposal-mill-misc-fixes-8.md) [done]

Helper-API-shape, SKILL.md-feil, test-bug på Windows, marketplace-config og merge-in conflict resolver: `_status` missing `read()` (#295); `_paths.resolve_git_root` no optional start arg (#296); `_plan_validate` missing per-batch depends-on cross-check (#303); test-vscode-processes posix mock fails on Windows (#305); CLAUDE_PLUGIN_ROOT pointing at dev repo on directory-source marketplace (#307); mill-start GAPS_FOUND branch doesn't commit review files (#309); mill-go SKILL.md contradictory mill-receiving-review load instruction (#311); merge-in subagent ignores task intent on modify/delete conflicts (#314); _setup.create_hub_links cwd-based git_root (already fixed in main, #318).
- Sources: #295 — _status: missing read() function leaves callers guessing the API
- Sources: #296 — _paths.resolve_git_root: takes no args but callers expect an optional start path
- Sources: #303 — _plan_validate: missing check for per-batch depends-on mismatch with overview DAG
- Sources: #305 — test-vscode-processes.py: posix_parser_basic fails on Windows main -- find_open_vscode_paths returns 0 items when os.name mocked to posix
- Sources: #307 — directory-source marketplace points CLAUDE_PLUGIN_ROOT at dev repo, not installed cache
- Sources: #309 — mill-start: GAPS_FOUND branch doesn't commit review files
- Sources: #311 — mill-go SKILL.md: contradictory mill-receiving-review load instruction in Builder flow
- Sources: #314 — millpy-merge-in-subagent: naive conflict resolver ignores task intent on modify/delete
- Sources: #318 — _setup.create_hub_links: uses cwd-based git_root for config lookup, breaks unit tests (already fixed in main)

---

# Layer D (isolated — run alone)

## 58 (D) — Activate psmux-based claude subprocess routing
[[claude-psmux-activate]](proposal-claude-psmux-activate.md)

Den forrige tasken `claude-p-wrapper` bygde infrastrukturen (`_psmux.py`, `_psmux_capture.py`, `millpy-claude-sub.py`) men aktiverte den ikke. `_llm_claude.py` kaller fortsatt `cmd /c claude -p` direkte. Denne tasken legger til `llm.claude.via_psmux` config-toggle (default `false`), wire opp `_llm_claude._invoke()` til å rute via `millpy-claude-sub.py` når flagget er `true`, og avklarer `session_id`/`resume`-semantikk i psmux-stien. Per-maskin opt-in via `.millhouse/config.local.yaml` så maskiner uten psmux installert fortsatt fungerer.

## 30 (D) — Autonomous orchestrator pipeline
[[mill-orchestrator]](proposal-mill-orchestrator.md)

Major redesign of post-discussion pipeline: Thread A (Opus) handles user discussion, Thread B (Sonnet) is a pure orchestrator that spawns subagents and reads short JSON verdicts. Adds a Planner subagent and a blocked-flow with resumable restart. Run isolated on top of cleaned-up infrastructure (paths, registry, helpers from Layers A-C).

## 48 (D) — Autonomous claim-to-merge wrapper (mill-autorun)
[[mill-autorun]](proposal-mill-autorun.md)

Tynn operator-facing skill som lukker det siste manuelle gapet mellom Thread A (mill-start --auto, Opus) og Thread B (orchestrator, Sonnet) etter task 30. Operator kjører `/mill-autorun [--slug X]`, skillet spawner Thread A som skriver discussion.md og termineres, deretter spawner Thread B som driver hele plan/implement/review/merge/self-report-loopen autonomt. Return til operator når Home.md viser `[done]` (eller `[pr-pending]` / blocked). ~50 linjer Python + SKILL.md. Venter på task 30 — 30's Thread B må designes med programmatisk invokasjon i tankene (ingen interaktive prompts inne i autonomous-loopen, halt-paths må commit `blocked_reason` til status.md). Ikke en daemon (det er task 16 mill-autofix sitt scope) — one-shot pipeline.

---

# Layer Z (laveste prioritet)

## 13 (Z) — Handler/cluster reviewer
[[cluster-reviewer]](proposal-cluster-reviewer.md)

Add `_reviewer_cluster.py` per task 34's cluster shape: N parallel single-reviewers share a cached-content upload, a handler aggregates their outputs into one verdict. Builds on 31's `_llm_gemini.py` so Gemini Flash can be a worker. Foldet inn: **#255** reviewers.yaml mangler default cluster-entry — Flash/Medium i single+bulk-modus rubber-stamper holistic review; add `g25flash_cluster` entry med 3 workers + sonnetmedium handler, og advar mot single+bulk Flash for holistic roles.

## 54 (Z) — Add Ollama as a local LLM provider for Mill implementation
[[implementer-ollama]](proposal-implementer-ollama.md)

Mill plans are detailed enough for a smaller local model to follow step by step. This task adds Ollama as a second LLM backend: a generic _llm_ollama.py provider (model + base_url from config), an _implementer_ollama.py, and a startup utility to launch ollama serve and pre-load the model. The base_url defaults to localhost:11434 but is overridable per machine in config.local.yaml, so workstations without a GPU can point to the shared RTX-5090 inference host on the LAN.

## 53 (Z) — Route Gemini reviews through subscription quota, not API key
[[gemini-subscription-billing]](proposal-gemini-subscription-billing.md)

Mill's _llm_gemini.py bills per token via API key, but the operator has a Google One AI Premium subscription covering Gemini Advanced at flat rate. The official Gemini CLI authenticates via OAuth and draws from the subscription quota instead. This task investigates whether mill can route Gemini calls through the CLI or OAuth to avoid per-token cost -- or documents why it is not possible.
