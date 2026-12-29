---
name: gitkb
description: Use GitKB when the user asks who calls a function, what a change will break, where a symbol is defined, which code is dead, or asks about the project's GitKB tasks, specs and decisions.
---

# GitKB

GitKB is a local CLI with two parts:

- **Code intelligence.** An index of the repository's symbols and call graph, built from the syntax tree. It works in any Git repository, with no setup.
- **Knowledge base.** Versioned documents (tasks, specs, decisions, incidents) stored with the repository in `.kb/`. It exists only where the project ran `git-kb init`.

Everything runs on this machine. Code-intelligence commands read the repository and write only the index under `.kb/`.

## Check first

```bash
git-kb --version          # is GitKB installed?
git-kb code --help        # is the code extension installed?
git-kb info               # does this project have a knowledge base?
```

- No `git-kb`: tell the user GitKB is not installed and point them to https://gitkb.com/docs/getting-started/quick-start/. Do not install it yourself. Use text search meanwhile.
- `git-kb code --help` fails: the `git-kb-code` extension is missing. Say so, and use text search and file reads for code questions.
- `git-kb info` fails: there is no knowledge base here. Code intelligence still works. Offer `git-kb init` followed by `git-kb init grok` only if the user wants tasks and specs kept with the repository.

## Code questions

Prefer the `gitkb-code` MCP tools when they are connected (`kb_symbols`, `kb_callers`, `kb_callees`, `kb_impact`, `kb_dead_code`). Otherwise run the CLI with `--json`:

```bash
git-kb code symbols "<name>" --json        # find a definition
git-kb code symbols --file <path> --json   # list what a file defines
git-kb code callers "<symbol>" --json      # who calls this
git-kb code callees "<symbol>" --json      # what this calls
git-kb code impact <path> --json           # what a change to this file reaches
git-kb code dead --json                    # symbols nothing calls
```

Check callers before you change a signature, and impact before a large edit to a file.

If a query returns nothing for code that exists, the index is missing or stale:

```bash
git-kb code doctor --json
git-kb code index
```

Use plain text search for exact strings, logs, configuration, documentation and generated files. The call graph does not cover them.

## Knowledge base

Where `git-kb info` succeeds, use the `gitkb` MCP tools (`kb_board`, `kb_search`, `kb_show`) if the project registered that server with `git-kb init grok`. Otherwise use the CLI:

```bash
git-kb board --json            # tasks by status
git-kb search "<query>" --json # find documents
git-kb show <slug> --json      # read one
```

Read the relevant task or spec before starting work it covers. Change a document only when the user asks: `git-kb checkout <slug>`, edit the file, then `git-kb commit -m "<message>" <slug>`. Always name the documents you commit.

Do not push, pull or sync the knowledge base unless the user asks. Those commands talk to the project's configured remote.
