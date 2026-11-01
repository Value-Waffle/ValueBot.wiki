# ValueBot on Claude Desktop

Claude Desktop is an **MCP client only**. It runs ValueBot's 19 MCP tools but
does not load this repo's `skills/` folder or the six personas.

## 1. Capabilities and limits

**Works**
- All 19 MCP tools (fundamentals, analysis, reports, thesis) plus `ping`,
  `citation_resolve`, `citation_view`.
- SEC filings, XBRL facts, ratios, DCF, filing sections/tables, thesis vault.

**Does not work / needs extra steps**
- Skills are **not** read from disk. You upload them as `.skill` files (§5).
- No personas/sub-agents (`vw-orchestrator` cannot dispatch specialists).
- No Agent Plugins package (no "install from directory" flow).
- No `${VAR}` or `~` expansion; no shell in `command`; minimal `PATH`.

## 2. Prerequisites

- Absolute path to the `valuebot` folder (`PLUGIN_ROOT`).
- A writable data directory (`PLUGIN_DATA`), shared with other harnesses.
- SEC identity: run once from the plugin root:
  ```bash
  cd <PLUGIN_ROOT>/
  ./setup.sh example-user@gmail.com
  ```
- Python 3.11+ or `uv` reachable on Claude Desktop's minimal `PATH`.

## 3. Install the server (GUI)

Verified path. Claude Desktop reads one user-global config file.

1. Open **Claude → Settings → Developer → Edit Config** (opens the folder).
2. Create or edit `claude_desktop_config.json`.
3. Add the server (replace `<PLUGIN_ROOT>` with the absolute path):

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

   If the file already has keys, **merge** `vw-mcp` into the existing
   `mcpServers` object — do not overwrite the file.
4. Save, then fully quit (`⌘Q` on macOS) and relaunch.
5. Confirm the `vw-mcp` connector shows 19 tools in a new chat.
6. Verify wiring:

   > Use ping and tell me the module statuses.

   Expect four modules `ready` (`fundamentals`, `analysis`, `reports`,
   `thesis`).

Optional bundle route (unverified): build `sh mcpb/build.sh`, then
**Claude → Settings → Extensions → Install extension**. Fall back to the
manual steps above if it fails.

## 4. Add ValueBot to a chat (how to use the tools)

After install and restart, tools are available automatically in every new
chat. To confirm and use them:

1. Open a **new chat**.
2. Click the **"+" button at the bottom of the chat box**, then choose
   **Connectors**. You should see `vw-mcp` with 19 tools.
   (Older layout: **Settings → Developer → Local MCP servers**.)
3. Ask a question in the chat. Claude calls the ValueBot tools on its own.
4. If Claude answers from the web instead, do not worry about tool names.
   Use a plain-language prompt and Claude will pick the right ValueBot tool:

   > Use ValueBot's SEC filing tools (not web search) to get Apple's
   > revenue, net margin and diluted shares for the last 3 fiscal years,
   > and cite each number.

   If it still uses the web, open **Connectors** (step 2) and read the tool
   list shown there, then name one tool in your prompt, e.g. "use the
   `facts_timeseries` tool". You can also turn off web search for that chat.

## 5. Link a skill (optional, but recommended)

Skills make Claude pick ValueBot tools over web search and use their output
correctly. They are **not** read from this repo's `skills/` folder; you
upload them.

1. Build the archives:

   ```bash
   cd <PLUGIN_ROOT>/
   sh skills/build.sh   # writes dist/skills/<skill>.skill
   ```

2. In Claude Desktop, open **Settings → Skills** (on claude.ai web:
   **Customize → Skills**).
3. Click **Add skill → Upload skill**, then pick the `.skill` file.
4. Toggle the skill **on**.
5. In a chat, Claude uses it automatically when relevant. To force it:

   > Use my grounded-citation skill to answer the next question.

Start with `grounded-citation` and `semantic-report-reading`; add the others
later. If Claude ignores a skill, check it is toggled on and that its
description matches your request.

## 6. Demo: try this

1. **Health check**
   > Use ping and tell me the module statuses.
2. **Fundamentals**
   > What was Apple's revenue, net margin and diluted share count for the last
   > three fiscal years? Cite each number.
3. **Filing text**
   > List Apple's recent 10-K filings, then show the revenue-recognition note.

If `identity_not_configured` appears, run `./setup.sh example-user@gmail.com`
and relaunch.

## Troubleshooting (short)

- No tools: full quit (`⌘Q`) and relaunch; validate JSON (trailing comma
  breaks the whole file).
- Server never starts: check `~/Library/Logs/Claude/mcp.log` (minimal `PATH`).
- Placeholders: paste absolute paths only; no `~`.
- Other servers disappeared: restore backup and merge instead of replacing.
- Claude answers from web: use the plain-language prompt in §4, or install
  the `grounded-citation` skill.

See [[40-Platforms-Overview]] and [[10-Getting-Started]] for shared setup.