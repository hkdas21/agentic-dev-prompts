# Contributing to Agentic Dev Prompts

Thanks for helping improve **Agentic Dev Prompts**. This repository is a library of prompt chains that help AI agents carry out real software engineering work. New chains, fixes, examples and feedback are all welcome.

---

## How to contribute

1. **Fork** the repository and clone your fork.
2. Create a branch:
   ```bash
   git checkout -b feature/my-new-chain
   ```
3. Make your changes.
4. Commit and push:
   ```bash
   git commit -m "Add <short description of the change>"
   git push origin feature/my-new-chain
   ```
5. Open a pull request that explains what you changed and why.

---

## What you can contribute

### Prompt chains
- A new chain that automates a specific engineering task
- Clearer wording, wider coverage or better accuracy in an existing chain
- Better formatting of step instructions

### Examples
- Sample inputs and outputs for an existing chain
- Kick-off prompts that worked well for you in Copilot Chat or another agent
- Small demo repositories or scenarios to test a chain against

### Issues and feedback
- Steps that produce wrong or incomplete results
- Ideas for new workflows
- Suggestions for structure or documentation

---

## How a chain is laid out

Put every chain in its own folder. Each chain needs:

- A `README.md` that covers:
  - what the chain does
  - a copy-paste kick-off prompt for Copilot (or another agent)
  - required parameters, MCP servers and setup
- One Markdown file per step, numbered in run order: `1-step-name.md`, `2-step-name.md`, …

Every step should state:
- **Reads:** which files from earlier steps it needs
- **Writes:** the exact path(s) it creates
- **Next:** which file to open after it finishes

Use the same parameter names everywhere in a chain (for example `{output_folder}`, not a mix of `{output_folder}` and `{output-folder}`).

---

## Style

- Short sentences and plain words
- Consistent folder and file naming (kebab-case)
- Assume the reader knows GitHub Copilot or AI agents, but not your workflow
- Tell the agent what *not* to do as well as what to do, when mistakes are likely

---

## Questions

Open an issue if you are unsure about something or want to discuss an idea before sending a pull request.

— Himanshu Kumar
