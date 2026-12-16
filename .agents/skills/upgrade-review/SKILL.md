---
name: upgrade-review
description: "Review Renovate branches, dependency PRs or package and skill version updates in this Pi stack. Check compatibility and security, correct stale docs and show developers useful new workflows."
---

# Upgrade Review

Review one dependency update end to end. This skill applies to Pi extensions, standalone skills, Pi itself, utilities, and any other dependency tracked by this repository.

## Input

Accept either:

- a package and version range, for example `pi-provider-litellm 2.0.5 → 2.0.6`; or
- a Renovate branch or pull request; or
- no arguments, in which case inspect the current branch's dependency diff against its merge base with `main`.

For an explicit package/version input, do not run Git commands unless the target is ambiguous and Git evidence is needed to resolve it. For branch/PR inputs, inspect the referenced update; for no arguments, inspect the current branch's dependency diff. If the required branch diff or merge base is unavailable, ask the user for the missing package/version details instead of guessing.

## Workflow

### 1. Establish the exact update

1. For a branch/PR or no-argument review, inspect the dependency diff and identify every changed package, old version, and new version. For an explicit package/version input, use that range and do not run Git commands or inspect unrelated branch changes.
2. Locate all tracked configuration locations for each package. Do not assume a specific file: search the repository for the exact package identifier and verify whether equivalent runtime configs remain aligned.
3. State the update range and configuration files in scope. Keep grouped Renovate updates as separate package reviews unless their upstream release notes explicitly make them interdependent.

### 2. Research primary sources

For every package, prefer these sources in order:

1. upstream release notes and the tagged version comparison;
2. upstream changelog, migration guide, README, or documentation;
3. package registry metadata and repository links;
4. only when needed, upstream issues or pull requests that explain a release-note item.

Check the target version’s Pi README, command list and defaults even if the headlines cover other products. For other dependencies, check the equivalent integration docs. Compare with the old version or tagged source before calling a feature new. If sources disagree, check the shipped behavior or flag the uncertainty.
Do not infer behavior from a version number. Record source URLs and distinguish confirmed facts from missing release notes.

Classify each confirmed change as one or more of:

- breaking or migration required;
- security or privacy;
- configuration, authentication, or environment;
- user-visible behavior or commands;
- compatibility or runtime requirement;
- internal-only / no action expected.

Prioritize changes that alter this stack's setup, documented usage, supported Pi versions, permissions, endpoints, defaults, or security posture. Say explicitly when the update has no material user-facing change.

### 3. Discover relevant documentation

Do not assume that a package has one documentation file, that its filename matches the package name, or that it is an extension.

Search the whole repository documentation and configuration surface for:

- the exact package name, scoped and unscoped forms, and normalized name variants;
- the upstream repository and product names;
- commands, settings keys, environment variables, provider names, and features affected by the release;
- index and overview documents that link to or summarize the package;
- integration docs describing a relationship between the updated package and another extension, skill, utility, script, or runtime.

Start with `docs/`, `README.md`, tracked settings, scripts and `.agents/skills/`. Follow integration links. Look for where a developer would try the feature, even if its name has no search hits.

### 4. Decide and edit

Ask both questions for each package:

1. **What stopped being true?** Fix stale instructions, changed defaults and missing setup or security requirements.
2. **What can a developer do that the docs don’t show?** If a verified feature helps someone complete a task in this stack, add it where they’d look, even if nothing broke. Say when it needs an opt-in. If it predates the update, report it as an older documentation gap, not a release change.

Skip cosmetic fixes, unrelated products and tips already covered. Update an index only if its entry is missing or misleading. If neither question calls for an edit, explain why.

**Write for a teammate.** Lead with what they want to do. Show the shortest working example and say what to expect. Put prerequisites before the command and warnings beside the step they affect. Use plain, friendly language. Cut hype, filler, repetition and release-note summaries.

Keep edits focused. Preserve install commands and useful caveats unless upstream evidence proves they changed.

If editing package pins, preserve alignment across all tracked configurations where that package is intentionally present. Do not modify the dependency version merely because this skill reviewed it; Renovate or the user owns that change.

### 5. Verify

Give every doc one last edit. Can a teammate skim it, tell when to use the feature and try it without guessing? Fill in missing steps and cut anything that doesn’t help.

1. Re-read every changed document and validate its claims against the cited primary sources.
2. Validate changed JSON or JSON5 configuration when applicable.
3. Run the narrowest relevant repository check. For documentation-only changes, at minimum run `node scripts/sync-pi.mjs --dry-run` to confirm local skills and configuration still sync.
4. Report any unverified claim, unavailable source, or compatibility risk rather than guessing.

## Required response

Return this concise structure:

```markdown
## Upgrade
- `package`: old → new
- Tracked locations: ...

## Important changes
- [classification] confirmed change — impact on this stack

## Documentation review
- Updated: `path` — why
- Checked, no change: `path` — why

## Verification
- Commands/checks run: ...
- Sources: ...
- Risks or follow-up: ...
```

A valid outcome is **no documentation changes needed**. Do not manufacture edits to make the review appear useful.
