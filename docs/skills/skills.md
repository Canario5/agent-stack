# Pi skills

Use `/skill:name` to choose a skill explicitly. For example, `/skill:repo-explorer Trace the login flow`. If a skill is missing, check its source below before reinstalling anything.

## Local skills

Sync mirrors `.agents/skills/` into `~/.pi/agent/skills/`. Edit the repo copy.

- [upgrade-review](./upgrade-review.md) — review a dependency update and fix the docs. Hidden from the catalog; invoke by name.
- [skill-creator](./skill-creator.md) — write and test skills against a baseline.

## Standalone skill packages

Both Pi settings files pin these packages. For standalone installs, replace `x.x.x` in the guides with the version in [settings.json](../../settings.json).

- [repo-explorer](./firstpick-pi-skill-repo-explorer.md) — find where a feature lives.
- [code-quality](./firstpick-pi-skill-code-quality.md) — review a diff or plan a refactor.
- [llm-wiki](./micuintus-llm-wiki.md) — turn sources into linked Markdown notes.

## Skills CLI

These skills also live in `.agents/skills/`. Use the [Skills CLI workflow](../external-utilities/skills-cli.md) to update them and [skills-lock.json](../../skills-lock.json) together.

| Skill | Use it for |
|---|---|
| [find-skills](./find-skills.md) | Search the skills.sh catalog. |
| `modern-javascript-patterns` | Practical ES6+ and functional patterns for refactoring and implementing JavaScript. |
| `responsive-design` | Build responsive interfaces with mobile-first layouts, container queries, and fluid sizing. |
| `auth-implementation-patterns` | Guidance for JWT, OAuth2, sessions, and role-based access control. |
| `react-state-management` | Guidance for local, global, and server state with Redux Toolkit, Zustand, Jotai, and React Query. |
| `code-review-excellence` | Constructive, systematic code review practices for finding issues and sharing actionable feedback. |
| `typescript-advanced-types` | Guidance on generics, conditional and mapped types, and reusable type utilities. |
| `javascript-testing-patterns` | Testing strategies with Jest, Vitest, Testing Library, and TDD workflows. |
| `debugging-strategies` | Systematic root-cause analysis and profiling strategies for bugs and unexpected behavior. |

## Extension-provided skills

- [Pi Subagents](../extensions/pi-subagents.md): `pi-subagents` for delegation and `council-mode` for comparing advice.
- [Ponytail](../extensions/ponytail.md): `ponytail`, `ponytail-review` and `ponytail-audit`.
- [Hindsight](../extensions/pi-hindsight.md): `hindsight-memory-doctor` for missing or unexpected memories.
- [Plannotator](../external-utilities/plannotator-cli.md): `/skill:plannotator` for the CLI reference.
