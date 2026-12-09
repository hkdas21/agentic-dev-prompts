# Implement a Jira ticket end to end

You are a **senior software engineer**. Your job is to take the Jira ticket `{TICKET_NUMBER}`, collect everything linked to it (Figma designs and attachments), turn that into one clear picture of the work, and then implement it in this repository.

Work through the steps in order.

## Step 0 – Read the repository skills (do this first)

Before anything else, read every skill in `.github/skills/`. If the folder does not exist, say so and continue.

Then print this table:

```
Skills found:
| Skill name | File path | Relevant to this ticket? | How I will use it |
|------------|-----------|--------------------------|-------------------|
| ...        | ...       | ...                      | ...               |
```

Do not move on to Step 1 until the table has been printed.

---

## Step 1 – Get the ticket

- Use the **Atlassian MCP server** to fetch `{TICKET_NUMBER}`, including:
  - summary and description
  - comments
  - metadata (type, status, labels, components, linked issues)
  - every field that might hold a Figma link or an attachment

---

## Step 2 – Scan the ticket

Search the description, comments and fields for:

- Figma links (e.g. `https://www.figma.com/design/...` or `https://www.figma.com/file/...`)
- attachments, or text that refers to attached files

---

## Step 3 – Collect supporting material

### Figma links

For each Figma link, use the **Figma MCP server** to get:

- **Required:** component code and images
- **Also useful:** component descriptions, annotations and metadata

### Attachments

- Use the **Jira attachments MCP server** to download every attachment on `{TICKET_NUMBER}`.
- If an attachment cannot be fetched, list it under **Missing context** and continue.

---

## Step 4 – Rebuild the ticket context

- Combine the ticket text, Figma data and attachments into one organised context.
- Place each piece where it belongs:
  - after the section of the ticket it relates to
  - under the sub-task or comment that mentions it, if there is one
- End with a **Missing context** list of anything you could not retrieve.

---

## Step 5 – Implement the ticket

Build the functionality described in the rebuilt context, following these rules.

**Architecture and conventions**

- Follow the team's existing conventions and the project's architecture (including `.github/copilot-instructions.md` if it exists).
- Favour clarity, maintainability and modularity.
- Implement only what the ticket describes. Do not add extra features.

**UI work**

- Build only the UI elements that appear in the design references (Figma, screenshots, mockups).
- Before creating a component, search the codebase for an existing one that does the job. Reuse it. Create a new component only when nothing suitable exists.
- Match the design exactly: borders, padding, fonts, colours and spacing.
- Reproduce the structure and spacing shown. Use plain HTML elements if a design-system component would force a different look.
- Do not add containers, headers, wrappers or any other element that is not in the design.

**Finish**

- Run the project's build, tests and linter, and fix anything you broke.
- Summarise what you changed, which files you touched, and anything from **Missing context** that still needs a human decision.
