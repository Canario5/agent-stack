## skill-creator (Pi port)

> /skill:skill-creator Improve our review skill. Propose two realistic tests and a near-miss before running anything.

This local [Pi port](../../.agents/skills/skill-creator/SKILL.md) uses Node.js, not the upstream Python scripts. It isn’t managed by Skills CLI.

### Compare a change with the old skill

**Approve the prompts, model, cost and write scope first.** Each run uses tokens and can run tools. Separate sessions don’t isolate the file system.

1. Save a copy of the old skill before editing. Prepare the eval cases and choose a new workspace.
2. Run the comparison from the repo root, replacing the placeholders. On Windows add `--pi <path-to-pi/dist/bundle/cli.js>` instead of a command shim.

```text
node .agents/skills/skill-creator/scripts/pi_eval.mjs <candidate-dir> <evals.json> <new-workspace> --model <provider/model> --baseline <old-skill-dir>
```

3. Grade both outputs for each case. Only then aggregate the results and generate the review:

```text
node .agents/skills/skill-creator/scripts/aggregate_benchmark.mjs <workspace> --skill-name <name>
node .agents/skills/skill-creator/eval-viewer/generate_review.mjs <workspace> --benchmark <workspace>/benchmark.json --static <workspace>/review.html
```

Open only trusted reports. The viewer can load Google Fonts and SheetJS from the network. Omit `--static` for the local feedback server.

- **Source:** [Anthropic skill-creator](https://github.com/anthropics/skills/tree/34040c9c568585f6929bedeaad110ad08f079624/skills/skill-creator), Apache-2.0; upstream assets and license are bundled. This is a local fork, not a Skills CLI-managed update.
