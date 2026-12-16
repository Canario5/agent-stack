## preset

- **Install:** Bundled local extension, synced by `scripts/sync-pi-config.mjs`.
- **Purpose:** Switches named model, thinking, tool, and instruction presets.
- **Source:** [Local extension](../../extensions/preset.ts), adapted from [Pi’s example](https://github.com/earendil-works/pi/blob/main/packages/coding-agent/examples/extensions/preset.ts).

### Pick a tool set

Start with `pi --preset standard`. In Pi, type `/preset` to choose, `/preset agents` to switch directly or `Ctrl+Shift+U` to cycle. Choose `(none)` to undo the preset.

Pi remembers your choice on the current session branch. Starting with `--preset` overrides that choice.

| Preset | What changes |
|---|---|
| `nano` | Keeps everyday editing, web and memory tools. Hides MCP, delegation, repository exploration and most memory administration. |
| `standard` | Keeps repository exploration and more memory tools. Still hides MCP and delegation. |
| `agents` | Allows MCP and delegation. Excludes only LiteLLM skill creation and deletion. |

The [stack presets](../../presets.json) filter **active** tools. Switching restores tools the previous preset hid without waking unrelated inactive tools. Extensions can still activate tools later. Presets aren’t a security boundary.

For custom presets, use `~/.pi/agent/presets.json` (replaced on sync) or `.pi/presets.json` in a trusted project. Project entries override global ones by name. Use `excludeTools` to hide tools or `tools` to request an explicit list, including inactive tools.
