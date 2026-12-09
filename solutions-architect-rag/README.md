# Solutions Architect (enterprise code search / RAG)

Two prompts that let an AI agent map a multi-repository system and plan a change **without cloning anything**. Instead of local files, the agent uses an enterprise code-search MCP server (a retrieval-augmented index over your organisation's repositories) plus the GitHub MCP server for exact file contents.

If the agent can clone repositories locally, you may prefer [solutions-architect-non-rag](../solutions-architect-non-rag/README.md).

| Order | Prompt | Output |
|---|---|---|
| 1 | [map_system.prompt.md](./map_system.prompt.md) | `output/SYSTEMS_MAP.md` – services, call graph, auth model, evidence |
| 2 | [plan_solution.prompt.md](./plan_solution.prompt.md) | `output/PR_01_<repo>.md`, `output/PR_02_<repo>.md`, … – one plan per pull request |

## Before you start

You need two MCP servers (see [`.vscode/mcp.json`](../.vscode/mcp.json)):

| Server name | Tool the prompts call | Purpose |
|---|---|---|
| `enterprisecode` | `#tool:enterprisecode/search` | Semantic / RAG search across all of your organisation's repositories |
| `github` | `#tool:github/get_file_contents` | Fetch full files to confirm exact behaviour |

The enterprise code-search server is something you host: any MCP server that indexes your repositories and exposes a `search` tool will work. If your server or tool has a different name, update the `#tool:` references in both prompts to match.

## Usage

1. Run `map_system.prompt.md`. The agent first asks you for a starting artifact – a Docker Compose file, Terraform module, Helm chart, architecture document or repository path.
2. When it shares the list of repositories it investigated, add any it missed.
3. Review `output/SYSTEMS_MAP.md`.
4. Run `plan_solution.prompt.md`, replacing `{{USER_REQUEST}}` with the change you want.
5. Review the per-PR plan files and answer any open questions the agent raises.
