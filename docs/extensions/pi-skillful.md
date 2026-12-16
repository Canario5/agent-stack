## pi-skillful

- **Install:** `pi install npm:pi-skillful@x.x.x`
- **Purpose:** Allows skills to be invoked anywhere in a prompt, selected skills to be hidden to reduce prompt context, and skill visibility to be toggled directly in a session.
- **Full docs:** [pi-skillful README](https://github.com/jvm/pi-mono/tree/main/packages/pi-skillful#readme)

### Hide a skill without losing the command

Open `/skillful` and choose **Global** or **Project**. Hidden skills stay out of the model’s catalog but still work by name. This stack hides `upgrade-review`; on a Renovate branch, run `/skill:upgrade-review` to review the update.

You can also use skills mid-sentence: “Use /skill:repo-explorer and /skill:code-quality to review this module.”

Visibility and shortcuts apply to global and project skills, **not package-bundled skills**. Use package filters for those. Sync replaces global settings, so keep lasting changes in [local settings](../../README.md#change-settings-without-losing-them).

In Git projects, Skillful also searches `.agents/skills/` above the repo root. If two skills share a name, the closer directory wins.

### Session toggles

Assign up to nine skills to prompt-editor slots in settings:

```json
{
  "skillful": {
    "hiddenSkills": ["upgrade-review"],
    "toggleSlots": {
      "1": "upgrade-review",
      "2": "skill-creator"
    },
    "toggleModifier": "alt"
  }
}
```

Project settings are read and writable only when Pi trusts the current project. In an untrusted project, `pi-skillful` uses global settings only.

Press `Alt+1` through `Alt+9` to toggle assigned slots for this session. The active slots appear on the editor border.

### Notes

- `/new` keeps session toggles. Reloading, resuming, forking, cloning or restarting resets them.
- Project settings inherit global values until overridden. Removing the last override can delete an otherwise empty `.pi/settings.json`.
- `pi-skillful` install telemetry reports its package name/version and a bounded runtime `User-Agent` to `mocito.dev` once per version. Pi 1.7 removed Pi's own install telemetry, but `pi-skillful` still reads `enableInstallTelemetry` directly from settings: set it to `false` to disable this package's ping. `PI_TELEMETRY=0`, `PI_OFFLINE=1`, or CI also disables it.
