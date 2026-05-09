# mill-finalize

```yaml
slug: mill-finalize
layer: B
depends_on: []
```

Lift PR-vs-direkte-decision-en ut av `mill-merge`. Innfør nytt skill `mill-finalize` som mill-go alltid kaller ved end-of-task; det avgjør modus og dispatcher til riktig flow. `mill-merge` blir rent merge-skill (mill-spesifikke sjekker + squash + teardown).

## Hvorfor

`mill-merge` gjør i dag for mange ting:

1. mill-spesifikke sjekker (parent, status.md, active marker)
2. `mill-merge-in` (sync + konflikt-resolution)
3. PR-vs-direkte-decision (config + topology)
4. Direkte squash + push
5. PR-opprettelse (`gh pr create`)
6. Halt på `pr-pending`
7. Teardown (worktree, branch, archive tag, Home.md `[done]`, portal+wiki-active)
8. PR-pending re-entry path (etter ekstern PR-merge)

Punkt 3, 5, 6 og deler av 8 hører ikke under et skill som heter `mill-merge`. Navnet lover *merge* — ikke PR-creation.

## Proposed split

| Skill | Ansvar etter refactor |
|---|---|
| **mill-finalize** (ny) | Orchestrator-callable end-of-task. Avgjør PR-vs-direkte. PR-mode: `mill-merge-in` + push + `/git-pr` + set `phase: pr-pending` + halt. Direkte: kall `/mill-merge`. |
| **mill-merge** (refactor) | mill-spesifikke sjekker, `mill-merge-in`, squash+push, teardown. Ingen PR-logikk. Re-entry-path når invoked manuelt etter ekstern PR-merge: kun teardown (PR-en har allerede merget koden). |
| **/git-pr** | Uendret. Brukes av `mill-finalize` i PR-mode. |
| **mill-go** | Step 5 i Handoff bytter `/mill-merge` til `/mill-finalize`. Ingen modus-decision i mill-go. |

## PR-trigger: når går vi PR-veien?

PR-modus aktiveres når `mill-finalize` evaluerer ETT AV følgende til true:

1. `git.require-pr-to-base: true` i deep-merged config OG `parent_branch == base_branch` (i dag's logikk i mill-merge — flyttes til mill-finalize)
2. Mid-flight override satt av operatøren — TBD-mekanisme (egnet kandidat: en `via_pr: true`-flag i `task/status.md`, satt enten manuelt eller via en liten `/mill-set-pr` skill). Out-of-scope for *implementasjonen* av denne tasken — ta som tomt stikk for fremtiden, men fang i designet at trigger-kilden skal være pluggable, ikke hardkodet til config-key-en.

Begge trigger-kilder evalueres på TIDSPUNKTET `mill-finalize` kjører. Ingenting "låses inn" tidligere — operatøren kan ombestemme seg helt fram til Handoff.

## Steg-rekkefølge i PR-flowen

`mill-finalize` i PR-modus utfører — i denne rekkefølgen:

1. **mill-spesifikke sjekker** (parent, status.md, marker — flyttes fra dagens mill-merge Entry)
2. **`mill-merge-in`** — sync parent inn i task-branchen, resolve eventuelle konflikter lokalt. Dette skjer RETT FØR PR-opprettelsen, så PR-en sendes med ren diff mot parent.
3. **`git push`** av task-branchen til origin
4. **`/git-pr`** — opprett PR
5. **`_status.update_field(status_path, "phase", "pr-pending")`** + commit på task-branchen
6. **Halt** med "PR #N opprettet. Run `/mill-merge` etter at PR er merget på GitHub for teardown."

## Steg-rekkefølge i direkte-flowen

`mill-finalize` i direkte-modus:

1. **Kall `/mill-merge`** — det skillet beholder hele dagens flow: sjekker, mill-merge-in, squash, teardown. Ingen ny logikk her.

## Cascade

- `plugins/mill/skills/mill-finalize/SKILL.md` (ny)
- `plugins/mill/skills/mill-merge/SKILL.md` (fjern PR-path: nåværende Step 5 PR-branch + Step 12's PR-pending re-entry blir "teardown-only re-entry")
- `plugins/mill/skills/mill-go/SKILL.md` (Handoff Step 5: `/mill-merge` → `/mill-finalize`)
- `SKILLS.md` (ny rad for mill-finalize, oppdater mill-merge-rad)
- `proposal-mill-orchestrator.md` (reference-update)
- Unit/integration tests: eksisterende mill-merge tests trenger justering når PR-grenen forsvinner; nye mill-finalize-tests for dispatch-logikken.

## Out of scope

- Endring av `mill-merge`-navnet (beholdes; vi bare smalner scopen).
- Endring av `/git-pr` internals.
- Endring av `mill-merge-in` (kalles fortsatt fra mill-finalize OG mill-merge — `Safe to call standalone or as mill-merge's first step` per skillens egen header dekker også mill-finalize).
- Endring av `pipeline.auto_merge` config-key — auto_merge betyr fortsatt "kjør finalization automatisk", uavhengig av om finalization ender i PR eller direkte squash.
- Selve mid-flight-override-mekanismen (`/mill-set-pr` skill, status.md-flag, etc.) — denne tasken bare designer trigger-kilden som pluggable.
- Mid-task `mill-merge-in`-kall fra mill-go — eksplisitt fravalgt (tasker er kortlevet og målrettet; mid-task-sync skaper bare støy).

## Future capabilities (ikke i denne tasken)

**Post-PR-konflikt-håndtering.** Når PR sitter på GitHub og venter på review, kan parent bevege seg slik at GitHub's eventuelle merge får konflikt. I dag må operatør håndtere det manuelt (GitHub UI eller lokal pull → resolve → push). Mill kunne i prinsippet hjulpet: oppdage at PR har konflikt, kjøre `mill-merge-in` lokalt mot oppdatert parent, push retry, trigge re-merge. Logges som idé her; egen task om/når dette blir aktuelt.

## Avhengigheter

`depends_on: []` — ingen harde avhengigheter. Layer B-plassering er konflikt-unngåelse: task 33 (Layer C) gjør mekanisk `task/` → `_mill/`-replace på tvers av skills; det er enklere hvis mill-finalize lander først så 33's replace fanger ferdig-tilstanden.
