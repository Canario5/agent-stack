## pi-subagents

- **Install:** `pi install npm:pi-subagents@x.x.x`
- **Purpose:** Gives Pi focused helper agents to review code, scout files, implement tasks, or run work in parallel.
- **Full docs:** [pi-subagents README](https://github.com/nicobailon/pi-subagents#readme)

### Get a second opinion

Use `/preset agents` for delegation. Try:

> Ask reviewer to inspect the current change for regressions. Report findings with file and line numbers. Don’t edit files or run commands.

To launch one child directly, use `/run <agent> [task]`. No workflow or custom role is required:

```text
/run reviewer "Check docs/extensions/pi-subagents.md for conflicting instructions. Report findings with line numbers. Don’t edit files or run commands."
```

The reviewer reports back to the main session. Pi may load the full tool through `subagents_enable` first. The [stack workflow](../../global-workflow.md) allows up to four concurrent helpers when useful. Keep one writer per checkout.

| Need | Agent |
|---|---|
| Locate code after local exploration leaves gaps | `scout` |
| Check upstream sources | `researcher` (requires `pi-web-access` in the child) |
| Challenge a consequential design decision | `oracle` |
| Implement a bounded part of an approved plan | `worker` |

The bundled `worker` starts with fresh context. Give it the working directory, approved scope, files it may edit, checks to run, and what to report. Use `/run … --fork` only when the child needs the conversation history and the parent session is saved. Keep independent reviews fresh.

### Check a run

- `/subagents-doctor` checks the setup. Use `/subagents-guide agents` for the installed roles.
- `/subagents-fleet` shows runs and transcripts. Answer pending supervisor questions first, then steer a live child or ask Pi to resume a completed child using its latest run ID.
- **Esc stops the parent, not background work.** Use `/subagents-stop` to stop all background agents.

Local foreground children inherit registered providers, not the parent’s extensions. Use a background run for [MCP tools](./pi-mcp-adapter.md). A role’s `mcp:<group>` selects tools; it doesn’t configure the server.

### Customize a role

Use `subagents.agentOverrides` in `.pi/settings.json` (project) or [local settings](../../README.md#change-settings-without-losing-them) (user). For example, give the reviewer a specific model, high thinking level, read-only tools, and custom instructions:

```json
{
  "subagents": {
    "agentOverrides": {
      "reviewer": {
        "model": "openai-codex/gpt-6-luna",
        "thinking": "high",
        "tools": ["read", "grep", "find"],
        "systemPrompt": "Review changes for correctness, test coverage, and unnecessary complexity. Report evidence-backed findings with file paths and line numbers. Do not edit files or run commands."
      }
    }
  }
}
```

All four fields are optional. Omit `model` to inherit the default, or choose a `provider/model` from `pi --list-models` that supports your `thinking` level. `systemPrompt` replaces the role’s instructions; omit it to keep them.

`tools` replaces the role’s tool list. Use an array in JSON settings, not the comma-separated list used in Markdown below.

For a new role, save this as `.pi/agents/docs-reviewer.md`:

```md
---
name: docs-reviewer
description: Check examples against the implementation
tools: read, grep, find
---
Report mismatched commands and missing prerequisites. Include file paths.
```

Trusted project roles override user roles in `~/.pi/agent/agents/`, which override bundled roles. Pi ignores project roles and settings in untrusted projects.

### Repeat a workflow

Try `/parallel-review` for independent reviews or `/parallel-research` for local and upstream evidence. For custom sequences, see `/subagents-guide workflows`. The old `/chain`, `/parallel`, and `/run-chain` commands are no longer available.

For a one-off workflow, Pi writes a `js workflow` block and calls `subagent({ workflow: true })` in the same reply. `return` sends results to the parent conversation, not a file. To save a report, set `output` on the child run; relative paths go to run artifacts.

Save reusable prompts in `.pi/prompts/` for a project or `~/.pi/agent/prompts/` for all projects. Leave runtime files in `.pi/subagents/` alone.
