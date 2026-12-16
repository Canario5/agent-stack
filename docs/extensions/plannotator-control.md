# plannotator-control

A small local extension that lets Pi enter Plannotator plan mode and check its status. It connects the global agent workflow to Plannotator; it does not replace Plannotator or approve plans.

## Setup

Run the normal config sync, then restart Pi:

```bash
node scripts/sync-pi-config.mjs
```

This installs the connector and copies [`global-workflow.md`](../../global-workflow.md) to `~/.pi/agent/AGENTS.md`. That workflow tells Pi to use plan mode for nontrivial work. The sync replaces the global `AGENTS.md`; edit the repository source, not the generated copy.

## What it does

Pi can call `plannotator_control` with either action:

- `enter` — enter planning mode if idle; leave an existing planning or execution session unchanged.
- `status` — report `idle`, `planning`, or `executing`.

After entering, Pi drafts a Markdown plan and submits it with `plannotator_submit_plan`. You review and approve the plan before implementation. On a timeout, check status before retrying: the original request may have succeeded.

**Execution order:** The tool uses `executionMode: "sequential"` so it finishes before later calls in the same batch. Pi should enter plan mode and wait for confirmation before continuing. If entry fails, later calls are not automatically cancelled.

**Wait for a human decision.** The connector requires interactive Pi, but missing browser assets can still cause automatic approval. If Plannotator warns that review is unavailable, stop and restore the UI before continuing.

## Verify

In a fresh, interactive Pi session, ask for a small but nontrivial change and tell Pi to plan first. Confirm that it calls `plannotator_control`, Plannotator opens a plan review, and Pi waits for your decision. Reject or comment once; Pi should revise the plan without implementing it. Approve only when ready.

The connector uses Plannotator’s `plannotator:request` event. A status of `executing` doesn’t prove approval. [Plan mode](./plannotator-pi-extension.md) doesn’t block shell commands.

## Remove

Remove the connector copy from `~/.pi/agent/extensions/`, its `write()` entry from `scripts/sync-pi-config.mjs`, and its instructions from `global-workflow.md`; then sync and restart Pi. Removing the connector alone leaves the workflow instructions pointing to a missing tool. The manual fallback is `/plannotator-plan-mode`.
