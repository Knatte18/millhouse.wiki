# psmux session keepalive — background

> **Avhengighet:** Avhenger av task 58 (claude-psmux-activate) som først aktiverer psmux-routing.
> Plassert i Layer D fordi den berører `millpy-claude-sub.py` og `_llm_claude.py` — ikke kjøre
> parallelt med andre tasks som rører disse filene.

## Hvorfor

Task 58 aktiverte psmux-routing i `_llm_claude._invoke()` men hver kall oppretter en ny psmux-sesjon
og dreper den i `finally`. Det betyr at `claude`-prosessen starter fra scratch for hvert kall. I
mill-gos implement-review-fix-loop (der `session_id` og `resume=True` brukes for å gjenbruke
session-kontekst) mister den psmux-stien all warm context mellom kallene — kvalitetsforringelse.

Operatørens mentale modell er korrekt: en psmux-sesjon med en kjørende `claude` TUI trenger ikke
drepes mellom kall. Man kan sende en ny tekst-kommando til den allerede kjørende TUI-en som om det
er en interaktiv sesjon. `resume` er da ikke nødvendig — sesjonen lever videre.

## Hva må til

### 1. `millpy-claude-sub.py` — to nye flagg

- `--psmux-session <name>`: Bruk dette psmux session-navnet i stedet for auto-generert. Hvis
  sesjonen allerede eksisterer og er idle (sjekk via `_psmux.list_sessions()` + `_wait_for_idle_prompt()`),
  hopp over create+boot. Hvis sesjonen ikke eksisterer, opprett den med dette navnet. Hvis sesjonen
  eksisterer men ikke er idle: raise RuntimeError med klart budskap ("cannot reuse psmux session
  <name>: not idle within <N>s").
- `--keep-alive`: Hvis satt, ikke kall `_psmux.kill_session` i `finally`. Sesjonen lever videre
  etter kallet.

### 2. `_llm_claude._invoke()` — session-navn-mapping

Avledet session-navn: `psmux_name = f"mill-{session_id[:12]}"` (deterministisk fra `session_id`).

Logikk:
- `session_id` satt + `resume=False`: send `--psmux-session <psmux_name> --keep-alive`; wrapper
  oppretter sesjonen (nytt kall = ny TUI-prosess siden `--psmux-session` oppretter hvis ikke
  eksisterer).
- `session_id` satt + `resume=True`: send `--psmux-session <psmux_name> --keep-alive`; wrapper
  gjenbruker eksisterende sesjon. Hvis wrapper returnerer non-zero → raise `LLMSessionError`
  (sesjonen er borte; mill-go kan falle tilbake til ny sesjon).
- `session_id=None`: ingen `--psmux-session` / ingen `--keep-alive`; wrapper genererer UUID og
  dreper sesjonen (nåværende oppførsel).

Ingen module-level state nødvendig — `session_id → psmux_name` er deterministisk.

### 3. Session-akkumulering

Psmux-sesjoner akkumulerer (knyttes til `session_id`, drepes aldri automatisk). Dette er akseptert:
- Idle TUI-sesjoner er ikke-forbrukende (abonnement, ikke API-credits)
- Operatøren kan manuelt kjøre `psmux kill-server` for å rydde opp
- Task 30 kan legge til cleanup-hooks hvis ønskelig

Dokumenter akkumuleringsatferden i CLAUDE.md-noten om `via_psmux`.

### 4. Tester

- Unit test (`test-llm-claude.py`): `session_id` satt → `--psmux-session mill-{id[:12]}` og
  `--keep-alive` i argv; `session_id=None` → ingen av disse.
- Unit test (`test-claude-sub.py`): `--psmux-session existing-idle` → skip create; `--psmux-session
  existing-busy` → RuntimeError; `--keep-alive` → kill_session ikke kalt.
- Eksisterende integration test skal fortsatt passere.

## Scope

- `plugins/mill/scripts/millpy-claude-sub.py` — `--psmux-session` + `--keep-alive` flagg + logikk
- `plugins/mill/scripts/_llm_claude.py` — deterministisk session-navn-avledning + argv-bygging
- `plugins/mill/unit_tests/test-llm-claude.py` — nye unit-tester for keepalive-stien
- `plugins/mill/unit_tests/test-claude-sub.py` (ny fil) — unit-tester for ny wrapper-logikk
- Dokumentasjon: keepalive-note i CLAUDE.md/plugin-readme

## Out of scope

- Eksplisitt session-cleanup (task 30 / fremtidig)
- Gemini psmux keepalive
- Endringer i `_psmux.py` eller `_psmux_capture.py`
