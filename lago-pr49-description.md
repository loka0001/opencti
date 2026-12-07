Closes #30

Ports the granular `where` labels from the JS SDK, so `on_error` tells you which stage lost a usage event:

- **`adapter.<provider>`**: the provider response couldn't be turned into usage, i.e. provider drift. Bedrock uses `adapter.bedrock_converse` / `adapter.bedrock_invoke` for its split paths. This replaces `emit` at every wrapper site (16 on `main`).
- **`wrapper.<provider>`**: interception failed before the adapter ran, e.g. an unreadable Bedrock body, a missing `get_final_message`, or a client without `.messages` / `.chat`.
- **`shutdown_drain`**: failures and unsent events in the final drain, including the drain time budget running out (which was log-only before).

The README now has a `where` table, and the CHANGELOG has an entry under *Changed*, since alerts matching `emit` / `send_batch` need the new labels.

Notes for review:
- I removed the per-wrapper `logger.warning` calls because `SDK._report_error` already logs a warning. On `main`, every adapter failure was logged twice (`lago: openai emit failed: …` and `lago emit failed: …`).
- Behaviour change: an Anthropic/Mistral client with no `.messages` / `.chat` now reports through `on_error` at wrap time instead of only logging.

Testing: `make check` passes (ruff, ruff format, mypy, 985 unit tests). There are new tests for the per-provider adapter labels (OpenAI, Gemini, Mistral, Anthropic), the Bedrock adapter/wrapper split, and the shutdown-drain labels. They fail on `main` and pass on this branch.

I used an AI coding assistant while working on this, and reviewed and tested the changes myself.
