## pi-mcp-adapter

- **Install:** `pi install npm:pi-mcp-adapter@x.x.x`
- **Purpose:** Use MCP servers through Pi with one compact proxy tool instead of listing every server tool. Servers connect lazily by default.
- **Full docs:** [pi-mcp-adapter README](https://github.com/nicobailon/pi-mcp-adapter/blob/main/README.md)

### Connect a server

1. Switch to `/preset agents`. The other stack presets exclude the `mcp` tool.
2. Run `/mcp-adapter setup`. Choose `.mcp.json` for the project or `~/.config/mcp/mcp.json` for all projects. Review the server command before allowing it to run.
3. Open `/mcp-adapter` to check status. Ask Pi: “List the configured MCP servers and find tools for screenshots.”


The agent uses the `mcp` proxy: search for tools, inspect a tool's schema, then call it. For example: `mcp({ search: "screenshot" })`, `mcp({ describe: "tool_name" })`, then `mcp({ tool: "tool_name", args: { ... } })`. You can ask Pi to do this in natural language rather than typing the calls yourself.

Sync replaces `~/.pi/agent/mcp-adapter.json` with the [stack config](../../mcp-adapter.json), which ships with no servers. Keep personal entries in the shared global file above.


`/mcp-adapter` opens the interactive panel; `/mcp` is also available and replaces Pi's built-in MCP for that session. For static bearer-token servers, set `bearerTokenStore: true` and manage credentials with `pi-mcp-adapter token set|status|remove <server>` instead of putting tokens in config.


### Config locations

Server definitions usually go in `.mcp.json` (project) or `~/.config/mcp/mcp.json` (shared). Adapter settings and overrides go in `.pi/mcp-adapter.json` or `~/.pi/agent/mcp-adapter.json`. The adapter also reads `mcp.json` files in those Pi config directories. When definitions overlap, higher-priority files override lower-priority ones; the order is `~/.config/mcp/mcp.json` → `~/.agents/mcp.json` → `~/.agents/mcp/mcp.json` → Pi global `mcp.json` → Pi global `mcp-adapter.json` → `.mcp.json` → `.pi/mcp.json` → `.pi/mcp-adapter.json`.

### Control tool visibility and connections

Pi normally searches through one proxy, then inspects a tool before calling it. Set `directTools` to a list of frequently used names to expose just those directly. Setting it to `true` exposes all except `excludeTools`, which costs more context.

Choose a server’s `lifecycle` based on when you need it:
  - `"lazy"` (default) — connects on first tool call. Disconnects after `idleTimeout` (default 10 min).
  - `"eager"` — connects at startup, but **does not auto-reconnect** if the connection drops. No idle timeout by default (set `idleTimeout` explicitly to enable).
  - `"keep-alive"` — connects at startup, auto-reconnects on failure. No idle timeout. Use for critical servers (e.g., database).
  - `"lazy-keep-alive"` — connects on first use, then stays resident and auto-reconnects.

- Use Pi's `codemode` for multi-call scripts; this stack enables it with `"defaultTools": ["+codemode"]`. Reusable scripts can be configured as `scriptTools` (Pi 0.99+).
- For servers that support MCP Tasks, set `"protocolVersion": "auto"` to run long calls in the background.
- Typed extraction is optional. Set `settings.extraction.allowedServers` to name servers whose tool results may be sent to Cloudflare.


The adapter also exposes MCP prompts as slash commands, supports `/mcp-adapter disable` and `/mcp-adapter enable` server overrides, and guards against oversized results.

### Semantic search

Semantic search uses Pi's classifier models and credentials; v7 removed the adapter's key command and `SYSTEMONE_*` settings. Use Pi's `/login` for OpenRouter, set `TYPESAFE_API_KEY` or `OPENROUTER_API_KEY` in Pi's environment, or configure a provider in `models.json`.
