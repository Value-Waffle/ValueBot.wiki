# valuebot on Claude Code

Installs the valuebot stdio MCP server, five shared skills, and six Claude Code
agent personas. See [[40-Platforms-Overview]] for the canonical launch contract.

## Prerequisites

Set `PLUGIN_ROOT` to the absolute path of this repository and choose a writable
`PLUGIN_DATA`. Claude Code expands `${VAR}` and `${VAR:-default}` in command,
args, and env values; it does **not** expand `~`. Run the one-time SEC identity
setup from the plugin root:

```bash
cd <PLUGIN_ROOT>/
./setup.sh example-user@gmail.com
```

## Option A: install as a plugin (recommended)

```text
/plugin marketplace add valuewaffle/valuebot
/plugin install valuebot@valuebot
```

For local development: `claude plugin validate ./valuebot` then
`claude --plugin-dir ./valuebot`. After editing any plugin file, run
`/reload-plugins`. For MCP logs use `claude --debug=mcp`.

Two differences from the manual path:
- **Namespace.** Plugin tools are `mcp__plugin_valuebot_vw-mcp__<tool>`; a
  project-scoped install (Option B) uses `mcp__vw-mcp__<tool>`. Put the plugin
  form in `permissions.allow` when using Option A.
- **Paths.** Inside a plugin, `${CLAUDE_PLUGIN_ROOT}` is the installed plugin
  directory. The plugin uses `~/.valuebot` as its data root by default.

## Option B: manual install

Create `.mcp.json` at the repository root. Replace `<PLUGIN_ROOT>` and
`<PLUGIN_DATA>` with absolute paths (or use exported variables).

```json
{
  "mcpServers": {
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

Or add it from the CLI:

```bash
claude mcp add --transport stdio vw-mcp --env EDGAR_LOCAL_DATA_DIR=<PLUGIN_DATA>/edgar \
  --env EDGAR_RATE_LIMIT_PER_SEC=5 --env EDGAR_HTTP_TIMEOUT=30 --env VW_MAX_HTML_MB=40 \
  --env VW_MAX_FACTS_COMPANIES=100 --env VW_ENABLE_PRICE=0 --env VW_ARTIFACT_HTTP_PORT=0 \
  --env VW_ARTIFACT_HTTP_HOST=127.0.0.1 --env VW_ARTIFACT_PUBLIC_BASE_URL= \
  --env UV_PROJECT_ENVIRONMENT=<PLUGIN_DATA>/uv-env --env UV_CACHE_DIR=<PLUGIN_DATA>/uv-cache \
  --env UV_PYTHON_INSTALL_DIR=<PLUGIN_DATA>/uv-python -- sh <PLUGIN_ROOT>/mcp/run.sh
```

## Skills and personas

```bash
mkdir -p .claude/skills
cp -R <PLUGIN_ROOT>/skills/grounded-citation .claude/skills/
cp -R <PLUGIN_ROOT>/skills/hypothesis-analysis .claude/skills/
cp -R <PLUGIN_ROOT>/skills/ratio-analysis .claude/skills/
cp -R <PLUGIN_ROOT>/skills/dcf-valuation .claude/skills/
cp -R <PLUGIN_ROOT>/skills/semantic-report-reading .claude/skills/
```

Copy the six persona files from `agents/` into `.claude/agents/`.
`vw-orchestrator` references the other five as subagents. The citation auditor is
read-only and must not add claims or rewrite drafts.

## Approvals and permissions

Approve the server once, then add the MCP tools to `permissions.allow` (use the
`mcp__vw-mcp__<tool>` form for Option B, `mcp__plugin_valuebot_vw-mcp__<tool>`
for Option A). The 19 tools: core 3, fundamentals 6, analysis 3, reports 5,
thesis 2.

## Troubleshooting

- **`spawn uv ENOENT`:** install `uv` on `PATH`; replace every `<PLUGIN_ROOT>` /
  `<PLUGIN_DATA>` placeholder (Claude Code does not expand `~`).
- **Tools not listed:** confirm the server was approved, `.mcp.json` is at the
  repository root, `sh <PLUGIN_ROOT>/mcp/run.sh` starts, and the
  `mcp__vw-mcp__<tool>` names are in `permissions.allow`.
- **`identity_not_configured`:** run `./setup.sh example-user@gmail.com` from the
  plugin root, then reconnect.
