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

## Avhengigheter

`depends_on: []` — ingen harde avhengigheter. Layer B-plassering er konflikt-unngåelse: task 33 (Layer C) gjør mekanisk `task/` → `_mill/`-replace på tvers av skills; det er enklere hvis mill-finalize lander først så 33's replace fanger ferdig-tilstanden.
