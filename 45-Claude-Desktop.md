# ValueBot on Claude Desktop

Claude Desktop is an **MCP client only**. It runs ValueBot's 19 MCP tools but
does not load this repo's `skills/` folder or the six personas.

## 1. Capabilities and limits

**Works**
- All 19 MCP tools (fundamentals, analysis, reports, thesis) plus `ping`,
  `citation_resolve`, `citation_view`.
- SEC filings, XBRL facts, ratios, DCF, filing sections/tables, thesis vault.

**Does not work / needs extra steps**
- Skills are **not** read from disk. You can upload them as `.skill` archives
  (see §4).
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

## 3. Install (GUI)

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

## 4. Using ValueBot (tools and skills)

Tools work as soon as the server starts — no skill required. Ask a question
and Claude calls the tools.

**Optional skills** improve tool selection (so Claude prefers ValueBot tools
over web search). Build and upload:

```bash
cd <PLUGIN_ROOT>/
sh skills/build.sh   # writes dist/skills/<skill>.skill
```

Then **Settings → Skills → Add skill → Upload skill** and pick the `.skill`
file. Start with `grounded-citation` and `semantic-report-reading`; add the
others later. Skills are stored in the app's own storage, not this repo.

If Claude answers from the web instead of the tools: name the tool explicitly
(e.g. "call `symbol_resolve` then `facts_timeseries`"), disable web search for
the chat, or install `grounded-citation`.

## 5. Demo: try this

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

See [[40-Platforms-Overview]] and [[10-Getting-Started]] for shared setup.