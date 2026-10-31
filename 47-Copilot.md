# valuebot on GitHub Copilot

Installs the valuebot stdio MCP server, five shared skills, and six Copilot agent
personas. See [[40-Platforms-Overview]] for the canonical launch contract.

## Prerequisites

Set `PLUGIN_ROOT` to the absolute path of this repository and choose a writable
`PLUGIN_DATA`. The VS Code format requires absolute paths. The portable Copilot
CLI format supports braced `${VAR}` expansion but does not expand `~`. Run the
one-time SEC identity setup:

```bash
cd <PLUGIN_ROOT>/
./setup.sh example-user@gmail.com
```

## (0) Guided install in VS Code

Open the Command Palette → **MCP: Add Server** → **Command (stdio)**. Enter `sh`
as the command, add `<PLUGIN_ROOT>/mcp/run.sh` as the argument, save to the
workspace. Or run `./install.sh --harness vscode` from the `valuebot` directory.

## (A) VS Code MCP configuration

Create `.vscode/mcp.json`. Replace `<PLUGIN_ROOT>` and `<PLUGIN_DATA>` with
absolute paths; this format does not expand variables or `~`.

```json
{
  "servers": {
    "vw-mcp": {
      "type": "stdio",
      "command": "sh",
      "args": ["<PLUGIN_ROOT>/mcp/run.sh"],
      "env": {
        "EDGAR_LOCAL_DATA_DIR": "<PLUGIN_DATA>/edgar",
        "EDGAR_RATE_LIMIT_PER_SEC": "5",
        "EDGAR_HTTP_TIMEOUT": "30",
        "VW_MAX_HTML_MB": "40",
        "VW_MAX_FACTS_COMPANIES": "100",
        "VW_ENABLE_PRICE": "0",
        "VW_ARTIFACT_HTTP_PORT": "0",
        "VW_ARTIFACT_HTTP_HOST": "127.0.0.1",
        "VW_ARTIFACT_PUBLIC_BASE_URL": "",
        "UV_PROJECT_ENVIRONMENT": "<PLUGIN_DATA>/uv-env",
        "UV_CACHE_DIR": "<PLUGIN_DATA>/uv-cache",
        "UV_PYTHON_INSTALL_DIR": "<PLUGIN_DATA>/uv-python"
      }
    }
  }
}
```

## (B) Portable Copilot MCP configuration

For Copilot CLI, create `.mcp.json` at the workspace root or
`~/.copilot/mcp-config.json`. This format uses `mcpServers`, has no `type` key,
supports braced `${VAR}` expansion, and does not support `envFile`.

```json
{
  "mcpServers": {
    "vw-mcp": {
      "command": "sh",
      "args": ["${PLUGIN_ROOT}/mcp/run.sh"],
      "env": {
        "EDGAR_LOCAL_DATA_DIR": "${PLUGIN_DATA}/edgar",
        "EDGAR_RATE_LIMIT_PER_SEC": "5",
        "EDGAR_HTTP_TIMEOUT": "30",
        "VW_MAX_HTML_MB": "40",
        "VW_MAX_FACTS_COMPANIES": "100",
        "VW_ENABLE_PRICE": "0",
        "VW_ARTIFACT_HTTP_PORT": "0",
        "VW_ARTIFACT_HTTP_HOST": "127.0.0.1",
        "VW_ARTIFACT_PUBLIC_BASE_URL": "",
        "UV_PROJECT_ENVIRONMENT": "${PLUGIN_DATA}/uv-env",
        "UV_CACHE_DIR": "${PLUGIN_DATA}/uv-cache",
        "UV_PYTHON_INSTALL_DIR": "${PLUGIN_DATA}/uv-python"
      }
    }
  }
}
```

## Skills and personas

```bash
mkdir -p .github/skills
cp -R <PLUGIN_ROOT>/skills/grounded-citation .github/skills/
cp -R <PLUGIN_ROOT>/skills/hypothesis-analysis .github/skills/
cp -R <PLUGIN_ROOT>/skills/ratio-analysis .github/skills/
cp -R <PLUGIN_ROOT>/skills/dcf-valuation .github/skills/
cp -R <PLUGIN_ROOT>/skills/semantic-report-reading .github/skills/
```

Copy the six `.agent.md` persona files into `.github/agents/`. The orchestrator
references the other five as subagents.

### Tool identifiers in persona frontmatter

Persona files name MCP tools as `vw-mcp_<tool>`. VS Code has changed how it
renders MCP tool identifiers between releases — confirm the exact string in the
Tools picker; if they differ, update the `tools:` list in each `.agent.md`. Tools
the harness cannot resolve are silently dropped.

## Approvals and permissions

Copilot may prompt for approval on each MCP tool call. For unattended
`citation-view` workflows, configure `chat.tools.autoApprove` narrowly for the
relevant `vw-mcp_*` tools; do not broadly auto-approve all tools.

## GitHub Copilot Desktop

No documented Copilot Desktop MCP config format was found as of 2026-10-27. As a
best effort, use the portable Copilot CLI configuration at
`~/.copilot/mcp-config.json`; do not assume that path or format is supported by
Desktop.

## Troubleshooting

- **Server not listed in the Tools picker:** confirm the config location, JSON
  parses, the server is enabled, and restart/reconnect Copilot after changing it.
- **Launcher or path errors:** replace every `<PLUGIN_ROOT>` / `<PLUGIN_DATA>`
  placeholder; neither format expands `~`. Test with `sh <PLUGIN_ROOT>/mcp/run.sh`.
- **`identity_not_configured`:** run `./setup.sh example-user@gmail.com`, then
  reconnect.
- **Validate:** run `./setup.sh --doctor` from the plugin root.
