## llm-wiki

- **Install:** `pi install npm:@micuintus/llm-wiki@x.x.x`
- **Full docs:** [llm-wiki README](https://github.com/micuintus/llm-wiki#readme)

### What it adds

`llm-wiki` gives Pi a skill for maintaining a plain-markdown personal or project knowledge base using Karpathy's LLM Wiki pattern.

Use it for:
- saving durable notes from papers, articles, chats, books, or agent sessions
- compiling raw sources into cross-linked topic pages
- tracking decisions, bugs, open questions, and synthesized knowledge
- asking what the wiki already knows about a topic

### How to use it

Use `llm-wiki` when something should be remembered beyond the current chat. It is not automatic; ask Pi to save or query the wiki.

Common requests:

```text
/skill:llm-wiki start a new project wiki for this repo.
```

```text
/skill:llm-wiki save these notes about our deployment process to the wiki.
```

```text
/skill:llm-wiki add this article to the wiki and update any related topic pages.
```

```text
/skill:llm-wiki what does the wiki say about local-first sync?
```

What Pi should do:

| Request | What happens |
|---|---|
| Start a wiki | Create `llm-wiki/` starter files and propose schema choices. |
| Save notes or an article | Register the source, write or update topic pages, then update the wiki index and log. |
| Ingest a Pi session | Read only the selected session log, extract durable decisions/errors/artifacts, then compile useful knowledge into the wiki. |
| Ingest a web chat | With the separate `@micuintus/ingest-web-chat` skill installed, import one selected chat URL into `raw-sources/conversations/`, then compile useful knowledge into topic pages. |
| Ask the wiki | Read existing wiki pages and answer with links/citations where possible. |

### Import a conversation

Check for secrets before saving or committing transcripts. Name the specific Pi session you want to import, not your whole history.
```text
/skill:llm-wiki ingest today's Pi session about the extension docs.
```

Pi only imports the session you ask for. It can save useful decisions, problems, changed files, and outcomes to the wiki. It does not automatically archive all Pi chats.

Web chats require a separate package: `pi install npm:@micuintus/ingest-web-chat`. It reads a selected conversation through a signed-in Chrome debugging session, not an MCP server. Review the saved source before asking Pi to turn it into wiki pages.

### Notes
- Wiki files live as markdown, usually under `llm-wiki/` in the project.
- This complements project docs; it does not replace README or user-facing documentation.
- The skill expects `SCHEMA.md`, `index.md`, `log.md`, and `raw-sources/` conventions once a wiki exists.
- For new wikis, let the skill create starter stubs and propose schema choices before ingesting sources.
