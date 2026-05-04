# Review subsystem fixes — background

Konsolidert fra task 19 (review-deleted-refs) og task 20 (review-execution-infra). Begge berører samme filer (`_review_common.py`, `_llm_claude.py`, `millpy-review-code.py`, `_review_plan.py`) og blokkerer automatisk review i mill-go.

## Innhold (to underdomener)

### A. Content bugs — deleted/renamed refs til reviewer

`resolve_ref_paths` i `_review_common.py` håndterer slettede/omdøpte filer dårlig:

1. **Silent skip ved deleted/renamed (#77, #78)**: Når en fil i `Reads:`/`Modifies:` er slettet eller omdøpt av en tidligere batch, emitter `resolve_ref_paths` bare en stderr-warning og hopper over filen. Reviewer mangler konteksten og kan ikke flagge stale plan-referanser. Fix: når en path mangler OG ikke er i `creates_union`, ta med en eksplisitt note i reviewer-prompten ("The following plan-referenced files could not be found and may have been renamed or deleted by a prior batch: [list]").

2. **Hard-fail på Reads: deleted-in-same-card (#103)**: En plan-card som lister fil X i `Reads:` og sletter den via `git rm` i samme commit gjør post-implementation review ukjørbar. `resolve_ref_paths` raiser `ReviewError`. Fix: track et `deletes_union` (eller utvid `creates_union`-semantikken) så resolveren kan distinguere intentional deletion fra stale refs. Filer i `deletes_union` surfaces til reviewer som "intentionally deleted — cannot include content" istedet for å raise.

### B. Infra bugs — execution + error reporting

Seks issues rundt review subprocess execution:

1. **#80 — holistic bulk_timeout** separate from per-batch (default 1200s for holistic, 600s er for stramt med cold cache).
2. **#83 — 600s bulk_timeout for stramt** for per-batch reviews også (485-line batch med `effort max` timer ut). Default i `wiki/config.yaml` bør heves.
3. **#84 — ERROR-only-aggregate verdict** har ingen guidance: når per-batch reviewer timer ut, aggregate verdict er `REQUEST_CHANGES` men ingen review-fil eksisterer. mill-plan SKILL.md bør ha step 4.5: hvis alle non-APPROVE entries har `verdict: ERROR`, hopp over fix-pass og retry. Halt ved to consecutive ERROR rounds.
4. **#86 — subprocess timeout overshoots**: `subprocess.run(timeout=600)` fyrer SIGTERM, men Node-baserte `claude.CMD` på Windows fortsetter ~200s. Fix: SIGKILL etter grace period, eller wrapper.
5. **#87 — no mid-round resume**: når holistic subprocess henger mid-round etter per-batch reviews er ferdige, ingen vei å resume. Fix: detect existing per-batch review files for current round og skip dem; bare run holistic hvis missing.
6. **#93 — _llm_claude CLI failures surface as empty stderr**: rate-limit-rejections exit 1 med tom stderr — caller kan ikke distinguere "rate-limited", "auth missing", "subprocess crashed". Fix: parse stdout for `rate_limit_event` og `result.is_error` ved non-zero exit. Add `LLMRateLimitError(LLMError)` subclass.
7. **#104 — ReviewError prints only [bracket]-prefix line**: når `_review_common.resolve_ref_paths` raiser `ReviewError`, CLI exit 1 med bare `[resolve_ref_paths] referenced path not found: '...'`. Ingen `Error:`-prefix, ingen traceback. Fix: catch `ReviewError` på CLI top level og print `ERROR: <message>` + hint til originating plan file.

## Fix locations (samlet)

- `plugins/mill/scripts/_review_common.py` — `creates_union` + `deletes_union`, surface-to-prompt for missing files
- `plugins/mill/scripts/_llm_claude.py` — timeout knobs, error parsing, SIGKILL etter grace, `LLMRateLimitError`
- `plugins/mill/scripts/millpy-review-code.py` — catch `ReviewError`, print clear `ERROR:` prefix
- `plugins/mill/scripts/_review_plan.py` — mid-round resume via disk state check
- `wiki/config.yaml` — heve `llm.bulk_timeout` default, legg til `llm.holistic_timeout`
- `plugins/mill/skills/mill-plan/SKILL.md` — ERROR-only-aggregate retry step

## Folded

#77, #78, #80, #83, #84, #86, #87, #93, #103, #104.
