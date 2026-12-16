## pi-powerline

- **Install:** `pi install npm:pi-powerline@x.x.x`
- **Purpose:** Improves Pi's terminal UI with a Powerline-style header, footer, and breadcrumb.
- **Full docs:** [pi-powerline README](https://github.com/jwu/pi-powerline#readme)

### Change the status line

Run `/powerline info` to see current settings. Try `/powerline breadcrumb:hide` to hide the breadcrumb or `/powerline breadcrumb:inner` to bring it back.

Use `/powerline footer:off` to hide the footer or `/powerline footer-mcp:off` to hide just MCP status. Replace `off` with `on` to restore either.

For persistent settings, use `~/.pi/agent/settings.local.json` and sync again, or use a trusted project’s `.pi/settings.json`:

```json
{
  "powerline": true,
  "breadcrumb": "inner",
  "footer": true,
  "header": true,
  "header-info": true
}
```

- Nerd Font icons are auto-detected; set `PI_NERD_FONTS=1` or `PI_NERD_FONTS=0` to force them.
- `header-info` requires Pi `quietStartup: true` and only appears on startup/reload.
