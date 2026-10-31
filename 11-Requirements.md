# Requirements

valuebot is model-agnostic and needs almost nothing from you beyond a writable
directory, a Python runtime (managed for you), and a contact email for the SEC.

## At a glance

| Requirement | Version | Notes |
|:---|:---|:---|
| LibreChat | 0.8.8+ | Agent Plugins schema 1.0.0 (LibreChat only) |
| A tool-calling model | any | DeepSeek, OpenCode Zen, OpenAI, Anthropic, Qwen |
| Python (managed by the launcher) | 3.11–3.13 | 3.12 recommended; `uv` builds it |
| A contact email | — | one-time SEC User-Agent setup |
| `uv` (recommended) | any recent | otherwise the launcher builds a venv |

You do **not** install Python packages yourself. The launcher (`mcp/run.sh`)
uses `uv run --project` when `uv` is on `PATH`, and otherwise builds a
host-local venv at `$PLUGIN_DATA/venv` and installs `requirements.txt`.

## Per-harness notes

| Harness | Extra requirement |
|:---|:---|
| LibreChat | LibreChat 0.8.8+ with Agent Plugins enabled |
| Claude Code / Claude Desktop | Claude Code 1.x or the Claude Desktop app |
| Codex CLI | OpenAI Codex CLI |
| Copilot (VS Code) | GitHub Copilot Chat in VS Code |
| ChatGPT | A public HTTPS tunnel (no stdio) — see [[48-ChatGPT]] |
| DeepSeek (`dsh`) | Developer preview |
| Gemini CLI | Gemini models only — no OpenAI-compatible provider |
| Open WebUI | `mcpo` bridge — see [[4D-Open-WebUI]] |
| Others | Any client that can launch a stdio MCP server |

## Data directories

| Path | Contents | Rebuildable | Back up |
|:---|:---|:---|:---|
| `${PLUGIN_DATA}/identity.json` | SEC User-Agent | no (re-run setup) | optional |
| `${PLUGIN_DATA}/modules/fundamentals/cache.sqlite` | companies, ~25k facts per issuer, TTL cache | yes | no |
| `${PLUGIN_DATA}/modules/analysis/cache.sqlite` | 24 h metric results | yes | no |
| `${PLUGIN_DATA}/modules/reports/manifest.sqlite` | filing index, artifact manifest | yes | no |
| `${PLUGIN_DATA}/modules/reports/artifacts/{cik}/` | parsed semantics + raw HTML (gzip) | yes | no |
| `${PLUGIN_DATA}/modules/thesis/index.sqlite` | vault lookup index | yes | no |
| `${PLUGIN_DATA}/edgar/` | edgartools HTTP cache | yes | no |
| `${VW_THESIS_ROOT}/{TICKER}/` | your thesis documents | **no** | **yes** |

The vault is the only irreplaceable data. Everything else re-downloads from SEC
on demand.

## What not to commit

`valuebot/.gitignore` already excludes:

```
.venv/  .pytest_cache/  __pycache__/  *.py[cod]
.probe-live/  .test-data/  identity.json
.env  .env.*  (!.env.example)
```

See [[12-Installation-Options]] for the install commands and
[[13-Configuration]] (user guide) for the full environment-variable table.
