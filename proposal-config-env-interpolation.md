# Config refactor: env interpolation + agents.yaml inheritance — background

> **Avhengighet:** Denne tasken forutsetter at task 57 (config-move-to-hub) er squash-merged. Stien-referansene under reflekterer post-57-verdenen.

## Hvorfor

To uavhengige forbedringer på config-laget som henger sammen tematisk:

- **Strand A:** Maskiner skal kunne overstyre bestemte config-verdier uten å touche committet kode — via env vars med `${VAR:-default}`-syntax i template/repo-config. Eksempel: en cluster-maskin setter `export MILL_CODE_REVIEWER=g25flash_cluster` og bruker da en annen reviewer enn andre maskiner.
- **Strand B:** `agents.yaml` lister hver agent som flat entry med `provider/model/effort/tooluse` duplisert. Nye varianter (`sonnet`, `sonnetmax`, `sonnetmax_tool`, `opus`, `opusmedium`, `g25pro`, etc.) gjentar de samme feltene. Inheritance reduserer duplikatlinjer.

---

## Strand A — env interpolation

### Post-57 utgangspunkt

Etter task 57 finnes følgende config-lag:

```
1. Plugin-template   ${CLAUDE_PLUGIN_ROOT}/templates/mill-config.yaml
2. Repo-config       <repo>/mill-config.yaml                       (tracked, sparse)
3. Maskin-config     <repo>/.millhouse/config.local.yaml           (gitignored)
```

### Hva strand A legger til

`_config.load_config()` får en env-interpolasjonspass *etter* overlay-mergen:

- Alle string-verdier i den resulterende dict-en skannes for `${VAR}` og `${VAR:-default}`-patterns
- `${VAR}` → erstattes med `os.environ["VAR"]`, feiler hardt hvis usatt
- `${VAR:-default}` → erstattes med env-verdi hvis satt, ellers `default`-strengen

Eksempel i `mill-config.yaml` (eller pluginens template):

```yaml
roles:
  code-review:
    holistic:
      reviewer: ${MILL_CODE_REVIEWER:-sonnetmedium}
      rounds: 3
```

Cluster-maskin setter `MILL_CODE_REVIEWER=g25flash_cluster` i shell-profilen. Alle andre maskiner får defaulten. Per-worktree-override skjer fortsatt via `.millhouse/config.local.yaml` med eksplisitt verdi.

### Hva den ikke lenger trenger

Det opprinnelige forslaget om å splitte `roles:`-blokken ut i en separat `roles.yaml`-fil utgår — etter task 57 er `mill-config.yaml` allerede sparse (kun overrides), og env-interpolasjon i samme fil dekker machine-override-use-casen. Ingen `mill-roles.yaml`, ingen `.millhouse/roles.local.yaml`.

---

## Strand B — agents.yaml inheritance

### Post-57 utgangspunkt

Etter task 57 lever `agents.yaml` kun som plugin-template (`${CLAUDE_PLUGIN_ROOT}/templates/mill-agents.yaml`) pluss valgfri `.millhouse/agents.local.yaml`-override per maskin. Ingen wiki-fil, ingen tracked repo-fil.

### Hva strand B legger til

`extends:` på agent-entries. Et barn arver alle felt fra navngitt base, overrider kun det som er spesifisert.

Eksempel etter refactor:

```yaml
sonnet:
  type: single
  provider: claude
  model: claude-sonnet-4-6
  effort: medium

sonnetmax:
  extends: sonnet
  effort: max

sonnetmax_tool:
  extends: sonnetmax
  tooluse: true

opus:
  type: single
  provider: claude
  model: claude-opus-4-7
  effort: medium

opusmax:
  extends: opus
  effort: max
```

Resolusjonsregel: shallow merge, child-felt vinner, uspesifiserte felt arves fra kjeden. Multi-level kjeder tillatt (`sonnetmax_tool → sonnetmax → sonnet`).

### Beslutninger

- **Cycle detection:** hard feil ved load-time. Ingen silent fallback — en cycle er en config-bug.
- **Multiple inheritance:** ikke støttet. `extends:` aksepterer én streng.
- **Required fields etter resolusjon:** `type`, `provider`, `model` må være satt. Missing-after-merge er feil.

---

## Scope

- `_config.py` — env-interpolasjonspass etter overlay-merge; gjelder string-verdier i hele config-treet
- `_reviewers.py` (eller `_agents.py` hvis omdøpt) — extends-kjede-resolver med cycle detection
- `plugins/mill/templates/mill-config.yaml` — bruk `${VAR:-default}` på maskin-overridable nøkler der det gir mening
- `plugins/mill/templates/mill-agents.yaml` — refactor eksisterende entries til base + override-pattern
- `plugins/mill/unit_tests/test-config.py` — env-interp-tester (default, override, usatt var, ingen interpolasjon når ingen pattern)
- `plugins/mill/unit_tests/test-reviewers.py` — extends-tester (single-level, multi-level, cycle, missing base, override-semantikk)
- CLAUDE.md `## Review terminology` — note schema-endringen for agent-entries

## Rollout

Begge strands forutsetter task 57 squash-merged.

**Strand A:** Ship parser-endringen (env-interpolasjon på), så flip template-entries til `${VAR:-default}`-form. Backwards compatible — entries uten patterns påvirkes ikke.

**Strand B:** Ship parser-endringen (håndterer både flat og extends-form), så flip template til inheritance-form i andre commit. Matcher eksisterende backwards-compat-rollout-pattern. Break-even rundt 10+ entries — gjeldende katalog ligger på ~14, så terskelen er passert.
