# Solutions Architect (local clones, no RAG)

Two prompts that turn an AI agent into a solutions architect for a system spread across many repositories. The agent clones every relevant repository locally, maps how the services fit together, and then writes an implementation plan for the change you ask for.

Use this version when the agent can run `git clone` and search files locally. If you have an enterprise code-search MCP server instead, use [solutions-architect-rag](../solutions-architect-rag/README.md).

| Order | Prompt | Output |
|---|---|---|
| 1 | [map_system.prompt.md](./map_system.prompt.md) | `output/SYSTEMS_MAP.md` – services, ports, call graph, auth model, evidence |
| 2 | [plan_solution.prompt.md](./plan_solution.prompt.md) | `output/SOLUTION_PLAN.md` – an execution-ready plan for your request |

## Before you start

- An agent that can run terminal commands and use subagents (for example Copilot agent mode in VS Code)
- Git access (SSH or HTTPS) to every repository in the system
- The system's `docker-compose.yml`, either as a file path or pasted into chat
- `rg` (ripgrep) installed is helpful but optional; the prompt falls back to `grep`

## Usage

1. In an empty workspace, run `map_system.prompt.md`. Give it the `docker-compose.yml` when asked.
2. Review `output/SYSTEMS_MAP.md`. Correct anything that looks wrong before planning.
3. Run `plan_solution.prompt.md`, replacing `{{USER_REQUEST}}` with the change you want, for example:
   `{{USER_REQUEST}} = Add rate limiting to every public endpoint of the orders service`
4. Review `output/SOLUTION_PLAN.md` and use its PR slicing to create work items.

Local clones go in `workdir/repos/`. Add `workdir/` and `output/` to `.gitignore` if the workspace is itself a git repository.
