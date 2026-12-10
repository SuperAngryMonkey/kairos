# OPERATIONS — kairos

## Run locally

```bash
python3.12 -m venv .venv && . .venv/bin/activate   # Python >= 3.10; macOS system python3 (3.9) will not work
pip install -e .            # or: pip install -r requirements.txt
export KAIROS_CLIENT_ID=... KAIROS_TENANT_ID=...
kairos-mcp auth             # one-time device-code sign-in
kairos-mcp status           # who is signed in, is Graph reachable
kairos-mcp                  # serve MCP on stdio (normally the client launches this)
```

End users: `uvx kairos-mcp` with the env block shown in `README.md`.

## Configuration (environment variable names only)

| Variable | Purpose |
|---|---|
| `KAIROS_CLIENT_ID` | Required. Application (client) ID of the user's own Entra app. Not a secret. |
| `KAIROS_TENANT_ID` | Directory ID; defaults to `organizations`. |
| `KAIROS_DEFAULT_PLAN` | Plan used when a call names none. |
| `KAIROS_CONFIG_DIR` | Base dir for cache/log/kill switch; default `~/.config/kairos`. |
| `KAIROS_TOKEN_CACHE`, `KAIROS_AUDIT_LOG`, `KAIROS_FLOW_FILE` | Override individual paths. |
| `KAIROS_DISABLED=1` | Kill switch (same as creating `DISABLED` in the config dir). |

No client secret exists. The only sensitive file is `token_cache.json` (refresh token), mode 600. It, `audit.log`, `.pending_flow.json` and `DISABLED` are gitignored.

## Tests

```bash
pip install pytest && pytest tests/test_tools.py     # offline, fake Graph
python tests/smoke_live.py [plan-name]               # live; writes to a real plan
```

## Release (maintainer only)

1. Bump `version` in `pyproject.toml` and both `version` fields in `server.json`; add a `docs/CHANGELOG.md` entry.
2. Commit, then push a tag `vX.Y.Z`. `.github/workflows/publish.yml` builds, smoke-tests the wheel in a clean venv (`kairos-mcp --version`), and publishes via PyPI Trusted Publishing (environment `pypi`, no token).
3. The MCP registry entry (`server.json`) is updated separately; that step is not scripted in this repo.

`workflow_dispatch` runs build + smoke only; publishing happens only for `refs/tags/v*`.

## Health / logs

- `kairos-mcp status` or the `kairos_auth_status` tool: signed-in account, Graph reachability, visible plan count.
- `~/.config/kairos/audit.log`: one line per write (login, create, complete, reopen).
- No daemon, port or service: the process lives only while the MCP client runs it.

## Troubleshooting

- **Every tool says to re-authenticate:** refresh token revoked or expired (password change, admin revocation, disuse). Run `kairos-mcp auth`, or `kairos_login` → `kairos_login_finish`.
- **`KAIROS_CLIENT_ID is not set`:** env block missing from the MCP client config.
- **A plan is missing:** `list_planner_plans(refresh=true)`; group-owned plans come via `/me/memberOf` (0.1.1+). The account must be a member of the plan.
- **Throttling:** Planner 429s are retried with `Retry-After` (up to 6 tries); chained calls pause 0.4 s.
- **Plan required:** more than one plan is visible and `KAIROS_DEFAULT_PLAN` is unset.
- **Everything refuses:** check for `~/.config/kairos/DISABLED` or `KAIROS_DISABLED=1`.
- **Device-code sign-in fails:** the Entra app needs "Allow public client flows" enabled.

## Backup

Nothing to back up beyond git. The token cache is disposable: `kairos-mcp logout`, then sign in again.
