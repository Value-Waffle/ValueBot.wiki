# valuebot on OpenCode

Installs the valuebot stdio MCP server, five shared skills, and six OpenCode agent
personas. See [[40-Platforms-Overview]] for the canonical launch contract.

> **Read this first.** OpenCode's config schema is different from every other
> harness. The key is `mcp`, not `mcpServers`. `command` is one array that
> combines the executable and its arguments — there is no `args` key. Environment
> variables live under `environment`, not `env`. And interpolation is
> `{env:VARIABLE_NAME}`, not `${VARIABLE_NAME}`. A snippet copied from the
> [Claude Code](44-Claude-Code.md) or [Codex](46-Codex.md) guide parses without
> complaint and then silently does nothing useful.

## Prerequisites

Set `PLUGIN_ROOT` to the absolute path of this repository and choose a writable
`PLUGIN_DATA`. OpenCode does **not** expand `~`, so paste absolute paths. Run the
one-time SEC identity setup:

```bash
cd <PLUGIN_ROOT>/
./setup.sh example-user@gmail.com
```

## Where the config lives

OpenCode reads `opencode.json` (or `opencode.jsonc`) from the project root, and
falls back to the global file at `~/.config/opencode/opencode.json`. Project
settings win. `OPENCODE_CONFIG` and `OPENCODE_CONFIG_DIR` override discovery.

## Project `opencode.json`

```json
{
  "mcp": {
    "vw-mcp": {
      "type": "local",
      "command": ["sh", "<PLUGIN_ROOT>/mcp/run.sh"],
      "environment": {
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
      },
      "enabled": true
    }
  }
}
```

| Key | Required | Notes |
|:---|:---|:---|
| `type` | **yes** | `"local"` or `"remote"`. Omit it and the server is dropped silently. |
| `command` | yes for `local` | array: `["sh", "<PLUGIN_ROOT>/mcp/run.sh"]`. No separate `args`. |
| `environment` | no | object of strings — not `env`. |
| `enabled` | no | boolean. |
| `cwd` | no | working directory. |
| `timeout` | no | integer, ms — default `30000`. Bump to `120000` on a cold first run. |

## Interpolation: `{env:VAR}` and `{file:path}` — not `${VAR}`

OpenCode substitutes `{env:VARIABLE_NAME}` and `{file:path/to/file}` inside config
string values. It does **not** understand `${VARIABLE_NAME}`. A value written as
`"${HOME}/data"` is passed to the child process as the literal text
`${HOME}/data`. Absolute paths are the safe default; if you want indirection, use
the braced colon form:

```json
"command": ["sh", "{env:VW_PLUGIN_ROOT}/mcp/run.sh"]
```

## Skills

OpenCode reads skills from `.opencode/skills/<name>/SKILL.md`. Copy all five
unchanged. It also discovers skills in `.claude/skills/` and `.agents/skills/`
(and their `~` equivalents) — if you followed the [Claude Code](44-Claude-Code.md)
guide, the skills are found as-is.

```bash
mkdir -p .opencode/skills
cp -R <PLUGIN_ROOT>/skills/grounded-citation .opencode/skills/
cp -R <PLUGIN_ROOT>/skills/hypothesis-analysis .opencode/skills/
cp -R <PLUGIN_ROOT>/skills/ratio-analysis .opencode/skills/
cp -R <PLUGIN_ROOT>/skills/dcf-valuation .opencode/skills/
cp -R <PLUGIN_ROOT>/skills/semantic-report-reading .opencode/skills/
```

## Agents and personas

OpenCode agents live at `.opencode/agents/<name>.md`. The frontmatter needs a
`description`; `mode` selects where the agent can run (`primary`, `subagent`, or
`all`).

```bash
mkdir -p .opencode/agents
cp <PLUGIN_ROOT>/harnesses/opencode/personas/vw-*.md .opencode/agents/
```

`vw-orchestrator` should reference the other five by name. The citation auditor is
read-only. `tools` as a boolean map is deprecated (v1.1.1) — per-tool control
belongs in `permission`.

## Permissions and approvals

```json
{
  "permission": {
    "edit": "ask",
    "bash": { "sh": "ask" }
  }
}
```

Each entry is `allow`, `ask` or `deny`. `opencode --auto` skips interactive
prompts but an explicit `deny` is still enforced. Keep `edit` and `bash` on `ask`
and let the read-only valuebot tools run.

## Provider: an OpenAI-compatible endpoint

The canonical personas were authored against `deepseek-v4-pro` and
`deepseek-v4.1-flash`. Point OpenCode at any OpenAI-compatible endpoint with the
`@ai-sdk/openai-compatible` adapter:

```json
{
  "provider": {
    "deepseek": {
      "npm": "@ai-sdk/openai-compatible",
      "name": "DeepSeek",
      "options": {
        "baseURL": "https://api.deepseek.com/v1",
        "apiKey": "{env:DEEPSEEK_API_KEY}"
      },
      "models": {
        "deepseek-v4-pro": { "name": "DeepSeek V4 Pro" },
        "deepseek-v4.1-flash": { "name": "DeepSeek V4.1 Flash" }
      }
    }
  }
}
```

## Verify it worked

Start OpenCode in the repository and call `ping` — four modules `ready`.
