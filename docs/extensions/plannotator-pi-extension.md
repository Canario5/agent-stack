# Plannotator for Pi

## Review a plan before Pi edits code

Start Pi with `pi --plan`, or toggle plan mode with `/plannotator-plan-mode` or `Ctrl+Alt+P`. If the [local connector](./plannotator-control.md) already started planning, skip this step.

To cancel an open plan review, toggle plan mode off. `Esc` won’t cancel it.

Put the filename in your prompt:

> Draft a checklist in `plan.md` for adding a quickstart to the README. Submit it for review and wait for my approval.

In the browser, comment on a step and **send feedback** for another draft. Choose **Approve** when you want Pi to start. The terminal checklist tracks progress.

**If the review UI is unavailable, stop.** Plannotator can auto-approve without an interactive UI or its browser assets. An `executing` status alone doesn’t prove you approved. Planning limits Pi’s `write` and `edit` tools to Markdown inside the working directory. It doesn’t block shell commands.

## Pick what to review

| To review… | Run in Pi |
|---|---|
| Your working changes | `/plannotator-review` |
| Another worktree | `/plannotator-review ../feature` |
| A pull request | `/plannotator-review https://github.com/owner/repo/pull/123` |
| A saved diff, even outside a repo | `/plannotator-review --patch-file changes.patch` |
| A document or folder | `/plannotator-annotate README.md` |
| Pi’s last answer | `/plannotator-last` |
| A running local app | `/plannotator-annotate http://localhost:5173` |

**Have a question before you approve?** Choose **Ask this session** in the review. The question goes to your current Pi chat. If Pi is busy, you can wait or interrupt. Remote reviews use a separate provider.

**Stacked branches:** `/plannotator-review --base feature/part-1 --diff-type merge-base` starts the comparison at the branch below yours. You can change the view in the browser.

**Beyond the diff:** choose **All files** to browse unchanged code. In a local Git diff, enable **Call Flow** under **Settings → Analysis** to compare inferred calls before and after the change. This downloads the analyzer and language packs.

**Local apps:** use your dev server’s port. The loopback proxy keeps navigation and hot reload working. In remote sessions, use `--static` for a snapshot instead.

## Ask Pi to open a review

The commands above work without the optional `plannotator` tool. To let Pi open reviews for you, set `PLANNOTATOR_AGENT_TOOL=1` before starting interactive Pi, or set `"agentTool": true` in `~/.plannotator/config.json` and run `/reload`.

> Open `proposal.md` and `tasks.md` together in Plannotator. Ask for approval and wait for my decision.

With `gate: true`, both files share one **Approve** button. Pi gets a review ID and URL right away. Your decision arrives later in chat. Approving the files doesn’t start plan execution.

Ask Pi to list open reviews or close one by ID. Closing keeps unsent comments as drafts. Plan reviews need your decision or an exit from plan mode.

## Use Inbox for follow-up questions

Install the [Plannotator CLI](../external-utilities/plannotator-cli.md). Before running `plannotator inbox`, set `PLANNOTATOR_INBOX_CONNECT=0` to skip automatic agent connections. Inbox can add instructions to connected agents’ files, including this stack’s `~/.pi/agent/AGENTS.md`.

Run `plannotator inbox` once. After that, open it from Pi with `/plannotator-inbox`.
Inbox question cards can show attached pictures before their explanation. Open a picture full screen to step through images, add a markup or Box comment, or pick an answer. The Inbox’s Artifacts page also lets you mark files Key, archive them, or move them to Trash (which auto-empties after 30 days).

To let Pi send questions and read replies, set `PLANNOTATOR_INBOX_TOOL=1` before starting a new interactive session. Replies reach Pi when it’s idle. This tool is separate from the review tool; both are off by default.

**Starting agents from Inbox** is a separate setting. It’s on by default on macOS and Linux and unavailable on Windows. Turn it off under **Settings → Agents**.

## Setup and privacy

Both stack configs already include the extension. For a standalone install, replace `x.x.x` with the version in [settings.json](../../settings.json): `pi install npm:@plannotator/pi-extension@x.x.x`.

- **Runtime:** Pi 0.79.1 or newer. Upstream recommends patched Node releases (22.23.4+, 24.22.1+ or 26.12.1+).
- **Plan settings:** `~/.pi/agent/plannotator.json` overrides package defaults. `.pi/plannotator.json` takes precedence only when Pi trusts the project. Use `instructions` for phase prompts, not `systemPrompt`. An `activeTools` list replaces the inherited list.
- **Browser:** `PLANNOTATOR_BROWSER=none` prints the URL without opening it. If a reverse proxy rewrites `Host`, add its hostname to `PLANNOTATOR_ALLOWED_HOSTS`.
- **Feedback:** submitted comments are saved in `~/.plannotator/feedback/`. Set `PLANNOTATOR_FEEDBACK_HISTORY=0` to stop future saves. Delete the directory to remove old records.
- **Usage ping:** [this stack’s installer](../../scripts/install-tools.mjs) sets `NO_ANON_PING=1` to disable Plannotator’s daily ping.

[Upstream Pi guide](https://github.com/backnotprop/plannotator/blob/main/apps/pi-extension/README.md) · [Optional CLI skills](../external-utilities/plannotator-cli.md#related-skills)
