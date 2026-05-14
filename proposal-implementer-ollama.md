# Ollama implementer — background

## Why

Mill's implementation step is currently locked to Claude (Sonnet via `_implementer_sonnet.py`).
Mill plans are detailed enough that a smaller local model should be able to follow them step by step.
Running on a local GPU (RTX 5090) eliminates API cost, removes latency spikes, and allows the model
to run offline. Multiple machines on the same network can share one inference host.

## What needs to happen

1. **`_llm_ollama.py`** — thin LLM-provider wrapping the Ollama HTTP API (`/api/generate` or `/api/chat`).
   Accepts `model` (e.g. `qwen2.5-coder:32b`) and `base_url` (default `http://localhost:11434`) from
   config. Exposes `run_bulk(prompt_text)` consistent with `_llm_claude.py` and `_llm_gemini.py`.

2. **`_implementer_ollama.py`** — implementer module that calls `_llm_ollama.py`. Mirrors the shape of
   `_implementer_sonnet.py`. Reads `implementer.ollama.model` and `implementer.ollama.base_url` from
   `.millhouse/config.local.yaml` (or wiki `config.yaml` defaults).

3. **Startup utility** — PowerShell script (or Python helper) that ensures `ollama serve` is running
   and the configured model is pulled/loaded before mill tries to call it. Should be callable as a
   pre-flight check from mill-go or standalone.

4. **Config wiring** — add `implementer.backend: ollama` as a selectable option alongside `sonnet`.
   `base_url` defaults to `localhost:11434` but is overridable per machine in `config.local.yaml`,
   so machines without a GPU can point to the RTX-5090 host on the LAN.

## Dependencies / open questions

- Ollama's streaming API vs. blocking — decide which mode `_llm_ollama.py` uses (blocking simpler for v1).
- Model selection: start with `qwen2.5-coder:32b`; config-driven so any Ollama model works.
- Does the startup script belong in `millpy-*.py` or as a standalone `.ps1`?
- Context window limits: Ollama models have smaller context than Claude; may need to trim plan files
  passed to the implementer. Out of scope for v1 — fail loudly if prompt exceeds limit.

## Related

- `_implementer_sonnet.py` — reference implementation
- `_llm_gemini.py` — example of a second LLM provider
- `wiki/config.yaml` — where `implementer.backend` default should be documented
