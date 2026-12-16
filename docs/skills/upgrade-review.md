## upgrade-review

- **Location:** `.agents/skills/upgrade-review/`
- **Use:** Check what changed, fix stale instructions and document useful Pi workflows, even when nothing broke.
- **Invoke:** `/skill:upgrade-review <package> <old-version> → <new-version>`, or run it with no arguments (`/skill:upgrade-review`) on a Renovate branch.
- **Coverage:** Works for extensions, standalone skills, Pi itself, utilities, and other tracked dependencies. It discovers relevant documentation across the repository rather than assuming one package-named document.
- **Output:** Important upstream changes, compatibility/security impact, documentation updates (or an explicit no-change decision), sources, and verification.
