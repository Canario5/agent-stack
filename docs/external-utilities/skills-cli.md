# Skills CLI


Use [Skills CLI](https://github.com/vercel-labs/skills) for plain `SKILL.md` skills, not npm Pi extensions (which belong in `settings.json`). Run it with `npx`; project installs for Pi go in `.agents/skills/`, while global installs are separate. This repo's sync script mirrors project skills into Pi's global skills directory.

### Update one skill

From the repo root:

```sh
npx skills update -p find-skills -y
git diff -- .agents/skills/find-skills skills-lock.json

Other useful commands:

```sh
npx skills --help
npx skills list --json
npx skills init <skill-name>

`skills init` scaffolds a new skill; for repo-local skills, keep the resulting files in `.agents/skills/` and maintain them directly rather than adding a lock entry. Check the skill instructions, scripts, source and hash together. Use `npx skills update -p -y` only when you want every project skill updated.

### Add a skill

List the available skills first. Review the source before copying anything into the repo. Replace the placeholders below:

```text
npx skills add <owner/repo> --list
npx skills add <owner/repo> --skill <skill-name> --agent pi --copy -y
```

Check `.agents/skills/` and the lockfile, then update the [skill index](../skills/skills.md). Preview [stack sync](../../README.md#set-up-your-machine) before replacing the global skills directory.

- **Local skills:** keep them in `.agents/skills/` without lock entries. Don’t patch managed copies unless you intend to maintain a fork.
- **Remove:** `npx skills remove <skill-name> --agent pi -y`. Review the deletion and lockfile before syncing.
- **Telemetry:** set `DISABLE_TELEMETRY=1` in the environment before running the CLI.
