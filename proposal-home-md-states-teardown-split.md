# Home.md state machine + split mill-merge teardown into mill-cleanup — background

## Why

Two coupled design smells in the current finalize flow:

1. **mill-go flipper Home.md `[done]` før mill-merge har kjørt.** Hvis mill-merge halter eller mill-merge-in's conflict sub-agent avviser, må Home.md flippes manuelt tilbake til `[active]`. Det er semantisk feil — tasken er ikke "done" før squash har landet på parent.
2. **mill-merge sletter sin egen worktree.** Step 8 kaller `_worktree.remove_safe` på child-worktreet mens mill-merge selv kjører der. Sub-effekten er at mill-go sin Handoff step 6 (`/mill-self-report`) kan miste tilgang til kildefilene — observert i feltet. `WorktreeLockedError`-grenseverket finnes, men er skjørt.

   **Worse: partial teardown.** Observert 2026-05-11 etter at task 43 merget: `remove_safe` kastet `WorktreeError` (Invalid argument fra Windows under recursive unlink — fanget av #241/232), og fallback-pathen (`cmd /c rmdir /s /q` eller `shutil.rmtree`) ryddet `.millhouse/` og andre dirs men lot mesteparten av filene stå igjen. Resultat: en halv-fjernet worktree på disk, ingen entry i `git worktree list`, og operatør må manuelt slette resten. mill-cleanup fra parent ville gjort dette trygt, men kjeden brøt i mill-merge før cleanup ble en mulighet.

Begge punktene henger sammen: Home.md har kun to states (`[active]`, `[done]`), så mill-merge må fullføre alt (merge + teardown) i ett strekk for at state-overgangen skal være korrekt. Splitter vi state-maskinen, kan vi splitte ansvaret også.

## What needs to happen

### Nye Home.md states

| Marker | Når | Skrives av |
|---|---|---|
| `[active]` | Pågående arbeid (mill-start / mill-plan / mill-go) | mill-spawn / mill-claim (initialt) |
| `[ready-to-merge]` | mill-go ferdig, venter på `/mill-merge` | mill-go Handoff |
| `[pr-pending]` | mill-merge har laget PR, venter på GitHub-merge | mill-merge (PR-path halt) |
| `[done]` | Squash landet på parent | mill-merge step 7 (post-squash) |
| `[abandoned]` | (eksisterende) | mill-abandon |

`_tasks_md.set_phase` må validere de nye phase-strengene.

### mill-go Handoff

Step 2 endres: flip `[active]` → `[ready-to-merge]` (i stedet for `[done]`). Resten av Handoff er uendret.

### mill-merge — fjern teardown-ansvaret

Behold:
- Entry-validering, mill-merge-in, cleanup commit, squash, archive tag (steg 1–6)
- Home.md `[done]` flip (step 7, etter at squash har landet)
- Notify + report (step 12)

Fjern:
- Step 8 (worktree + branch removal)
- Step 9 (portal removal)
- Step 10 (wiki active-dir removal)
- `WorktreeLockedError`-grenseverk (ikke lenger relevant)

mill-merge sluttkjøretid er kortere; mill-go sin self-report i Handoff step 6 har fortsatt kildefilene tilgjengelig fordi worktreet er intakt.

### mill-cleanup — absorberer teardown + PR-reap

Eksisterende sweeper-funksjonalitet beholdes. Legg til:

**For `[done]`-tasks (i tillegg til dagens "phase=done i status.md"-sjekk):**
Når Home.md-marker er `[done]` AND parent inneholder squashen (verifiserbart via `git -C <parent> log --all --grep="task-slug"` eller archive-tag check) → teardown:
1. Fjern worktree via `_worktree.remove_safe`
2. Slett child-branch via `git -C <parent> branch -D`
3. Fjern portal-entry
4. Fjern `wiki/active/<slug>/` (legacy layout)

**For `[pr-pending]`-tasks:**
1. `gh pr view <num> --json state,mergedAt` (PR-nummer hentes fra `task/status.md` eller fra GitHub-search på branch-navn — finalize-design TBD)
2. State `MERGED` → legg archive-tag på child-tippen + flip Home.md `[done]` + teardown som over
3. State `CLOSED` (unmerged) → halt med operatør-prompt: abandon? reopen? leave?
4. State `OPEN` → no-op

Cleanup forblir dry-run by default; teardown og PR-reap kun under `--apply`.

### Test- og fixture-oppdateringer

- `test-merge.py` integration test forventer at mill-merge teardownser. Splittes: en del verifiserer squash + archive + Home.md flip; en ny mill-cleanup-test verifiserer teardown.
- `test-cleanup.py` får nye fixtures for `[ready-to-merge]` og `[pr-pending]` markers.
- `test-spawn.py` forventer at Home.md flippes til `[active]` etter claim — uendret.

### Princip: Home.md er IKKE fasit for task-status

Et load-bearing invariant som må falle ut av denne refaktoreringen:

**`task/status.md` på task-branchen er the source of truth for lifecycle-phase.** `Home.md` er kun en wiki-nivå koordineringsmarker ("hvem eier denne sluggen") og må aldri brukes som gate for fase-avhengig logikk.

Konsekvenser:

- `_marker.slug_from_branch` skal kun resolve slug fra branch-navn — ikke validere phase mot Home.md. Phase-checks flyttes til status.md i hver skill som trenger dem.
- mill-merge sitt entry-gate (steg 1 + 6) gater på `task/status.md`'s `phase:`, ikke på Home.md-marker.
- `millpy-merge-in-subagent.py` sin gate (#230) gater på status.md, ikke Home.md.
- mill-cleanup leser fortsatt Home.md-marker for å vite hvilken state-bucket en task er i (det er Home.md sin legitime jobb: index over claim-state), men gater teardown-handlinger på status.md / git-state (squash present på parent, archive-tag).

Faren ved å bruke Home.md som phase-fasit er nettopp den vi rydder opp i nå: en eager flip på ett sted lager dominoeffekter i alle skills som leser markeren som sannhet om lifecycle-state.

## Trade-offs

- Worktreet ligger igjen til operatør kjører `/mill-cleanup`. Det er greit — `[done]`-marker signaliserer at det er trygt å fjerne. Operatør kjører cleanup uansett før spawning av ny task.
- mill-go's auto_merge-flow blir litt mindre "auto" på teardown-fronten, men auto-merge-løftet (squash + flip done) holdes.

## Dependencies / coupling

- **Blocker task 40 (mill-finalize).** mill-finalize var designet rundt dagens teardown-ansvar; med splittet ansvarsfordeling blir mill-finalize en tynnere dispatcher (mill-merge vs /git-pr).
- **Samme A2-lag som 34** (config-schema-refactor) hvis det viser seg å trenge nye config-keys; ellers Layer A.
- **Påvirker mill-status SKILL.md** — tabellen får to nye state-kolonner å vise.

## Open questions

- Skal PR-nummer lagres i `task/status.md` ved mill-merge PR-path halt, eller resolves on-demand av cleanup via `gh pr list --head <branch>`?
- Skal mill-cleanup auto-invoke `/mill-merge` re-entry for pr-pending → merged-on-GH, eller bare gjøre teardown direkte (siden mill-merge sitt ansvar nå er smalere)?
- Trenger vi en `[error]` state for tasks som halted i mill-merge eller mill-go uten cleanup, eller dekker `[active]` + status.md `phase: blocked` det godt nok?
