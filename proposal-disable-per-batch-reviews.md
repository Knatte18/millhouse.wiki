# Disable per-batch reviews (config-driven) — background

## Why

Per-batch reviews skal kunne slås av permanent, så bare holistic kjører. I dag er det ingen enkel knapp — `_review_plan.py` og mill-go SKILL.md hardcoder per-batch-løkken og krasjer hvis reviewer-verdien er null.

Brukerens premiss var "bare sett `batch reviewer` til `~`" — men:
- Plan-side: `_review_plan.py:314` leser `cfg["review"]["plan"]["batch"]` og kaller `load_reviewer(name)` direkte → krasjer på `~`.
- Code-side: `cfg["review"]["code"]["reviewer"]` deles mellom per-batch og holistic; å sette den til `~` slår av begge.

Holistic plan-review har allerede `.get("holistic")` + `is not None`-håndtering (linje 317-321) — dette mønsteret må utvides.

## Hva som må skje

### A. Plan-side — støtt `review.plan.batch: ~`

I `_review_plan.py`:
- Linje 314: bytt til `batch_reviewer_name = cfg["review"]["plan"].get("batch")`
- Hvis `batch_reviewer_name is None`: hopp over hele per-batch-blokken (linje 330-410ish), kjør bare holistic.
- Sett `batch_reviewer = None` for at funksjons-signaturer som tar `batch_reviewer` skal kunne håndtere null (eller skip-call helt).

### B. Code-side — ny `review.code.per_batch: bool`-key

`review.code.reviewer` deles mellom per-batch og holistic, så vi trenger en separat flag:
- Ny key `review.code.per_batch: true` (default — back-compat).
- Når `per_batch: false`: mill-go SKILL.md hopper over step 6 (per-batch code-review-løkken) og går rett til holistic.
- `_review_code.py` trenger ingen endring — den blir bare ikke kalt med `--batch <name>` lenger.

### C. SKILL.md-endringer

[mill-go/SKILL.md step 6 (linje 101-127)](plugins/mill/skills/mill-go/SKILL.md#L101-L127):
- Legg til conditional på toppen: "Hvis `review.code.per_batch` er `false` i wiki/config.yaml, hopp direkte til Holistic code review (step 7). Per-batch code-review-løkken kjører da ikke."

[mill-plan/SKILL.md](plugins/mill/skills/mill-plan/SKILL.md):
- Hvis ERROR-only-aggregate-step refererer per-batch, oppdater for å håndtere null-batch-reviewer (per-batch-fasen kjører ikke da).

### D. Configs som må oppdateres

- [wiki/config.yaml](wiki/config.yaml): doc-kommentar over `review.plan.batch` om at `~` slår av per-batch. Doc + ny `code.per_batch: true|false`-key.
- [plugins/mill/templates/wiki-config.yaml](plugins/mill/templates/wiki-config.yaml): samme.

### E. Tester

- [unit_tests/test-review-plan-flow.py](plugins/mill/unit_tests/test-review-plan-flow.py): legg til test for `batch: ~` → bare holistic kjører.
- [unit_tests/test-review-code-flow.py](plugins/mill/unit_tests/test-review-code-flow.py): legg til test for `code.per_batch: false`-path (mill-go skipper per-batch).

## Default-valg

For å skru per-batch av permanent i dette repoet: sett `review.plan.batch: ~` og `review.code.per_batch: false` i `wiki/config.yaml` etter implementering.

For andre repoer som bruker plugin: defaults beholdes (per-batch på), så ingen breaking change.
