# Agentic Dev Prompts

Reusable **prompt chains** that turn an AI coding agent (GitHub Copilot in agent mode, or any chat agent that can read files, write files and call tools) into a teammate that understands *your* project.

Each chain splits a real engineering job into small, numbered steps. Every step saves its output to disk, and the next step reads it. Context builds up step by step instead of being guessed in one big prompt.

Created and maintained by **Himanshu Kumar** ([@hkdas21](https://github.com/hkdas21)).

## What's inside

| Folder | What it helps the agent do |
|---|---|
| [`understanding-code/instruction-generation`](./understanding-code/instruction-generation/README.md) | Analyse a codebase and write a project-specific `.github/copilot-instructions.md` |
| [`understanding-code/signatures.prompt.md`](./understanding-code/signatures.prompt.md) | Summarise API signatures and how the layers fit together, with a Mermaid diagram |
| [`writing-code/generate-feature`](./writing-code/generate-feature/README.md) | Implement a Jira ticket end to end, pulling in Figma designs and attachments |
| [`writing-code/specs`](./writing-code/specs/README.md) | Plan, review, refine and implement a feature spec in short loops |
| [`writing-stories/from-figma`](./writing-stories/from-figma/README.md) | Turn a Figma page into screen analyses, shell stories and full user stories (6 steps) |
| [`writing-stories/from-figma-alt`](./writing-stories/from-figma-alt/README.md) | A shorter, 4-step version of the Figma flow |
| [`writing-stories/from-images`](./writing-stories/from-images/README.md) | The same story flow, working from downloaded PNG screens |
| [`solutions-architect-non-rag`](./solutions-architect-non-rag/README.md) | Map a multi-repo system from local clones, then plan a change |
| [`solutions-architect-rag`](./solutions-architect-rag/README.md) | Map and plan using an enterprise code-search (RAG) MCP server instead of local clones |
| [`crop-image`](./crop-image/crop-image.md) | Crop a screenshot down to one UI element using a 5×5 grid |

## Featured chains

### 1. Copilot instructions generator

**Path:** `understanding-code/instruction-generation`

Produces a `copilot-instructions.md` that gives AI tools (and new team members) a structured picture of your codebase.

- Identifies the tech stack and the problem domain
- Sorts every file into a category by its role
- Finds the architectural domains and the rules they enforce
- Extracts the conventions that make this codebase different from the defaults

→ [Open the chain](./understanding-code/instruction-generation/README.md)

### 2. Jira ticket to code

**Path:** `writing-code/generate-feature`

Give the agent a Jira ticket number. It reads the ticket, fetches linked Figma designs and attachments, organises the context, and then implements the feature using your project's conventions.

→ [Open the chain](./writing-code/generate-feature/README.md)

### 3. Figma (or screenshots) to user stories

**Path:** `writing-stories/`

Walks the agent from raw designs to development-ready stories: per-screen analysis, a prioritised list of small "shell stories", then full stories with nested Gherkin acceptance criteria.

→ [Story writing guide](./writing-stories/STORY-WRITING-GUIDE.md)

### 4. Solutions architect

**Paths:** `solutions-architect-non-rag`, `solutions-architect-rag`

Two prompts per folder: first map the current system across all its repositories, then produce an implementation plan for a requested change. Pick the non-RAG version if the agent can clone repositories locally, or the RAG version if you have an enterprise code-search MCP server.

→ [Non-RAG prompts](./solutions-architect-non-rag/README.md) · [RAG prompts](./solutions-architect-rag/README.md)

## How to use

### Requirements

- [GitHub Copilot](https://github.com/features/copilot) in VS Code (agent mode), or another AI agent with file and tool access
- MCP (Model Context Protocol) servers where a chain needs them (Jira, Figma, GitHub, code search). A starter configuration is in [`.vscode/mcp.json`](./.vscode/mcp.json)
- A codebase, ticket or design to work on

### Getting started

1. Open this repository: https://github.com/hkdas21/agentic-dev-prompts
2. Pick the chain you need and read its `README.md`.
3. Copy the example kick-off prompt from that README into your agent's chat.
4. Fill in the parameters, for example:
   - `{output_folder}` – where step outputs are saved (default `.results`)
   - `{final_output_file}` – the final file to create
   - `{TICKET_NUMBER}` – for the Jira chain
5. Let the agent run every step in order. Each step depends on the ones before it.

> Tip: `.results/` is in [`.gitignore`](./.gitignore). Step outputs stay local unless you decide to commit them.

## Repository layout

```
agentic-dev-prompts/
├── .vscode/mcp.json                 # Starter MCP server configuration
├── crop-image/                      # Single prompt: crop an image to one element
├── solutions-architect-non-rag/     # System map + plan from local clones
├── solutions-architect-rag/         # System map + plan from enterprise code search
├── understanding-code/
│   ├── instruction-generation/      # 6-step chain → copilot-instructions.md
│   └── signatures.prompt.md
├── writing-code/
│   ├── generate-feature/            # Jira ticket → working code
│   └── specs/                       # Spec plan / check / implement loop
└── writing-stories/
    ├── STORY-WRITING-GUIDE.md       # Shared story format used by all story chains
    ├── from-figma/                  # 6-step Figma flow
    ├── from-figma-alt/              # 4-step Figma flow
    └── from-images/                 # PNG screens flow
```

## Contributing

Ideas for a new chain, or a fix for an existing one, are welcome. See [CONTRIBUTING.md](./CONTRIBUTING.md).

## License

[MIT](./LICENSE) © 2026 Himanshu Kumar. See [NOTICE.md](./NOTICE.md) for acknowledgements.
