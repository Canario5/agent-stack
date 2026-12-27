# Pi harness stack

This repo pins Pi and its CLI tools with Mise, then syncs your global Pi settings, extension list, MCP configuration, instructions and skills. Start with [machine setup](#set-up-your-machine), [updates](#update-and-verify) or [devcontainers](#devcontainers).

[Extensions](docs/extensions/extensions.md) · [Skills](docs/skills/skills.md) · [CLI tools](docs/external-utilities/external-utilities.md)

## Set up your machine

Install **Node.js 22.19+** with **npm 10+** and [activate Mise](docs/external-utilities/mise.md). From the repo root, preview the commands and file paths:

```sh
node scripts/sync-pi.mjs --dry-run
```

**Back up `~/.pi/agent/` before syncing.** Sync replaces the [files listed below](#change-settings-without-losing-them), including custom MCP entries and the **entire** `skills/` directory. It also sets global Mise tool versions and `NO_ANON_PING=1` for Plannotator.

Before starting Pi, check the server and project bank in [hindsight.jsonc](hindsight.jsonc). This stack points at a specific memory server, not a local service installed by sync.

```sh
node scripts/sync-pi.mjs
pi --preset standard
```

Use `/login` to sign in and `/model` to choose a model if the configured OpenAI Codex default isn’t available to you.

- **Tools:** `standard` includes repository exploration. Switch with `/preset agents` for subagents and MCP, or `/preset nano` for fewer tools. [Presets](docs/extensions/preset.md) filter active tools, not permissions.
- **Memory:** [Hindsight](docs/extensions/pi-hindsight.md) needs a reachable server. `/hindsight:next-opt-out` skips automatic retention for the next completed run only, not the whole session.
- **Plan approval:** To prevent [Plannotator](docs/extensions/plannotator-pi-extension.md) from auto-approving when the review UI is unavailable, set `PLANNOTATOR_PLAN_AUTO_APPROVE=0` before launching Pi. Don’t treat `executing` alone as human approval.

## Update and verify

On a host, pull the changes you want, preview with `node scripts/sync-pi.mjs --dry-run`, then rerun `node scripts/sync-pi.mjs`. Restart Pi. For config and skills only, use `--skip-install`; it skips Mise, **not** the file replacements.

| What to check | Command |
|---|---|
| Which Pi is running? | `pi --version` should match [mise.toml](mise.toml). If Pi is missing or wrong, reopen the shell and check `mise current` and `mise cfg`. |
| Did the package pins change? | `pi list` shows **configured** packages. Compare with the settings file for your environment. |
| Did an extension fail to install? | After syncing, run `pi update --extensions` to reconcile packages and surface errors. Exact pins stay pinned. Bare `pi update` targets Pi itself, not the stack. |

For a Renovate branch, run [`/skill:upgrade-review`](docs/skills/upgrade-review.md) to check compatibility and documentation before adopting the new pins.

## Change settings without losing them

For machine-only changes, copy [settings.local.example.json](settings.local.example.json) to `~/.pi/agent/settings.local.json` if it doesn’t exist. Edit it and sync again. Local values override tracked settings, objects merge and arrays combine. This doesn’t merge custom MCP entries.

For shared changes, edit the source here. [sync-pi-config.mjs](scripts/sync-pi-config.mjs) writes these paths under `~/.pi/agent/`:

| Repository source | Destination |
|---|---|
| `settings.json` **or** `settings.devcontainer.json` with `--devcontainer` | `settings.json` (then includes local overrides) |
| `mcp-adapter.json`, `hindsight.jsonc`, `presets.json` | Same filenames |
| `extensions/preset.ts`, [Plannotator connector](docs/extensions/plannotator-control.md) | `extensions/preset.ts`, `extensions/plannotator-control.ts` |
| `global-workflow.md` | `AGENTS.md` |
| `.agents/skills/` | `skills/` (replaced, not merged) |

Keep shared package pins aligned in both settings files. The devcontainer file is a complete configuration, not an overlay. Keep configs at the repo root: Pi treats `.pi/` as project configuration and can create local state such as `.pi/npm/`.

[install-tools.mjs](scripts/install-tools.mjs) reads Pi and CLI versions from `mise.toml`. For [Skills CLI](docs/external-utilities/skills-cli.md) updates, review `.agents/skills/` and `skills-lock.json` together; sync copies the skills, not the lockfile.

## Devcontainers

Use a container with Bash, Node.js 22.19+, npm 10+, Git and curl. Add these entries to VS Code’s **User Settings (JSON)**:

```json
{
  "dotfiles.repository": "https://github.com/Canario5/agent-stack.git",
  "dotfiles.targetPath": "~/agent-stack",
  "dotfiles.installCommand": "scripts/install-devcontainer.sh"
}
```

On creation, VS Code clones the repo. The script installs Mise if missing, sets up Bash and runs the same sync with `--devcontainer`, using `settings.devcontainer.json`.

To update, open a new Bash terminal in the container and run `update-pi-stack` (or `~/.pi/bin/update-pi-stack`). It pulls with `--ff-only` and repeats the sync.
