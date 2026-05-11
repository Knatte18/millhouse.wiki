# mill-misc-fixes-5 — background

## Why

44 ble spawnet før vi tomte triagen for nye issues fra 2026-05-11-rundene. Tre bugs som ble identifisert etter at 44 låste scopet sitt, samler vi her som batch 5.

## Strands

### #237 mill-{start,plan} reads stale `review.<type>.rounds` istedenfor `roles.*`-skjema
Task 34 (config-schema-refactor) migrerte wiki/config.yaml fra `review:` til `roles:`. Men `max_review_rounds`-resolusjonen i `mill-start/SKILL.md` og `mill-plan/SKILL.md` leser fortsatt `cfg["review"]["discussion"]["rounds"]` / `cfg["review"]["plan"]["rounds"]`. Når wiki har det nye skjemaet returner det `None`, og auto-mode kjører enten 0 runder eller defaulter til hardkodet verdi. Fix: bytt til `cfg["roles"]["discussion-review"]["holistic"]["rounds"]` etc., per samme pattern som `_review_*.py` allerede bruker.

### #238 `_status.update_field` strict-key vs auto-mode `blocked_reason`
`mill-start`-auto-mode-path og `mill-plan`-autonomous-mode-path kaller `_status.update_field(status_path, "blocked_reason", "...")` for å logge hvorfor en task er blokkert. Men `_status.update_field` raiser hvis key-en ikke finnes fra før, og `status-discussing.md`/`status-planning.md`-templates har ingen `blocked_reason:` field. Resultat: tråden må enten edit-yaml direkte (hacky, bryter helper-kontrakten) eller halter på add-key-feil. Fix-muligheter: (a) legg `blocked_reason: null` i templates, (b) legg til `add_if_missing=True` flag i `update_field`, eller (c) gi auto-mode-skill-pathene en egen helper `_status.set_blocked(...)` som ikke krever pre-existerende key.

### #239 mill-start SKILL.md path bug: reviews-dir
`mill-start/SKILL.md` step 2 sier reviewerne skriver under `<worktree_root>/reviews/`, men reell path er `task/reviews/` (per `paths.reviews_dir`-config og `task/`-arkitekturen). Dokumentasjons-fix only — koden er korrekt.

### Bonus: stale wts/-katalog audit
14 stale worktree-katalog ble observert i `wts/` 2026-05-11 etter at flere tasks ble merget gjennom 2026-05-09/11-syklusen. Mange er fra abandoned/done tasks der mill-merge eller mill-cleanup brøt før teardown. mill-cleanup --apply rydder, men strand-en for 44/46 å tenke på: hvordan unngå at slike havner der i fremtiden (mest sannsynlig dekket av 46's teardown-split).

## Dependencies

Layer A, parallel-trygg. Ingen schema-kobling.

## Open questions

- For #238: hvilken av (a)/(b)/(c) er renest? (a) gir templates ansvar de ikke har, (b) gjør helper-kontrakten mer permissiv (potensielt skjuler andre bugs), (c) er målrettet men en til funksjon. (c) er sannsynligvis riktig.
