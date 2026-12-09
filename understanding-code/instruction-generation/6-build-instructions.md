# Step 6 – Build the instructions file

**Reads:** everything in `{output_folder}/`
**Writes:** `{final_output_file}`

You are a senior AI engineer setting up a project-specific experience for AI coding agents. Your job is to write one Markdown instructions file at:

`{final_output_file}`

Any AI assistant will use this file to build new features that are **consistent with this codebase and follow its conventions**.

## Source material

Combine all of the following:

| File | What it gives you |
|---|---|
| `{output_folder}/1-techstack.md` | Technology choices, problem domain and boundaries |
| `{output_folder}/2-file-categorization.json` | The file categories and example files for each |
| `{output_folder}/3-architectural-domains.json` | Each domain's required patterns and constraints |
| `{output_folder}/4-domains/{domain}.md` | How each domain is implemented, with real code |
| `{output_folder}/5-style-guides/{category}.md` | The distinctive conventions of each file category |

---

## What `{final_output_file}` must contain

### 1. Overview

- Explain that the file helps AI coding assistants build features that match the project's architecture and style.
- State that everything in it comes from patterns observed in the codebase, not from invented practices.
- Give a short project snapshot: main language and framework, what the application does, and what is out of scope (from `1-techstack.md`).

### 2. File category reference

For each category in `2-file-categorization.json`:

- explain what the category is
- list one or two representative files
- summarise the key conventions from `5-style-guides/{category}.md`

### 3. Feature scaffold guide

Explain how to plan and build a new feature:

- how to decide which categories of files are needed
- where each file goes
- how to follow the naming and structure conventions
- worked examples: the files to create for a new component, a new hook or service, and a new API integration (adjust these to whatever this project actually has)

Refer to real conventions in the project. For example, if Storybook is used, include `*.stories.tsx`; if styles are colocated as `.module.css`, say so.

### 4. Integration rules

Turn the rules in `3-architectural-domains.json` (and the constraints in `4-domains/`) into a clear list, such as:

- "All HTTP calls go through `src/lib/httpClient.ts`."
- "Components use colour and spacing tokens from the design system, never raw values."
- "Global state changes only through actions in `src/store/`."

These rules stop an AI from generating files that break the architecture.

### 5. Example prompt

Show how a user might ask Copilot for a feature, for example:

> "Add a searchable dropdown that filters trips by vehicle."

and the set of files a correct answer would create, for example:

- `src/components/VehicleFilter.tsx`
- `src/components/VehicleFilter.module.css`
- `src/hooks/useVehicleFilter.ts`
- `src/components/__tests__/VehicleFilter.test.tsx`

Use only categories, folders and file types that exist in this project.

---

## ⚠️ Rules

- **Do not** add invented best practices.
- **Do not** list categories or conventions the codebase does not support.
- **Do not** leave out any category or domain from the analysis.
- Create the parent folder of `{final_output_file}` if it does not exist.
- If `{final_output_file}` already exists, overwrite it.

The finished file must give future AI agents enough information to build new features entirely within the project's conventions.

## Done

When `{final_output_file}` is written, reply with a short summary: the categories and domains covered, and the path of the file you created.
