## upgrade-review

- **Location:** `.agents/skills/upgrade-review/`
- **Use:** On a Renovate branch, run `/skill:upgrade-review`. Pi compares the branch with its merge base on `main`. To review a specific range instead:

```text
/skill:upgrade-review @plannotator/pi-extension 0.29.31 → 0.29.36
```
- **Coverage:** Works for extensions, standalone skills, Pi itself, utilities, and other tracked dependencies. It discovers relevant documentation across the repository rather than assuming one package-named document.
- **Output:** Important upstream changes, compatibility/security impact, documentation updates (or an explicit no-change decision), sources, and verification.
