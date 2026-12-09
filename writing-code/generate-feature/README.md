# Jira Ticket to Code

A prompt that takes a Jira ticket number and walks an AI agent all the way from "read the ticket" to "implement the feature". Along the way it collects the linked Figma designs and any ticket attachments, so the agent builds from the full picture rather than the ticket text alone.

## What it does

1. Reads the repository's skills so it knows the team's conventions
2. Fetches the Jira ticket – description, fields and metadata
3. Finds Figma links and attachment references in the ticket
4. Pulls component code, images and annotations from Figma, and downloads attachments
5. Rebuilds the ticket as one organised context document
6. Implements only what the ticket and designs describe, reusing existing components

This works best where the agent has MCP access to Jira, Figma and an attachments service.

## Usage

Paste something like this into Copilot (agent mode) in the repository where the feature should be built:

```
{TICKET_NUMBER} = ABC-123

1. Open this repository on GitHub: https://github.com/hkdas21/agentic-dev-prompts
2. Run the prompt `writing-code/generate-feature/generate-feature.md`.
```

Or paste the contents of [generate-feature.md](./generate-feature.md) straight into the agent and set `{TICKET_NUMBER}`.

## What the agent needs to be able to do

- Read Jira issues through the Atlassian MCP server
- Read Figma files and download images through a Figma MCP server
- Download ticket attachments through an attachments MCP server
- Parse ticket descriptions, comments and metadata
- Read and write files in the workspace

## Parameters

| Parameter | Meaning | Example |
|---|---|---|
| `{TICKET_NUMBER}` | The Jira issue to implement | `ABC-123` |

---

# Setup: MCP servers

Configure these MCP servers in VS Code before you run the prompt.

| Server | Used for |
|---|---|
| **GitHub MCP server** | Repository context and GitHub operations |
| **Atlassian MCP server** | Reading the Jira ticket (`https://mcp.atlassian.com/v1/sse`) |
| **Figma MCP server** | Component code, images, descriptions and annotations from Figma |
| **Jira attachments MCP server** | Downloading files attached to the ticket |

### 1. Install the GitHub, Atlassian and Figma servers

Follow the instructions on the VS Code MCP page: https://code.visualstudio.com/mcp

Each server has its own sign-in and permission steps, so read its documentation. A starter configuration for this repository is in [`.vscode/mcp.json`](../../.vscode/mcp.json).

### 2. Add a Jira attachments server

The Atlassian server reads ticket text, but you also need a server that can **download attachments** for a Jira issue. Use any MCP server that does this (a community server, or one your team hosts). Add it to your user `mcp.json` or the workspace `.vscode/mcp.json`:

```json
"jira-attachments": {
  "type": "http",
  "url": "https://<your-attachments-mcp-host>/mcp"
}
```

If you don't have one, the prompt still works; the agent will tell you which attachments it could not fetch so you can add them by hand.

More about MCP servers in VS Code: https://code.visualstudio.com/docs/copilot/chat/mcp-servers

## Next steps

With the servers configured, run [generate-feature.md](./generate-feature.md) for any ticket and review the result like any other pull request.
