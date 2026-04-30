# Restructure hub junction layout — background

## Why

Problemer med dagens layout:
- `.others` er et uklart navn — `.worktrees` eller `.portals` beskriver bedre at dette er en mappe med per-worktree-junctions.
- `.millhouse/wiki` er begravet under `.millhouse/` — `.wiki` på cwd gir direkte IDE- og terminalnavigasjon.
- `.active` (laget av mill-spawn/mill-claim) bør også ligge på cwd-roten av samme grunn som `.wiki`.
- `.active` i task-worktree er self-referential: peker via `portals/<SLUG>` tilbake til samme worktree (uendelig rekursjon). `.active` er bare meningsfull fra huben (peker til aktiv task). Bør være hub-only junction.
- Working-data (`status.md`, `discussion.md`, `plan/`, `reviews/`) ligger spredt på cwd-roten — bør samles i én mappe.

## Ønsket cwd-layout

```
<worktree>/
  .wiki           ← junction (utracked) — var .millhouse/wiki
  .millhouse/     ← utracked — config, wrappers etc.
  .active         ← junction (utracked) — peker via portals til egen worktree
  .others         ← junction (utracked) — peker til portals-mappa (rename TBD)
  .scratch/       ← ekte mappe (utracked)
  <task-folder>/  ← tracked på task-branch — navn TBD (f.eks. .task/ eller task/)
    status.md
    discussion.md
    plan/
    reviews/
```

## Hva som må gjøres

1. Gi nytt navn til `.others` → `.worktrees` (eller `.portals`) i `wiki/config.yaml`, `_setup.py`, mill-spawn, mill-cleanup og alle SKILL.md-filer som refererer til det.
2. Flytt `.millhouse/wiki` → `.wiki` på cwd: oppdater junctions-blokken i `wiki/config.yaml` og alle scripts som refererer til `.millhouse/wiki`. (Merk: scripts skal bruke `_paths.py`, aldri junctionstien direkte.)
3. Flytt `.active` → cwd-roten OG gjør den til hub-only (ikke opprett i task-worktree). Oppdater mill-spawn og mill-claim, og legg til scope-filter i `_setup.create_hub_links` slik at `.active` skippes når SLUG-token i kontekst matcher worktreens egen slug.
4. Samle working-data i én mappe på cwd-roten istedet for spredt: oppdater alle scripts og skills som refererer til `status.md`, `discussion.md`, `plan/`, `reviews/` direkte på cwd.
5. Oppdater mill-merge cleanup-commit til å `git rm -r <task-folder>/` istedet for individuelle paths.
6. Oppdater CLAUDE.md-layoutdiagrammer og path-invarianter.

## Åpne spørsmål

- `.worktrees` vs `.portals`? `portals/`-mappen under containeren heter allerede `portals/` — å bruke `.portals` her kan skape navneforvirring. `.worktrees` er mer beskrivende for det man ser når man åpner mappen.
- Navn på task-mappen? `.task/` (skjult) vs `task/` (synlig) vs `_mill/` e.l.
- Downstream-repos som bruker mill som plugin må kjøre `/mill-setup` og `/mill-spawn` på nytt for å få ny layout.
