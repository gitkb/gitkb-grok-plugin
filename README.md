# GitKB for Grok Build

GitKB is the knowledge layer for your agents. It keeps a project's tasks, specs and decisions as versioned Markdown documents beside the code, so Grok starts each session knowing what earlier sessions, and your other agents, already worked out.

It is a companion to Git, built for knowledge instead of code: documents have history, diffs and three-way merges, they link to each other and to commits, and they stay on your machine unless you choose to sync them.

| Component | What it does |
|---|---|
| MCP server `gitkb` | The knowledge base: read the board, search, create and update tasks and specs, commit. Runs `git-kb mcp`. |
| Skill `gitkb-knowledge` | The working habit: read what the project knows before starting, write the task before the code, record decisions as you go, commit before stopping. |

There are no hooks, commands or scripts.

## Install

Install the GitKB CLI:

```bash
brew install gitkb/tap/gitkb
```

Other platforms and release archives: https://gitkb.com/docs/getting-started/quick-start/

Add the plugin:

```bash
grok plugin install gitkb/gitkb-grok-plugin
```

Give the project a knowledge base, once per repository:

```bash
git-kb init
```

That writes a `.kb/` directory in the repository. It needs no account and contacts nothing. Start a new Grok session afterwards.

## Try it

- "Write a task for adding rate limiting to the API, with acceptance criteria."
- "What is on the board?"
- "Pick up the active task and tell me what is left."
- "Record why we chose Postgres over SQLite as a decision."

Close the session, open a new one, and ask what is in flight. The answer comes from the documents, not from a transcript.

## What it touches

- **Runs:** `git-kb mcp` from your `PATH`, and the `git-kb` commands the skill names. The plugin ships no executable and downloads nothing.
- **Reads and writes:** the knowledge-base documents under the repository's `.kb/` directory. Nothing outside the repository.
- **Network:** none by default. If you add a remote with `git-kb remote add`, the sync commands talk to that remote. The skill tells Grok not to sync unless you ask.
- **Credentials:** none to install or use. A project that syncs uses the token you configured for `git-kb`; the plugin never reads it.
- **Telemetry:** none from the plugin.

## When something is missing

- **No `git-kb` on `PATH`:** the MCP server does not start. The skill tells Grok to say so and point you at the install guide.
- **No knowledge base in the repository:** `git-kb mcp` exits with `No gitkb knowledge base found`, so the server shows as failed there. The skill tells Grok to offer `git-kb init` and to run it only if you agree.

## One project, several agents

`git-kb init grok` writes the same MCP server and GitKB's full skill set into the repository itself, under `.grok/`. Use it instead of this plugin when you want every teammate's Grok to get GitKB from the repository. `git-kb init claude`, `git-kb init codex` and the others do the same for their agents, all on one knowledge base.

## Documentation

- [Quick start](https://gitkb.com/docs/getting-started/quick-start/)
- [MCP setup](https://gitkb.com/docs/getting-started/mcp-setup/)
- [All documentation](https://gitkb.com/docs)

## License

MIT
