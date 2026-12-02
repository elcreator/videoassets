# eMCP demo coverage

Every usage in the eMCP README, DOCS.md, its manager pages and its artisan commands, mapped to the clip that shows
it, or to the reason it is not recorded.

**Setup.** All clips were recorded against Evolution CMS 3.5.12 (the export reports 3.5.11) with eMCP at commit `e979961`, PHP 8.4 and SQLite. The MCP client on screen is always the official MCP Inspector 2.17.0 (Streamable HTTP, Bearer token). No AI client and no API key was used.

**Tokens.** Tokens shown on screen were created on a throwaway local site and deleted right after recording.

## Manager pages

| Usage | Clip |
|---|---|
| Tools → MCP settings page (`{manager_url}/emcp/settings`) | 01-mcp-settings, 13-write-tools-disabled |
| Switch: Enable eMCP | 01 (shown) |
| Switch: Manager endpoint (`mode.internal`) | 01 (shown); the endpoint is used in 15 |
| Switch: API endpoint (`mode.api`) | 01 (shown); the endpoint is used in 03–14 |
| Switch: Require token scopes (`auth.require_scopes`) | 01 (shown); enforced in 12 |
| Switch: Allow write tools (`security.enable_write_tools`) | 01 (switched on), 13 (switched off → `tool_denied`) |
| Switch: Allow destructive tools, Allow writing backend code | 01 (shown, off by default). Not exercised: eMCP itself ships no tool marked `DestructiveSite` or `ExecutesCode`. Only extension tools (e.g. elcreator/aimage, not installed here) use these gates. |
| Switch: Token self-service page (`tokens.self_service`) | 01 (shown); the tokens page itself is in 02 and 14 |
| Switch: Rate limiting | 01 (shown); enforced in 20 |
| Switch: Audit log | 01 (shown); the log is in 20 |
| Switch: Streaming responses (SSE) | 01 (shown, off by default). Not recorded: the Inspector shows the same result either way. |
| Tools → MCP tokens page (`{manager_url}/emcp/tokens`): create with name, scopes, expiry | 02-create-token |
| Token shown once, then only its prefix | 02 |
| Ready-made connection snippets (`claude mcp add --transport http ...`, Codex `config.toml`) | 02 (shown as text on screen; no AI client was run) |
| Revoke a token from the page | 14-revoke-token |
| Manager Actions log rows "Saved/Created/Published resource via MCP" | 09-write-update |
| sTask Task Manager shows the dispatched MCP call | 19-async-dispatch |

## Endpoints and protocol

| Usage | Clip |
|---|---|
| API endpoint `POST /mcp/content`, Streamable HTTP, Bearer personal access token | 03-inspector-connect |
| `initialize` (server info, protocol 2025-11-25, session id, capabilities) | 03 (Connection Info dialog) |
| `tools/list` (14 tools, descriptions, input schemas, read-only/destructive hints) | 04-tools-list |
| Manager-session endpoint `POST /{manager_prefix}/{handle}` (`/manager/emcp/content`), session cookie + CSRF + `emcp` permission | 15-manager-session-route (via a small demo module that is labelled as such) |
| Async dispatch `POST /mcp/content/dispatch` → 202 + `task_id` + `trace_id` | 19-async-dispatch |
| Idempotency-Key → `"reused": true` for the same payload | 19 |
| `queue.driver=stask`, worker `emcp_dispatch`, completed task in sTask | 19 |
| `queue.failover` (`sync`/`fail` when sTask is missing) | Not recorded: sTask is installed as a hard dependency, so the fallback cannot happen in this stack. |
| `GET` on the manager MCP endpoint answers 405 (README "Install verification") | Not recorded: this is a one-line curl with a session cookie and adds nothing visual. |
| Rate limit: server `rate_limit.per_minute` (30 for `content`) → 429 | 20-rate-limit-audit-log |
| Audit log `storage/logs/emcp-*.log` (method, status, actor, trace id, duration) | 20. Observed: calls refused by the middleware (here the 429s) are not written to the audit log. |
| Trace id header (`X-Trace-Id`) | 19 (the `trace_id` returned by dispatch). Not shown as a header. |
| Payload/result limits (`limits.*`), depth/limit/offset caps | Not recorded (hard to show meaningfully); the limits and pagination meta are visible in 05–08 results. |
| `security.allow_servers`, `security.deny_tools` (config-file only) | Not recorded: these are config-file only and have no UI. 13 shows the same `tool_denied` refusal path driven by the write switch. |

## Auth, scopes and refusals

| Usage | Clip |
|---|---|
| Personal access tokens run as the token's user (role, permissions, document groups) | 09 (caption; the write ran with admin's `save_document`); 12 |
| Scope `mcp:read` only → `tools/call` refused 403 `scope_denied` | 12-scope-enforcement |
| Scope `mcp:read` + `mcp:call` → `evo.write.*` refused 403 (needs `mcp:write`) | 12 |
| Scope `mcp:write` with write tools on → writes succeed | 09, 10, 11 |
| Write tools switched off → 403 `tool_denied` even with `mcp:write` | 13-write-tools-disabled |
| Revoked token → 401 `invalid_token` | 14-revoke-token (the Inspector then probes OAuth discovery, which the site does not offer) |
| Scopes `mcp:destructive`, `mcp:code`, `mcp:admin` | 02 (offered on the token form). Not exercised: no built-in tool needs them (see above). |
| Token expiry | 02 (30 days chosen; the expiry date is listed) |
| `auth.mode = sapi_jwt` (seiger/sapi JWT) and `none` | Not recorded: the README's default and recommended mode is `pat`. A JWT setup needs sApi configuration plus a token endpoint flow that is outside this demo. |
| A token for a non-admin user (e.g. Editor maria) | 16 (`emcp:token:create maria ...`). Calls with it are not recorded: the seeded Editor role lacks the `emcp` permission, so the API answers with error `forbidden`, as the README's step 1 describes. |

## Tools (all 14)

| Tool | Clip |
|---|---|
| `evo.content.tree` | 05-read-content (also 15 via the manager session) |
| `evo.content.search` (structured filters, pagination) | 05 |
| `evo.content.search` with `with_tvs`, `tv_filters` | 06-read-tvs-navigation |
| `evo.content.search` with `tv_order` | Not shown separately. It was checked while building the demo: it works together with `with_tvs` and fails without it (bug 4 in the kit's NOTES). |
| `evo.content.get` | 05 |
| `evo.content.ancestors` | 06 |
| `evo.content.siblings` | 06 |
| `evo.elements.list` | 07-read-elements |
| `evo.elements.get` | 07 |
| `evo.model.list` (allowlisted fields; User, UserAttribute) | 08-read-users-models |
| `evo.model.get` (UserRole) | 08 |
| `evo.write.content.update` (+ manager tree, document editor, manager_log, front end) | 09-write-update |
| `evo.write.content.create` | 10-write-create-publish |
| `evo.write.content.publish` | 10 |
| `evo.write.elements.save` (chunk) | 11-write-elements-cache |
| `evo.write.cache.clear` | 11 |

## Artisan commands

| Command | Clip |
|---|---|
| `emcp:token:create` | 16-artisan-token-commands |
| `emcp:token:list` (+ `--all`) | 16 |
| `emcp:token:revoke` | 16 |
| `emcp:list-servers` | 16, 17 |
| `emcp:test` (content server) | 16 |
| `emcp:test --server=<handle>` (third-party server) | 17-scaffold-custom-server |
| `emcp:sync-workers` | 19-async-dispatch |
| `make:mcp-tool`, `make:mcp-server` | 17 shows the bug: "not defined" under plain `php artisan`. The commands then work through a demo wrapper that only enables Laravel's command loader. |
| `make:mcp-resource`, `make:mcp-prompt` | Not recorded: they are blocked by the same bug as `make:mcp-tool`. They are generators like the two in 17, and eMCP's content server exposes 0 resources and 0 prompts. |
| `mcp:start content-local` (stdio transport), `mcp:inspector` | Not recorded: blocked by the same bug ("There are no commands defined in the mcp namespace"). A stdio session would also need an AI client or the stdio Inspector attached to a container process. |
| `vendor:publish --tag=emcp-config`, `--tag=emcp-mcp-config` | Used by the demo stack's setup (entrypoint). Not shown on screen. |
| `vendor:publish --tag=emcp-stubs` | Not recorded (it only copies stub files). |

## Extending

| Usage | Clip |
|---|---|
| Third-party server class registered in `core/custom/config/mcp.php`, own route `/mcp/harbor`, tool outside the reserved `evo.*` namespace | 17-scaffold-custom-server |
| The custom tool in `tools/list` and called through the Inspector with the same token/scope rules | 18-custom-tool-in-inspector |
| `ToolProvider` contract / `extra_tools` (tools contributed by another extra, e.g. elcreator/aimage) | Not recorded: there is no extra in this stack that ships tools. Installing aimage would need its API key, which this demo must not use. |
| `WritesSite` / `DestructiveSite` / `ExecutesCode` / `RequiresPermission` markers | Indirectly: the built-in write tools are `WritesSite` (gated in 12 and 13). The others have no built-in users. |

## Not recordable / out of scope

| README item | Reason |
|---|---|
| Claude Code skills marketplace (`claude plugin marketplace add`, `claude plugin install emcp@evolution-cms`) | It needs an AI client, which this brief forbids. The connection snippets are shown in 02. |
| Connecting Claude Code / Codex for real | Same reason: no AI client. The Inspector is the MCP client in every clip. |
| `docker/` "Try it in Docker" and `docker/smoke.sh` | This demo uses its own compose stack (adapted from the package's entrypoint, on Evolution 3.5.12). The package's Docker flow itself is not recorded. |
| `make demo-all`, `composer run check/ci:check/benchmark:*/test:integration:*`, `make test` | Repository CI/dev tooling, not a site usage. |
| `eAi` / `dAi` interop | These are separate products and are not installed here. |
