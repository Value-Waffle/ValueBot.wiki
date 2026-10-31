# Platforms overview

valuebot uses **one MCP server, five shared skills, and one launcher file per
harness**. The server, skills, tools, personas, and data stay the same; only the
host application's configuration and approval rules change.

## Support matrix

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

## What stays the same vs what changes

| Stays the same | Changes by harness |
|:---|:---|
| The `sh <PLUGIN_ROOT>/mcp/run.sh` stdio server command | Configuration filename and schema |
| The 19 MCP tools and their namespaced equivalents | Whether `${VAR}` and `~` are expanded |
| Five skills and six valuebot personas | Skill/persona installation locations |
| SEC identity setup and shared data root | Approval prompts, permissions, and trust settings |

### The launcher

Every harness launches `sh <PLUGIN_ROOT>/mcp/run.sh`. It uses `uv run --project`
when `uv` is installed, and otherwise builds a host-local venv and installs
`requirements.txt`. LibreChat is the exception — its image ships `uv`, so
`mcp.json` calls `uv` directly.

The **transport** is normally stdio. ChatGPT is the one client that cannot spawn
a local process, so it uses the server's opt-in Streamable HTTP mode
(`VW_MCP_TRANSPORT=streamable-http`, endpoint `/mcp`). The default is unchanged
— stdio unless you ask otherwise.

Verify the server before wiring any harness:

```bash
cd <PLUGIN_ROOT>
sh mcp/run.sh
```

It starts the stdio server and waits for JSON-RPC on stdin. Press `Ctrl-C` to
stop; a `valuebot-mcp: launching via ...` line on stderr means the launcher
works.

### Path substitution

Replace `<PLUGIN_ROOT>` and `<PLUGIN_DATA>` before saving any configuration.
Claude Code expands `${VAR}` and `${VAR:-default}`; portable Copilot expands
braced `${VAR}`; Codex CLI and Copilot's `.vscode/mcp.json` require literal
absolute paths. DeepSeek `dsh` requires absolute paths unless its documented
`!!js process.env.X` escape hatch is used. None of these configurations expand
`~`.

### Shared data root

Choose one writable `<PLUGIN_DATA>` directory and point every harness at it. The
SQLite caches, SEC HTTP cache, downloaded filings, and artifact store are shared
there, so switching harnesses reuses data already downloaded. Do not copy data
per harness. Keep the plugin root (code and configuration) separate from the
data root (identity, caches, and artifacts), so upgrades do not overwrite user
data.

## Common steps every harness shares

1. **Place the code** at `<PLUGIN_ROOT>` (your copy of valuebot).
2. **Run the one-time SEC identity setup** from the plugin root:
   `./setup.sh example-user@gmail.com`
3. **Point the harness at the launcher** `sh <PLUGIN_ROOT>/mcp/run.sh`.
4. **Copy the five skills and six personas** from the harness folder (where the
   harness has a native skills/agents format).
5. **Verify** with `ping` and the checklist in [[10-Getting-Started]].

## Troubleshooting

- **`spawn uv ENOENT`:** you are launching `uv` directly and it is not installed.
  Launch `sh <PLUGIN_ROOT>/mcp/run.sh` instead, which falls back to a local venv.
  Also replace every `<PLUGIN_ROOT>` and `<PLUGIN_DATA>` placeholder; do not rely
  on `~`.
- **`sh: <PLUGIN_ROOT>/mcp/run.sh: No such file or directory`:** the placeholder
  was not substituted, or `PLUGIN_ROOT` points at the repository root instead of
  the `valuebot/` plugin directory.
- **Server is listed but no tools appear:** verify the configuration format and
  location for that harness, confirm the project is trusted where applicable,
  approve or enable the MCP server, and test the exact
  `sh <PLUGIN_ROOT>/mcp/run.sh` command. Restart or reconnect after editing.
- **A module reports `unavailable`:** call `ping` and read the per-module
  `status`, `error` and `error_code`. One failed module leaves the other three
  serving; fix the reported cause rather than reinstalling everything.
- **`identity_not_configured`:** run `./setup.sh example-user@gmail.com` from the
  plugin root with the same data root used by the harness, then reconnect.

See [[12-Installation-Options]] for the canonical launch contract and
[[13-Configuration]] (user guide) for the full environment-variable table.

For the design rationale and the what-stays-the-same / what-changes breakdown,
see [[18-Multi-Harness]].
