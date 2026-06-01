## GitHub issues

Denne tasken dekker følgende åpne issues — implementer-tråden skal laste ned alle via `gh issue view <N>` før den starter:

- #406 millpy-bg: EXIT marker never written to log — check_bg_status always returns "dead" even on success
- #408 millpy-bg: worker exits without writing [mill-bg] EXIT marker on successful run
- #410 millpy-bg: [mill-bg] EXIT marker never written on Windows (via_psmux path)
- #411 mill-go: ambiguous routing when bg status is dead but JSON shows success
- #412 millpy-implement: batch first-fire crashes immediately with no JSON (possible startup race on Windows)
- #415 millpy-bg: hardcoded 600s timeout not configurable, breaks long integration-test verify commands
- #416 millpy-implement: stuck JSON emitted even when card commits succeeded, causing unnecessary retry

Les hvert issue i sin helhet — de inneholder detaljerte reproduksjonstrinn og feilmeldinger.
