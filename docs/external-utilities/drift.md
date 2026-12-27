# Drift

[Drift](https://github.com/fiberplane/drift) flags Markdown guides for review when linked code changes. It can’t tell whether the prose is accurate. Pi runs it as a shell command, not an extension. This stack doesn’t install it or run it in CI.

Use it for behavior you maintain here, such as `/preset`. For third-party extensions, use `upgrade-review` to compare pinned versions with upstream releases. Linking every guide to `settings.json` would flag unrelated package updates and still miss changes in upstream behavior.

## Install where Pi runs commands

Upstream ships macOS and Linux binaries. On Windows, use a Linux environment such as WSL or a devcontainer. Install with `brew install fiberplane/tap/drift` or pin a [release](https://github.com/fiberplane/drift/releases) with the installer:

```sh
curl -fsSL https://drift.fp.dev/install.sh | sh -s -- --version v0.10.1
```

Check `drift --version` in the same shell Pi uses. The optional `npx skills add fiberplane/drift` installs workflow instructions, not the CLI. Skip it for manual or CI-only checks.

## Try one guide

Run from the project root. Start with `drift status` if the project already has a `drift.lock`. For example, the [preset guide](../extensions/preset.md) describes both the command implementation and the tool lists:

```sh
drift link docs/extensions/preset.md extensions/preset.ts
drift link docs/extensions/preset.md presets.json
drift check
```

`drift link` records signatures in the project’s `drift.lock`. Review and commit it with the guide if you adopt Drift. Link before changing code: the baseline includes uncommitted edits.

For a guide about just one function, use `extensions/preset.ts#loadPresets` instead of the whole TypeScript file. Drift ignores TypeScript formatting changes but compares JSON as raw content, so even reformatting `presets.json` can trigger review.

## Review a change with Pi

> Before editing presets, run `drift refs extensions/preset.ts` and `drift refs presets.json`. After the change, run `drift check`. Compare each flagged guide with the diff, fix stale examples and report anything you couldn’t verify.

`drift check` exits 1 for stale links. Review **all** links for the guide before refreshing them:

- **Guide needed edits:** update it, then run `drift link docs/extensions/preset.md`.
- **Guide still accurate:** Drift can [refuse to refresh unchanged prose](https://github.com/fiberplane/drift/tree/v0.10.1/examples/relink-gate). Only after verifying the guide, run `drift link docs/extensions/preset.md --doc-is-still-accurate`. Don’t automate this override.
- **Guide no longer covers a target:** remove only that link, for example `drift unlink docs/extensions/preset.md presets.json`.

Rerun `drift check` and review the `drift.lock` diff alongside the code and docs.

## Optional CI

Once the links prove useful locally, run `drift check` on a Linux runner after checkout and setup. The [setup action](https://github.com/fiberplane/drift/blob/v0.10.1/action.yml) defaults to the latest CLI; set its `version` input to match local use. Full Git history helps with blame, not detection. See the [CI example](https://github.com/fiberplane/drift/tree/v0.10.1#ci).
