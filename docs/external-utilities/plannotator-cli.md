## Plannotator CLI

- **Command:** `plannotator`
- **Used by:** Pi’s Inbox command, optional CLI skills and external hooks.
- **Scope:** User-level CLI, not a Pi extension package.
- **Full docs:** [Plannotator installation guide](https://plannotator.ai/docs/getting-started/installation/)

### What it adds

[Pi’s built-in reviews](../extensions/plannotator-pi-extension.md) work without the CLI. Install it for Inbox or tools that run `plannotator` directly.

Running `plannotator inbox` interactively connects detected agent integrations by default. Set `PLANNOTATOR_INBOX_CONNECT=0` first to skip that step.

### Installation

macOS / Linux / WSL:

```bash
curl -fsSL https://plannotator.ai/install.sh | bash
```

Windows PowerShell:

```powershell
irm https://plannotator.ai/install.ps1 | iex
```

### Important caveat

`plannotator` must be on `PATH` for the Pi process, not just for an interactive shell. If a Plannotator skill loads but cannot open the browser UI, first verify that Pi can run `plannotator` from its environment.

### Related skills

Use `/skill:plannotator` in Pi for the CLI reference. Install the [extra skills](https://github.com/backnotprop/plannotator/tree/main/apps/skills/extra) separately:

```bash
npx skills add backnotprop/plannotator/apps/skills/extra --agent pi --copy -y
```
