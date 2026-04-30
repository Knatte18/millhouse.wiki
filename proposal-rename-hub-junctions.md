# Restructure hub junction layout — background

## Why

Tre problemer med dagens layout:
- `.others` er et uklart navn — `.worktrees` eller `.portals` beskriver bedre at dette er en mappe med per-worktree-junctions.
- `.millhouse/wiki` er begravet under `.millhouse/` — `.wiki` på cwd gir direkte IDE- og terminalnavigasjon.
- `.active` (laget av mill-spawn/mill-claim) bør også ligge på cwd-roten av samme grunn som `.wiki`.

## Hva som må gjøres

1. Gi nytt navn til `.others` → `.worktrees` (eller `.portals`) i `wiki/config.yaml`, `_setup.py`, mill-spawn, mill-cleanup og alle SKILL.md-filer som refererer til det.
2. Flytt `.millhouse/wiki` → `.wiki` på cwd: oppdater junctions-blokken i `wiki/config.yaml` og alle scripts som refererer til `.millhouse/wiki`. (Merk: scripts skal bruke `_paths.py`, aldri junctionstien direkte.)
3. Flytt `.active` → cwd-roten: oppdater mill-spawn og mill-claim som oppretter den.
4. Oppdater CLAUDE.md-layoutdiagrammer og path-invarianter.

## Åpne spørsmål

- `.worktrees` vs `.portals`? `portals/`-mappen under containeren heter allerede `portals/` — å bruke `.portals` her kan skape navneforvirring. `.worktrees` er mer beskrivende for det man ser når man åpner mappen.
- Downstream-repos som bruker mill som plugin må kjøre `/mill-setup` og `/mill-spawn` på nytt for å få ny layout.
