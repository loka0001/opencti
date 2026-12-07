<!-- PR for koyeb/koyeb-cli — base: master (check the default branch), head: loka0001:fix/hide-organization-token-debug -->

# Hide the organization token in the --debug response dump

Fixes #116

When the config has an `organization`, every command first calls `POST /v1/organizations/{id}/switch`, whose response body carries the token used for the rest of the session. `DebugTransport` already replaced the `Authorization` request header with a placeholder, but dumped response bodies verbatim. As a result, `koyeb app list --debug` printed the organization token.

This PR redacts the `id` of any `"token"` object in the response dump unless `--debug-full` is set. The placeholder is the one already used for the request header (`<HIDDEN, add --debug-full to show the token>`). Every endpoint that returns a `LoginReply` gets the same treatment (switch, unscope, refresh, login). Other fields (`user_id`, `organization_id`, `expires_at`) stay visible, so the debug output remains useful.

**Testing**
- `TestDebugTransportHidesTheOrganizationToken` goes through the real path (`getApiClient` → `GetOrganizationToken`) against an `httptest` server. It checks three things: the token is absent from the log by default, the CLI still receives it, and `--debug-full` shows it. It fails without the change.
- `TestRedactResponseDump` covers compact and indented JSON, `id` positioned after other fields, and `id` fields that don't belong to a token (left alone).
- `go test ./...`: all packages pass. `golangci-lint run ./...`: 0 issues. `gofmt` is clean.

**Note:** the redaction is a regex on the dump, mirroring the existing `Authorization` handling. It targets small JSON bodies like `LoginReply`. A chunked response that split a token across chunk boundaries wouldn't be caught, but these replies are short and sent with `Content-Length`.

I used an AI coding assistant while working on this, and reviewed and tested the change myself.
