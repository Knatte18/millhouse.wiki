# Tasks

## ⚠ Wiki/config.yaml er delt resource

Wiki er et separat repo som oppdateres fortløpende — pushes til wiki er øyeblikkelig live på alle maskiner. Plugin-kode, derimot, deploys per-maskin via `update-plugins.ps1`. Tasks som endrer schemaen på `wiki/config.yaml` (rename keys, restrukturere blokker, fjerne keys andre kode leser) MÅ enten:

- **Kjøres alene (egen layer)** — ingen parallelle tasks som leser samme config
- **OG bruke backwards-compat-rollout:** Implementer kode som leser BÅDE gammel og ny schema (med ny som kanonisk hvis tilstede). Squash til main + deploy på alle maskiner FØRST. Først DA flip wiki til ny schema. Cleanup-commit som fjerner gammel-schema-fallback kommer senere.

Fanget etter at task 34 ble pushet til wiki uten matching main-deploy 2026-05-09 og blokkerte alle parallelle worktrees med `KeyError: 'review'`.

---

# Layer A (parallel)

## 65 (A) — Config-load og mill-go helse-sjekk etter config-migrasjon
[[mill-config-load-fixes]](proposal-mill-config-load-fixes.md) [done]

Etter config-move-to-hub-migrasjonen emitterer nesten hvert mill-script en `[config] unknown key: hub_relative_path`-advarsel. Årsaken er at `_config.warn_unknown_keys` ikke kjenner til `hub_relative_path` (en per-maskin nøkkel som skrives av mill-setup, ikke del av schema). `pipeline.autonomous_mode` er en annen nøkkel som brukes internt men ikke er registrert i schema — samme feil. En separat bug krasjer `_review_common.load_config` med `NoneType`-feil når `mill-config.yaml` har en naken `roles:`-nøkkel uten understruktur. mill-go sin wiki-helsesjekk antar at `wiki/config.yaml` finnes, men den er nå slettet — sjekken er utdatert og bør oppdateres til å sjekke `mill-config.yaml` i stedet.
- Sources: #320 — _config: warns 'unknown key: hub_relative_path' but key is documented in CLAUDE.md
- Sources: #324 — _config.load_config: spurious 'unknown key: hub_relative_path' warning on every invocation
- Sources: #328 — mill-go wiki health-check has obsolete premise after config migration
- Sources: #329 — _config warn_unknown_keys: hub_relative_path and pipeline.autonomous_mode flagged as unknown despite being consumed
- Sources: #330 — _review_common.load_config: crashes with NoneType when mill-config.yaml has bare 'roles:' key
- Sources: #331 — _config.load_config: spurious '[config] unknown key: hub_relative_path' warning on every script invocation
- Sources: #340 — _config.resolve_plugin_template_path: invalid CLAUDE_PLUGIN_ROOT silently masks source-tree fallback
- Sources: #342 — _config._deep_merge: None in overlay silently clobbers nested dict (bare 'roles:' in hub mill-config.yaml crashes validate_role_refs)
- Sources: #343 — _config.resolve_plugin_template_path: stale CLAUDE_PLUGIN_ROOT silently disables template loading, downstream KeyError far from cause

## 64 (A) — Small infra fixes batch 9
[[mill-misc-fixes-9]](proposal-mill-misc-fixes-9.md) [done]

Diverse småfeil som ikke henger sammen: Plan-overview-headingen får doble anførselstegn i tittelen fordi `TASK_TITLE`-tokenet er pre-quotet. mill-go SKILL.md steg 3 kaller `load_config` med feil argument-rekkefølge (`wiki_path` i stedet for `worktree_root`), noe som gir subtile config-feil. `_review_common` lar en `rounds: 0`-config kaste `"Round 1 exceeds max 0"` i stedet for å hoppe over rounden stille. `_test_helpers._make_task_worktree` lager en layout som `resolve_wiki_path` ikke gjenkjenner, slik at unit-tester med fixture-worktrees feiler. Reviewers (spesielt plan-review) hallusinerer den samme BLOCKING-finningen runde etter runde uten å re-lese filen — disse bør fanges og rapporteres som reviewer-quality-issue i stedet for å blokkere merged. To eksisterende unit-test-feil på main (`test-vscode-processes.py`, `test-review-common.py`) som gjør CI rødt uten at det er ny kode som brøt dem. `_subprocess_util` logger to linjer per kall uansett utfall — disse oversvømmer loggen som orkestratorene leser etter at en agent er ferdig; skal bare logge ved feil.
- Sources: #321 — mill-plan: pre-quoted TASK_TITLE token produces literal quotes in plan-overview.md H1 heading
- Sources: #322 — mill-go: SKILL.md step 3 calls load_config with wrong arg order (wiki_path instead of worktree_root)
- Sources: #323 — plan-review: reviewer hallucinates corruption in review-discussion.md template across rounds
- Sources: #325 — _test_helpers._make_task_worktree layout incompatible with resolve_wiki_path
- Sources: #326 — review-code holistic reviewer hallucinated identical BLOCKING three rounds without re-reading file
- Sources: #327 — millpy-review-code: rounds=0 raises misleading 'Round 1 exceeds max 0' instead of skipped/disabled
- Sources: #332 — Pre-existing unit test failures on main: test-vscode-processes.py and test-review-common.py
- Sources: #333 — mill-go holistic: no recovery when reviewer subprocess exits without writing review file
- Sources: #334 — Reviewer hallucination not caught by sandbox-guard
- Sources: #339 — _subprocess_util: log output is too verbose, clutters orchestrator logs
- Sources: #341 — millpy-bg worker: [mill-bg] EXIT not written when subprocess.run itself raises
- Sources: #344 — mill-go: mid-session loss of plugins/mill/.venv surfaces as opaque python.exe not-found from implementer CLI
- Sources: #345 — Mill merge subagent model should be configurable in the config

## Dedicated fixer agent for post-holistic-review fix cycles
[[holistic-fix-agent]]

After a holistic code review the current fix cycle tries to resume the original implementer session (--resume), but holistic review spans multiple batch implementers so there is no single session to resume. A dedicated fixer agent (Haiku) solves this cleanly: it receives the holistic review file, the relevant plan batches, and the affected files, and applies targeted fixes without needing the implementer conversation history. The plan is the source of design intent -- it was authored by Opus/Sonnet and multi-round reviewed -- so the fixer has sufficient context. If a review finding conflicts with the plan, the fixer escalates rather than blindly applying the change. This removes the need for psmux keepalive and session resume in the fix cycle, simplifies mill-go infrastructure, and is a prerequisite before tackling task 30 (autonomous orchestrator) whose fix flows must be well-defined.

---

# Layer D (isolated — run alone)

## 58 (D) — Activate psmux-based claude subprocess routing
[[claude-psmux-activate]](proposal-claude-psmux-activate.md) [done]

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

## Keep psmux TUI alive across calls for session continuity
[[psmux-session-keepalive]](proposal-psmux-session-keepalive.md) [done]

The claude-psmux-activate task routes _llm_claude._invoke() through millpy-claude-sub.py but kills the psmux session in finally after each call. This breaks resume=True in mill-go's implement-review-fix loop, which loses warm context between rounds. This task adds --psmux-session and --keep-alive flags to the wrapper, and wires _invoke() to derive a deterministic psmux session name from session_id (mill-{id[:12]}) and pass those flags when a session_id is set. Sessions accumulate silently; idle TUI processes are low cost and the operator can clean up with psmux kill-server. Depends on task 58.

## Silence verbose review log lines cluttering orchestrator output
[review-log-noise] [ready-to-merge]

Three sources of noise in the orchestrator bg-review poll. (1) mill-go poll bash uses tail -30 after detecting EXIT, dumping the full bg log tail into orchestrator output -- fix is grep for the verdict JSON line only. (2) _llm_claude still emits '[_llm_claude] ... starting...' and '[_llm_claude] ... returned N chars' to stderr; _review_code emits '[_review_code] slug= round= scope=' and '[_review_code] wrote ...' -- task 64 only silenced _subprocess_util, not these modules. (3) psmux-session-keepalive branch was spawned before task 64 merged (merge-base = 60d236e / task 58) and has never rebased, so even the _subprocess_util fix is missing there.

