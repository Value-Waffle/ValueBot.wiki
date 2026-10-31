# valuebot on OpenAI Codex CLI

Installs the valuebot stdio MCP server, five shared skills, and six Codex persona
prompts. See [[40-Platforms-Overview]] for the canonical launch contract.

> Codex marks `~/.codex/prompts/` deprecated in favour of skills. The persona
> prompts are best-effort; install them as project or user skills when possible.

## Prerequisites

Set `PLUGIN_ROOT` and `PLUGIN_DATA` to absolute paths — Codex CLI does **not**
expand `${VAR}` or `~` in this configuration. Run the one-time SEC identity
setup:

```bash
cd <PLUGIN_ROOT>/
./setup.sh example-user@gmail.com
```

## User configuration

Create or edit `~/.codex/config.toml`. Replace `<PLUGIN_ROOT>` and
`<PLUGIN_DATA>` with absolute paths.

```toml
[mcp_servers.vw-mcp]
command = "sh"
args = ["<PLUGIN_ROOT>/mcp/run.sh"]
env_vars = []
cwd = "<PLUGIN_ROOT>/mcp"
startup_timeout_sec = 20
tool_timeout_sec = 120
default_tools_approval_mode = "prompt"

[mcp_servers.vw-mcp.env]
EDGAR_LOCAL_DATA_DIR = "<PLUGIN_DATA>/edgar"
EDGAR_RATE_LIMIT_PER_SEC = "5"
EDGAR_HTTP_TIMEOUT = "30"
VW_MAX_HTML_MB = "40"
VW_MAX_FACTS_COMPANIES = "100"
VW_ENABLE_PRICE = "0"
VW_ARTIFACT_HTTP_PORT = "0"
VW_ARTIFACT_HTTP_HOST = 127.0.0.1
VW_ARTIFACT_PUBLIC_BASE_URL = ""
UV_PROJECT_ENVIRONMENT = "<PLUGIN_DATA>/uv-env"
UV_CACHE_DIR = "<PLUGIN_DATA>/uv-cache"
UV_PYTHON_INSTALL_DIR = "<PLUGIN_DATA>/uv-python"
```

Codex has no `type` key and no `env_file` key for this server. The `env` table is
optional — every key has a default in `mcp/core/config.py`.

For a project-scoped setup, place the same block in `.codex/config.toml` at the
project root; Codex applies project configuration only to trusted projects.

## Skills and personas

```bash
mkdir -p .agents/skills
cp -R <PLUGIN_ROOT>/skills/grounded-citation .agents/skills/
cp -R <PLUGIN_ROOT>/skills/hypothesis-analysis .agents/skills/
cp -R <PLUGIN_ROOT>/skills/ratio-analysis .agents/skills/
cp -R <PLUGIN_ROOT>/skills/dcf-valuation .agents/skills/
cp -R <PLUGIN_ROOT>/skills/semantic-report-reading .agents/skills/
```

For user-wide availability, copy into `~/.agents/skills/`. Codex discovers skills
from `.agents/skills/` and does **not** scan `.codex/skills/`. The six persona
files are in `personas/`; copy or adapt them as skills under `.agents/skills/`.

## Approvals

`default_tools_approval_mode = "prompt"` is the safe default but interrupts the
`citation_view` evidence flow. Inside a trusted project, `"auto"` is recommended
for a smoother evidence workflow; keep `"prompt"` for untrusted projects.

## Troubleshooting

- **Launcher or path errors:** replace every `<PLUGIN_ROOT>` / `<PLUGIN_DATA>`
  placeholder; Codex does not expand `~` or env vars. Test with
  `sh <PLUGIN_ROOT>/mcp/run.sh`.
- **`identity_not_configured`:** run `./setup.sh example-user@gmail.com`, then
  reconnect.
- **Skills not discovered:** confirm files are under `.agents/skills/` (project)
  or `~/.agents/skills/` (user). `.codex/skills/` is not scanned.
- **Tools not listed:** confirm the project is trusted, the config parses, the
  `sh <PLUGIN_ROOT>/mcp/run.sh` command starts, and the approval prompt was
  accepted. 19 tools: core 3, fundamentals 6, analysis 3, reports 5, thesis 2.
