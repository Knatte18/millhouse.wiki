# Activate psmux-based claude subprocess routing — background

> **Avhengighet:** Bør ikke kjøres parallelt med andre tasks som berører `_llm_claude.py`. Plassert i Layer D av den grunn.

## Hvorfor

Den forrige tasken `claude-p-wrapper` (squash-merged) bygde infrastrukturen for å rute `claude`-kall gjennom interaktive sesjoner via psmux for å belaste abonnement i stedet for API-credits:

- `_psmux.py` — driver
- `_psmux_capture.py` — output-parser
- `millpy-claude-sub.py` — drop-in CLI som tar prompt på stdin, returnerer respons på stdout
- Unit tests + integration test

Men `_llm_claude.py` (LLM-provider-laget) er ikke endret. Det kaller fortsatt `cmd /c claude -p` direkte via subprocess. Ingen produksjonssti bruker psmux. Hele billing-besparelsen er på vent.

## Hva må til

### 1. Config-toggle

Ny nøkkel i `mill-config.yaml`-template (eller direkte i [`mill-config.yaml`] etter task 57):

```yaml
llm:
  claude:
    via_psmux: false        # default: bruk 'claude -p' direkte (krever ingen psmux-install)
```

Per-maskin override i `.millhouse/config.local.yaml`:

```yaml
llm:
  claude:
    via_psmux: true         # på denne maskinen rutes alle claude-kall via psmux
```

Default `false` fordi:
- Maskiner uten psmux installert må fortsatt kunne kjøre mill
- psmux-stien er nyere kode — eksplisitt opt-in gjør at billing-pathen ikke endres bak ryggen på operatøren
- Hvis psmux-stien feiler subtilt (sentinel-mismatch, capture-pane race), kan operatøren slå av enkelt

### 2. `_llm_claude._invoke()` endring

Funksjonen sjekker `cfg['llm']['claude']['via_psmux']` ved kall:

- **`false`:** uendret oppførsel. `_claude_argv_prefix()` → `["cmd", "/c", "claude"]` + `-p`-flagg.
- **`true`:** argv blir kall til `millpy-claude-sub.py` med `--mode <bulk|tool-use|implementer>` og `--model <model>`. Prompt sendes på stdin (uendret kontrakt for callere).

`_invoke()` får tilgang til `cfg` via load — ikke som funksjons-argument, men via en helper som henter det effektive flagget fra config-laget. Hvor i `_llm_claude` config-en lastes må avklares i discussion (load-per-call vs. lazy-cache i modulen).

### 3. Mode-mapping

`_llm_claude`'s tre funksjoner mapper direkte til `millpy-claude-sub.py`'s `--mode`:

| `_llm_claude` | `millpy-claude-sub --mode` | Tool-set |
|---|---|---|
| `run_bulk()` | `bulk` | `--tools ""` |
| `run_tool_use()` | `tool-use` | `--allowedTools "Read,Grep,Glob"` |
| `run_implementer()` | `implementer` | `--allowedTools "Read,Edit,Write,Bash,Grep,Glob,Skill"` |

Navnene er identiske allerede — ingen mapping-tabell trengs i kode, kun forwarding.

### 4. session_id / resume

Dette er den ene reelle designutfordringen. `_llm_claude` støtter i dag:
- `session_id=<id>, resume=False` → `claude -p --session-id <id>` (ny sesjon med valgt id)
- `session_id=<id>, resume=True` → `claude -p --resume <id>` (gjenoppta eksisterende)

Interaktiv `claude` har ikke disse flaggene. `millpy-claude-sub.py` håndterer sesjonen sin via psmux-pane-id, ikke claude-sesjons-id. Konsekvenser:

- Den eksisterende session-reuse-mekanismen (implement → review → fix samme sesjon) virker IKKE gjennom psmux-stien
- Callere som leverer `session_id`/`resume=True` må enten:
  (a) ignoreres med stderr-warning når `via_psmux=true`, eller
  (b) gi LLMError fordi kontrakten ikke kan oppfylles

Discussion-fasen avklarer hvilken vei vi tar. (a) er mildere men gjør at testkjøringer som bevisst gjenbruker sesjoner stillegående lider av kontekstap.

### 5. Tester

- Unit test for argv-konstruksjon: mock subprocess-laget, verifiser at `via_psmux=false` gir `cmd /c claude -p ...` og `via_psmux=true` gir kall til `millpy-claude-sub.py` med riktig `--mode`
- Unit test for session_id/resume-håndtering (basert på beslutning i §4)
- Eksisterende integration test (`test-claude-psmux.py`) er allerede ende-til-ende mot psmux

## Scope

- `plugins/mill/templates/mill-config.yaml` (eller post-57: `mill-config.yaml`-template) — legg til `llm.claude.via_psmux` default `false`
- `plugins/mill/scripts/_llm_claude.py` — switch i `_invoke()`; ny helper-funksjon for å lese flagget; argv-bygging for psmux-stien
- `plugins/mill/scripts/_llm_common.py` (hvis aktuelt) — felles config-tilgang
- `plugins/mill/unit_tests/test-llm-claude.py` — argv-tester for begge stier
- Documentation: kort note i CLAUDE.md eller plugin-readme om hva flagget gjør og forutsetning (psmux må være på PATH)

## Out of scope

- Endringer i `_psmux.py`, `_psmux_capture.py`, `millpy-claude-sub.py` — disse er ferdige
- Auto-detect av psmux (`shutil.which("psmux")`) — eksplisitt opt-in foretrekkes
- Endringer i andre LLM-providers (Gemini etc.)

## Verifisering

Etter aktivering på operatørens maskin:
1. Set `via_psmux: true` i `.millhouse/config.local.yaml`
2. Kjør en ekte review via `/mill-go` eller direkte CLI-kall
3. Bekreft i Anthropic-dashboardet at usage står som subscription, ikke API
4. Kjør med flere parallelle reviewere for å verifisere unike pane-IDs og tear-down
