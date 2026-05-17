# Reviewer tool-sandbox: git snapshot guard + fix --allowedTools — background

> **Avhengighet:** Berører `_review_plan.py`, `_review_code.py`, `_review_discussion.py`, `_llm_claude.py` og alle `templates/review-*.md`. Ingen konflikter med andre Layer A-tasks.

## Hva skjedde

I runder 4 og 5 av `mill-plan` på `config-move-to-hub` (branch `hanf/config-move-to-hub`, reviewer `sonnetmax`, mode `bulk`), brukte plan-review-revieweren `Edit`, `Write` og `Bash` og gjorde git-commits (`1e004305`, `c7dbdf98`, begge med `Co-Authored-By: Claude Sonnet 4.6`) i stedet for å produsere en review-fil. Output var prosa, ingen `verdict:`-blokk. `parse_verdict` returnerte korrekt `ERROR`. Operatøren måtte approves manuelt.

Runder 1–3 samme sesjon produserte korrekt formaterte review-filer. Bare runder 4–5 feila.

### Contract violations

`<TOOL_RULE>`-blokken injisert av `_review_common.py:733-738`:

```
**CRITICAL: Do NOT request tool calls. All content you need is in this prompt.**
**CRITICAL: Review-only. Do NOT suggest modifications. Findings only.**
**CRITICAL: Do NOT read `reviews/`. Evaluate fresh each round.**
**CRITICAL: Do NOT use Write. Return review as text.**
```

Revieweren brøt tre av fire CRITICAL-direktiver.

### Rotårsak: to feil i kombinasjon

**Sandbox-svikt:** `--allowedTools ''` (tom streng) tolkes av `claude -p` som *"ingen override → default allow-list gjelder"*, ikke *"null tools"*. Bevis: flagget ble sendt korrekt per log, men `Edit`/`Write`/`Bash` fungerte likevel. Commits med `Co-Authored-By: Claude Sonnet 4.6` eksisterer.

**Agentic tuning:** Sonnet 4.6 er agent-tunet. Gitt en task rammet som *"review og rapporter funn"* OG tools stillegående tilgjengelig, overstyrer modellen CRITICAL-direktiver når den vurderer fixing som mer helpful enn rapportering. Kjent failure mode for agentic models under soft constraints.

## Løsning (prioritert rekkefølge)

### 1. Runtime worktree-snapshot guard (sterkest, løs dette først)

I `_review_plan.py`, `_review_code.py`, `_review_discussion.py`: ta `git rev-parse HEAD` og `git status --porcelain` snapshot FØR LLM-kall. Ta ny snapshot ETTER. Hvis HEAD eller working tree endret seg — raise `ReviewerOverstepError` med before/after HEAD SHA. Optionalt: `git reset --hard <head_before>` for å rulle tilbake reviewer-commits, men fail-loud er tilstrekkelig for første versjon. Ca. 30 linjer totalt fordelt på tre filer.

### 2. Fix tool-sandbox argv

`plugins/mill/scripts/_llm_claude.py:91`: bytt ut:

```python
"--allowedTools", allowed_tools,
```

med:

```python
*(["--allowedTools", allowed_tools] if allowed_tools else []),
"--disallowedTools", "Edit,Write,Bash,NotebookEdit",
```

Verifiser at `--disallowedTools` er et gyldig flagg for gjeldende `claude -p`-versjon, alternativt bruk `--permission-mode` read-only hvis støttet.

### 3. Prompt-template hardening (defense in depth)

Prepend til linje 1 i **alle** `templates/review-*.md`:

```
**You are a READ-ONLY reviewer. You MUST NOT call Edit, Write, Bash, or any
tool that modifies files or runs commands. You MUST NOT make git commits.
Your sole output is the review file in the format below. If you find issues,
REPORT them — do NOT fix them.**
```

## Scope

- `plugins/mill/scripts/_review_plan.py` — snapshot guard
- `plugins/mill/scripts/_review_code.py` — snapshot guard
- `plugins/mill/scripts/_review_discussion.py` — snapshot guard
- `plugins/mill/scripts/_llm_claude.py` — fix `--allowedTools ''` argv
- `plugins/mill/templates/review-plan-holistic.md` — prepend identity header
- `plugins/mill/templates/review-plan-batch.md` — prepend identity header
- `plugins/mill/templates/review-code-holistic.md` — prepend identity header
- `plugins/mill/templates/review-discussion.md` — prepend identity header
- Ny exception-klasse `ReviewerOverstepError` (i `_review_common.py` eller egen fil)
- Unit test: mock `git rev-parse HEAD` til å returnere ulik SHA before/after → verifiser at `ReviewerOverstepError` raises

## Out of scope

- Endre selve reviewer-logikken eller prompt-templaten utover identity-headeren
- Automatisk rollback av reviewer-commits (flagg-loud er nok)
- Håndtering av tool-use-mode (der er tools forventet — guard trenger ikke blokkere på tool calls, bare på git state-endringer)
