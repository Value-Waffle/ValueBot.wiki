# Installation options

valuebot can be installed two ways: the **installer** (for the five harnesses
that read a local JSON MCP config) or **manual** configuration (every other
harness, including LibreChat). Both end at the same running server.

## Option A — the installer (`install.sh`)

For harnesses that read a local JSON MCP config, the installer writes the entry
for you — and merges it, so an existing config keeps every other server:

```sh
cd valuebot
./install.sh --harness claude-code --email example-user@gmail.com
```

Supported names: `claude-desktop`, `claude-code`, `vscode`, `copilot-cli`,
`gemini-cli`. Add `--dry-run` to print the resulting JSON without writing it,
and `--help` for every option.

The installer supports the five local harnesses. Harnesses without a local JSON
config (LibreChat, Codex, DeepSeek, Hermes, Pi, ChatGPT, OpenCode, Open WebUI)
are installed by hand — the per-harness guides in [[40-Platforms-Overview]]
remain the reference for those.

## Option B — manual configuration

A working entry needs exactly two things: `command: "sh"` and
`args: ["<PLUGIN_ROOT>/mcp/run.sh"]`. Every environment variable is optional;
each has a default in `mcp/core/config.py`. Replace `<PLUGIN_ROOT>` with the
absolute path to your valuebot directory before saving.

For clients using the `mcpServers` format without an explicit transport type:

```json
{
    "mcpServers": {
        "vw-mcp": {
            "command": "sh",
            "args": ["<PLUGIN_ROOT>/mcp/run.sh"]
        }
    }
}
```

For clients whose `mcpServers` format requires stdio:

```json
{
    "mcpServers": {
        "vw-mcp": {
            "type": "stdio",
            "command": "sh",
            "args": ["<PLUGIN_ROOT>/mcp/run.sh"]
        }
    }
}
```

For VS Code's `servers` format:

```json
{
    "servers": {
        "vw-mcp": {
            "type": "stdio",
            "command": "sh",
            "args": ["<PLUGIN_ROOT>/mcp/run.sh"]
        }
    }
}
```

## One-time SEC identity

Regardless of install method, configure the SEC contact identity once from the
plugin root:

```bash
cd <PLUGIN_ROOT>/
./setup.sh example-user@gmail.com
```

This writes `identity.json` into your data root. Use a real mailbox — addresses
containing `example.com` are rejected. To check it: `./setup.sh --show`; to
replace it: run with the new address; to remove it: `./setup.sh --reset`.

## Verify the install

```bash
./setup.sh --doctor     # checks the local setup
# then restart the client and expect 19 tools
```

`ping` is the health check (no SEC identity required):

```json
{"ok": true, "module": "core", "tool": "ping",
 "data": {"server": "valuebot", "version": "0.2.0",
          "modules": {"fundamentals": {"status": "ready"},
                      "analysis": {"status": "ready"},
                      "reports": {"status": "ready"},
                      "thesis": {"status": "ready"}},
          "identity_configured": false}}
```

## Optional HTTP transport (clients without stdio)

One client cannot launch a local process: **ChatGPT** reaches MCP servers only
over public HTTPS. The same server speaks **Streamable HTTP** on request — set
`VW_MCP_TRANSPORT=streamable-http` (plus `VW_MCP_HTTP_HOST` and
`VW_MCP_HTTP_PORT`, default port `8848`) and the endpoint becomes
`http://<host>:<port>/mcp`. The default stays stdio, so nothing changes for
every other harness. See [[48-ChatGPT]] for the tunnel setup and its security
caveats.

Next: pick your harness in [[40-Platforms-Overview]], or read
[[13-Configuration]] for the full environment-variable table.
