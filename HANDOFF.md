# HANDOFF — kairos

**State as of 2026-12-09.** Released and public. Current version **0.1.1** (tagged `v0.1.1`, 2026-09-27). No code changes since then; the 2026-12-09 commits are documentation only.

## What it is

A local **stdio** MCP server for Microsoft Planner: create tasks and buckets, list plans/buckets/tasks, complete or reopen tasks. Delegated device-code sign-in against the user's own Entra app, Graph scope `Tasks.ReadWrite` only. There is deliberately no delete tool. Sibling of iris (mail MCP that cannot send).

## Where it runs / how it is distributed

- **Source:** GitHub `SuperAngryMonkey/kairos` (public, MIT).
- **Package:** PyPI `kairos-mcp` (`uvx kairos-mcp` / `pip install kairos-mcp`), entry point `kairos-mcp = server:main`.
- **MCP registry:** `io.github.SuperAngryMonkey/kairos` (`server.json`).
- **Release pipeline:** `.github/workflows/publish.yml` — PyPI Trusted Publishing on a `v*` tag push. No API token in the repo.
- **Runtime:** launched by the MCP client as a child process on the user's machine. State lives in `~/.config/kairos/` (token cache, audit log, kill switch).

## Recent changes

- **2026-12-09:** `CHANGELOG.md` moved into `docs/`; `CLAUDE.md`, `HANDOFF.md`, `docs/DESIGN.md`, `docs/OPERATIONS.md` added.
- **2026-09-27 (0.1.1):** plan discovery also walks `/me/memberOf` and unions in group-owned plans, because `/me/planner/plans` was observed to omit them. Test fake extended to cover it.
- **2026-09-19 (0.1.0):** initial release; scope fully qualified for the `/organizations` authority; `server.json` description trimmed under 100 chars.

## Needs attention / loose ends

- `SECURITY.md` sits at the repo root (audit reports it as "misplaced"). Left there on purpose: `pyproject.toml` ships it in the sdist and README links to it.
- `pyproject.toml` sdist `include` lists `docs/CHANGELOG.md` (already updated for the move). If docs move again, update that list or the sdist build will silently drop them.
- README does not link to `docs/` (DESIGN/OPERATIONS/CHANGELOG). Optional.
- Any future release needs `pyproject.toml` version, `server.json` (two `version` fields) and `docs/CHANGELOG.md` bumped together before tagging.
- Working tree was clean at the time of writing (only ignored `.venv/`, `.pytest_cache/`, `__pycache__/`).

## Where to look

- `README.md` — install, Entra setup, tools, CLI.
- `SECURITY.md` — scope, what the code does and does not do with it.
- `docs/DESIGN.md`, `docs/OPERATIONS.md`, `docs/CHANGELOG.md`.
- `server.py` — the whole server (single file).
- `tests/test_tools.py` (offline, fake Graph) and `tests/smoke_live.py` (live, real plan).
