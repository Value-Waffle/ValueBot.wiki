# Getting started

Install valuebot once, configure it once, and confirm it works — on whatever
harness you use. valuebot is one stdio MCP server plus five skills; only the
launcher file and the host app's configuration change between harnesses.

**Time:** about 10 minutes for the first harness; a few minutes per extra
harness, because the data is shared.

## What you get

All 19 tools, namespaced by the harness (Claude Code and `dsh` use
`mcp__<server>__<tool>`; LibreChat uses `<tool>_mcp_vw-mcp`):

| Module | Tools |
|:---|:---|
| core | `ping` · `citation_resolve` · `citation_view` |
| fundamentals | `symbol_resolve` · `company_profile` · `facts_query` · `facts_timeseries` · `facts_export` · `statement_get` |
| analysis | `ratio_catalog` · `ratio_compute` · `dcf_compute` |
| reports | `filing_list` · `report_sections` · `report_section` · `report_search` · `report_table` |
| thesis | `thesis_read` · `thesis_annotations` |

## Common prerequisites (all harnesses)

| Item | Check |
|:---|:---|
| A writable code directory | where valuebot's code lives (`<PLUGIN_ROOT>`) |
| A writable data directory | where valuebot keeps settings and downloads (`<PLUGIN_DATA>`) |
| `uv` (recommended) or Python 3.11–3.13 | `uv` builds the env; otherwise `run.sh` makes a venv |
| A real contact email | SEC requires a User-Agent that identifies you |
| A tool-calling model | any: DeepSeek, OpenCode Zen, OpenAI, Anthropic |

You do **not** install Python packages yourself. The launcher (`mcp/run.sh`)
uses `uv run` when `uv` is present and otherwise builds a host-local venv and
installs `requirements.txt`.

> **LibreChat only:** you also need LibreChat 0.8.8+ (Agent Plugins schema
> 1.0.0). Other harnesses have their own version notes in their install guide.

## Fastest path

1. If your harness is one of the five supported by the installer, run
   `./install.sh --harness <name>` from the `valuebot` directory. Supported
   names: `claude-desktop`, `claude-code`, `vscode`, `copilot-cli`, `gemini-cli`.
2. Otherwise, paste the two-key minimal snippet from
   [[40-Platforms-Overview]] and replace `<PLUGIN_ROOT>` with the absolute path
   to your valuebot directory.
3. Run `./setup.sh --doctor` to check the local setup.
4. Run `./setup.sh example-user@gmail.com` to configure the SEC contact identity.
5. Restart the client and expect 19 tools.

## The launch contract (reference)

This is the only thing harnesses disagree about *formatting*, never *content*.
It is derived from `mcp.json`. You do **not** need any of it to get started.

- **Command:** `sh`
- **Args:** `<PLUGIN_ROOT>/mcp/run.sh`
- **Transport:** stdio
- **Environment:** optional tuning; every variable has a default

`<PLUGIN_ROOT>` is the directory containing the `mcp/` folder. `<PLUGIN_DATA>`
is your writable data root and defaults to `~/.valuebot`; override it only if
you want a different directory. Every harness may point at the same
`<PLUGIN_DATA>`; caches and downloads are shared.

```dotenv
EDGAR_LOCAL_DATA_DIR=<PLUGIN_DATA>/edgar
EDGAR_RATE_LIMIT_PER_SEC=5
EDGAR_HTTP_TIMEOUT=30
VW_THESIS_ROOT=<PLUGIN_DATA>/theses
VW_MAX_HTML_MB=40
VW_MAX_FACTS_COMPANIES=100
VW_ENABLE_PRICE=0
VW_ARTIFACT_HTTP_PORT=0
UV_PROJECT_ENVIRONMENT=<PLUGIN_DATA>/uv-env
UV_CACHE_DIR=<PLUGIN_DATA>/uv-cache
UV_PYTHON_INSTALL_DIR=<PLUGIN_DATA>/uv-python
```

> **Path substitution — read before copying any snippet.** LibreChat is the only
> harness that expands `${PLUGIN_ROOT}` / `${PLUGIN_DATA}` for you. Everywhere
> else, replace every `<PLUGIN_ROOT>` and `<PLUGIN_DATA>` with absolute paths
> before saving. A server that fails to spawn with `spawn uv ENOENT` or a path
> error is almost always an unsubstituted `<...>`.

## One-time SEC identity (all harnesses)

**Why:** the SEC asks every program that downloads from it to include a contact
address. valuebot has no built-in address and will not fetch data until you
give it one.

**How:** from the plugin root (`<PLUGIN_ROOT>`), run once:

```bash
cd <PLUGIN_ROOT>/
./setup.sh example-user@gmail.com
```

The address must be a real mailbox; addresses containing `example.com` are
rejected. This writes `identity.json` into your data root. To check it, re-run
with `--show`; to replace it, run with the new address; to remove it, run
`--reset`.

Until this is done, every data tool returns the expected, non-fatal envelope:

```json
{"ok": false, "error": {"code": "identity_not_configured", ...}}
```

That error means the wiring is correct and only the identity is missing — it is
not a harness problem.

## Shared data root (all harnesses)

Choose one writable `<PLUGIN_DATA>` and point every harness at it. The SQLite
caches, the SEC HTTP cache and the artifact store are shared, so switching
harness reuses everything already downloaded. Do not copy data per harness:
duplicate roots waste disk, force repeated downloads, and can make results
differ between clients. Keep the code root (`<PLUGIN_ROOT>`) separate from the
data root so upgrades never overwrite your setup.

## Verify it worked (all harnesses)

`ping` is the health check. It needs no SEC identity and returns no citation:

```json
{"ok": true, "module": "core", "tool": "ping",
 "data": {"server": "valuebot", "version": "0.2.0",
          "modules": {"fundamentals": {"status": "ready"},
                      "analysis": {"status": "ready"},
                      "reports": {"status": "ready"},
                      "thesis": {"status": "ready"}},
          "identity_configured": false}}
```

All four modules must read `ready`.

### General verification checklist

| Check | Expected |
|:---|:---|
| Server spawned | 19 tools (core 3, fundamentals 6, analysis 3, reports 5, thesis 2) |
| `ping` | 4 modules `ready` |
| `symbol_resolve("AAPL")` | CIK 320193, name Apple Inc. |
| `filing_list("AAPL", forms=["10-K"])` | recent accessions, newest first |
| `ratio_compute("AAPL", ["roe"])` | numeric value plus citations |
| `dcf_compute("AAPL", assumptions_only=true)` | assumption table, WACC flagged `default` |

If any step fails, see your harness's install guide and
[[17-Troubleshooting-and-FAQ]] (in the user guide set).

## Choose your harness

| Harness | Status | Install guide |
|:---|:---|:---|
| LibreChat | ✅ Shipped | [[41-LibreChat]] |
| Claude Code | ✅ Supported | [[44-Claude-Code]] |
| Claude Desktop (app) | ✅ Supported | [[45-Claude-Desktop]] |
| OpenAI Codex CLI | ✅ Supported | [[46-Codex]] |
| GitHub Copilot (VS Code) | ✅ Supported | [[47-Copilot]] |
| ChatGPT (Desktop & web) | 🔌 Needs public HTTPS tunnel | [[48-ChatGPT]] |
| DeepSeek Harness (`dsh`) | 🚧 Developer preview | [[49-DeepSeek]] |
| Gemini CLI | ✅ Supported | [[4A-Gemini-CLI]] |
| Hermes Agent | ✅ Supported | [[4B-Hermes]] |
| OpenCode | ✅ Supported | [[4C-OpenCode]] |
| Open WebUI | 🔌 Needs `mcpo` bridge | [[4D-Open-WebUI]] |
| Pi (`pi.dev`) | ✅ Supported | [[4E-Pi-Agent]] |

Next: [[11-Requirements]] and [[12-Installation-Options]], or jump to
[[40-Platforms-Overview]] for your specific harness.
