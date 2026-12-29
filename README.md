# GitKB for Grok Build

Ask Grok who calls a function, what a change will break, or what the project decided last month, and get an answer from the code and the project's own records.

GitKB is a local CLI. This plugin connects it to Grok Build:

| Component | What it does |
|---|---|
| MCP server `gitkb-code` | Answers code questions from an AST-backed index: symbols, callers, callees, impact, dead code. Runs `git-kb-code mcp`. |
| Skill `gitkb` | Tells Grok when to use GitKB, when to use text search, how to read the project's knowledge base, and what to do when GitKB is not installed. |

There are no hooks, commands or scripts.

## Install

Install the GitKB CLI first:

```bash
brew install gitkb/tap/gitkb
```

Other platforms and release archives: https://gitkb.com/docs/getting-started/quick-start/

Then add the plugin:

```bash
grok plugin install gitkb/gitkb-grok-plugin
```

## Try it

Open any Git repository in Grok Build and ask:

- "What calls `authenticate`?"
- "What breaks if I change `src/auth.rs`?"
- "Find dead code in this project."

Code intelligence needs no setup. The first question builds the index.

To keep tasks, specs and decisions with the repository, run this once in the project:

```bash
git-kb init
git-kb init grok
```

`git-kb init grok` registers the knowledge-base MCP server (`git-kb mcp`) in that project's `.grok/config.toml`. The plugin does not ship that server, because it only starts inside an initialised project.

## What it touches

- **Runs:** `git-kb-code mcp` from your `PATH`, and the `git-kb` commands the skill names. The plugin ships no executable of its own and downloads nothing.
- **Reads:** source files in the repository you open, to build the code index.
- **Writes:** the index and knowledge-base documents under the repository's `.kb/` directory.
- **Network:** none for code intelligence. The knowledge base talks to a remote only if the project configured one with `git-kb remote add`, and only when you run a sync command. The plugin itself calls no endpoint.
- **Credentials:** none. A project that syncs its knowledge base uses the token that project configured for `git-kb`; the plugin never reads it.
- **Telemetry:** none from the plugin.

## When something is missing

- No `git-kb` on `PATH`: the MCP server does not start. The skill tells Grok to say so and to use text search.
- `git-kb` without the `git-kb-code` extension: the same. The knowledge-base commands still work.
- No knowledge base in the project: code intelligence still works. Knowledge-base commands answer `No gitkb knowledge base found`, and the skill tells Grok to offer `git-kb init` only if you want one.

## Documentation

- [Quick start](https://gitkb.com/docs/getting-started/quick-start/)
- [Code intelligence](https://gitkb.com/docs/core-concepts/code-intelligence/)
- [MCP setup](https://gitkb.com/docs/getting-started/mcp-setup/)

## License

MIT
