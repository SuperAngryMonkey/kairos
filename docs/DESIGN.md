# DESIGN — kairos

## Shape

One Python module, `server.py` (~820 lines), built on the `mcp` SDK (`@mcp.tool()`), `msal` for auth and `requests` for Microsoft Graph. Packaged with hatchling; the wheel contains only `server.py`. Transport is **stdio** only — the MCP client spawns the process locally. No server, no database, no hosted component.

## Components

| Part | Role |
|---|---|
| Auth (`_cache`, `_app`, `_token`, `_device_flow`) | MSAL `PublicClientApplication`, device-code flow, `SerializableTokenCache` persisted to `token_cache.json` (mode 600). The pending device flow is kept in `.pending_flow.json` so `kairos_login` / `kairos_login_finish` can span two tool calls. |
| Graph client (`_graph`, `_paged`) | One request helper against `https://graph.microsoft.com/v1.0`; 30 s timeout; retries 429/5xx up to 6 times honouring `Retry-After`; 0.4 s gap between chained calls. `_paged` follows `@odata.nextLink`. |
| Plan discovery (`_all_plans`, `_load_plans`) | Union of `/me/planner/plans` and the plans of each group from `/me/memberOf` (0.1.1). Plans + buckets cached in memory for 300 s; `refresh=true` re-reads. |
| Resolution (`_resolve_plan`, `_resolve_bucket`) | Name (case-insensitive, unambiguous partial) or ID. Falls back to `KAIROS_DEFAULT_PLAN`, then to the only visible plan; otherwise asks. No bucket given → the plan's first bucket. |
| Tools | `kairos_login`, `kairos_login_finish`, `kairos_auth_status`, `list_planner_plans`, `create_planner_task`, `create_planner_bucket`, `list_planner_tasks`, `complete_planner_task`. |
| Guards | `_safe` wrapper turns exceptions into messages; kill switch (`DISABLED` file or `KAIROS_DISABLED=1`); `_audit` appends every write with a UTC timestamp. |
| CLI (`main`) | `kairos-mcp` (serve), `auth`, `status`, `logout`, `--version`. |

## Data flow — create a task

1. Resolve plan, then bucket (cached IDs).
2. `POST /planner/tasks` with title, bucket, optional due date (validated as an ISO calendar date), and `orderHint " !"` to pin it to the top of the column.
3. If notes are given (max 30,000 chars): `GET /planner/tasks/{id}/details` for the ETag, then `PATCH` with `If-Match`.
4. Audit-log the write; return the task ID and a Planner URL.

Completion uses the same ETag pattern on the task itself (`percentComplete` 100, or 0 with `reopen=true`).

## Key decisions (visible in code / README)

- **No delete, no edit of existing tasks.** Not exposed as tools; the token could do it, the code does not. See `SECURITY.md`.
- **Bring-your-own Entra app.** No shared client ID; `KAIROS_CLIENT_ID` is required, tenant defaults to `organizations`.
- **Single scope** `https://graph.microsoft.com/Tasks.ReadWrite`, fully qualified so it works with the `/organizations` authority.
- **Ambiguity refusal.** `complete_planner_task(title=…)` completes only on a unique open-task match; otherwise it lists candidates with IDs.
- **Idempotent buckets.** Creating an existing bucket name returns the existing bucket.
- **Separate from iris** on purpose: iris's guarantee is enforced by the consent scope, kairos's by code.

## Tests

- `tests/test_tools.py` — pytest against a fake Graph: plan listing incl. group-owned plans, default-plan env, create with notes/due, bad date, unknown bucket, bucket idempotency, filters, complete/reopen, title ambiguity, kill switch, auth errors, 429 retry.
- `tests/smoke_live.py` — live run against a real plan; creates a `kairos-smoke` bucket and leaves completed tasks behind (no delete).
