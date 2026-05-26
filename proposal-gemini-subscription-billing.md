# Gemini subscription billing — background

## Why

Mill's `_llm_gemini.py` uses a Gemini API key, which bills per token. The operator already
has a Google One AI Premium subscription that includes Gemini Advanced at a flat monthly rate.
The official Gemini CLI (`gemini`) authenticates via OAuth against the Google account and draws
from the subscription quota instead of the pay-per-token API. This means every review call via
Mill costs real money even though the subscription is already paid for.

## What needs to happen

Investigate whether `_llm_gemini.py` can be changed to route calls through the subscription
quota instead of the API key. Two candidate approaches:

1. **Gemini CLI as subprocess** — invoke `gemini` CLI and capture output, the way some tools
   shell out to `claude`. Simplest if the CLI has a non-interactive/pipe mode.
2. **OAuth-based API access** — use Google OAuth2 credentials (Application Default Credentials
   or a service-account-style flow) to call the Gemini REST API under the subscription billing
   context, if Google exposes that endpoint.

If neither is feasible (Google may not expose subscription quota to third-party API calls at all),
document the finding and close the task.

## Dependencies / open questions

- Does Google actually allow subscription quota to be consumed via API/CLI calls, or is it
  strictly limited to the Gemini web/app interface?
- Does the Gemini CLI support non-interactive stdin/stdout mode suitable for scripting?
- Is the OAuth flow machine-friendly (refresh tokens, headless auth) or does it require a
  browser on every run?

## Related

- `plugins/mill/scripts/_llm_gemini.py` — current implementation using API key
- `implementer-ollama` task — parallel effort to add a local/free inference backend
