## pi-context-view

- **Install:** `pi install npm:pi-context-view@x.x.x`
- **Purpose:** Visualizes context usage and exposes normally hidden context, including the system prompt, tool definitions, and instructions injected by extensions.
- **Full docs:** [pi-context-view README](https://github.com/dimk90/pi-context-view#readme)

### Where did the context go?
- `/context` and `/context usage` open the context usage view, grouped by categories such as tools, skills, and messages.
- `/context injections` shows the latest request’s system prompt, tool definitions and extension instructions. Review them before sharing screenshots.
- `/context config` creates `~/.pi/agent/extensions/pi-context-view.json` with default usage-map colors for customization; it is available in every run mode.

### Notes

- `/context config` only creates the file when it does not already exist; invalid or omitted color entries fall back to built-in defaults.
- Zoom is available for detailed breakdowns of large context windows.
- The extension does not add instructions or messages to the model context.
