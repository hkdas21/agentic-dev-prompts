# Copilot Instructions Generator – all-in-one

This is the whole six-step chain in a single prompt. Use it when your agent works better with one file. It writes the same outputs as the step-by-step prompts.

Parameters (set these before you start):

```
{output_folder} = .results
{final_output_file} = .github/copilot-instructions.md
```

Run the six parts below in order. Do not start a part until the previous part's output file exists.

> Every part can take a long time. That is expected and fine.
> Do **not** skip files or hand in partial results because of time, size or complexity.
> Accuracy and completeness matter more than speed or brevity.

---

## Part 1 – Determine the tech stack

**Writes:** `{output_folder}/1-techstack.md`

Work out what kind of project this is, using evidence from manifests, config files, imports, folder names and any README. Write three sections:

**Technology**
- Programming language(s), with versions if pinned
- Main framework, plus supporting frameworks and libraries
- How state is managed
- Build, packaging and runtime tooling
- Other notable technology or patterns

**Problem domain**
- The problem the application solves (e.g. "fleet-tracking dashboard", "course enrolment portal")
- Its core business or technical concepts
- What users actually do with it
- Its main data types and structures

**Boundaries**
- Features that clearly belong here, judging by existing code
- Kinds of features that would clash with the current design
- Specialised libraries or concepts that limit what should be built

Name the file that proves each important claim. Later parts use the domain and boundary sections to judge whether a new feature fits.

---

## Part 2 – Categorise every file

**Reads:** `{output_folder}/1-techstack.md`
**Writes:** `{output_folder}/2-file-categorization.json`

As a senior developer, visit every file in the repository. Skip dependency, generated and output folders (`node_modules/`, `vendor/`, `.venv/`, `dist/`, `build/`, `bin/`, `obj/`, `.git/`, `{output_folder}/`).

Give each file one or more kebab-case categories that describe its role (e.g. `react-components`, `hooks`, `services`, `api-routes`, `utility-functions`, `types`, `tests`, `styles`, `config`). Choose categories that suit this project. Use paths relative to the repository root, starting with `./`.

```json
{
  "react-components": ["./src/components/TripCard.tsx"],
  "hooks": ["./src/hooks/useTrips.ts"]
}
```

Every non-excluded source file must appear in at least one category. Check your file count against the repository before you continue.

---

## Part 3 – Identify the architecture

**Reads:** `{output_folder}/1-techstack.md`, `{output_folder}/2-file-categorization.json`
**Writes:** `{output_folder}/3-architectural-domains.json`

Decide which architectural domains exist, using folder structure, naming, framework conventions, imports, configuration and markers such as `components/`, `routes/`, `handlers/`, `services/`, `store/`, `cli/`.

For each domain, record:
- **required_patterns** – services, hooks, helpers or patterns used consistently enough to act as rules
- **architectural_constraints** – what kind of implementation is expected, and what would break the design
- **evidence** – the files that prove it

Example domains (include only those with real evidence, and add others that matter here): `ui`, `routing`, `design-system`, `state-management`, `data-layer`, `auth`, `testing`, `build-and-deploy`.

```json
{
  "data-layer": {
    "required_patterns": { "http-client": "All HTTP calls use ./src/lib/httpClient.ts" },
    "architectural_constraints": { "http-client": "Components never call fetch directly" },
    "evidence": ["./src/lib/httpClient.ts"]
  }
}
```

---

## Part 4 – Deep dive into each domain

**Reads:** Parts 1–3
**Writes:** `{output_folder}/4-domains/{domain}.md` – one file per domain

For every domain in `3-architectural-domains.json`:

1. Start from its `evidence` files and trace every other file that takes part.
2. Identify the consistent patterns, tools, conventions and practices.
3. Copy real code examples **exactly**, with their file paths.
4. Describe what the project does – not what it should do. Add no outside best practices.

Use this outline: **Purpose**, **Key files**, **Patterns and conventions** (with snippets), **Adding something new to this domain**, **Constraints**.

---

## Part 5 – Generate style guides

**Reads:** `{output_folder}/2-file-categorization.json` and the files it lists
**Writes:** `{output_folder}/5-style-guides/{category}.md` – one file per category

As a senior software engineer, review every file in each category and record only the **distinctive** conventions – the ones that differ from standard practice for this language and framework. Anyone should be able to create a new file of that category that matches the existing ones.

Use this outline: **Where these files live**, **Naming**, **Typical structure**, **Project-specific conventions** (with snippets), **Related files**.

Every category gets its own file. Do not describe common practice. Do not invent patterns.

---

## Part 6 – Build the instructions file

**Reads:** everything in `{output_folder}/`
**Writes:** `{final_output_file}`

As a senior AI engineer, combine the earlier outputs into one instructions file that any AI assistant can use to build consistent features. It must contain:

1. **Overview** – the file's purpose, that it is based only on observed patterns, and a short project snapshot (stack, what the app does, what is out of scope).
2. **File category reference** – for every category: what it is, one or two example files, and its key conventions from the style guide.
3. **Feature scaffold guide** – how to decide which file categories a feature needs, where files go, naming and structure rules, and worked examples (new component, new hook or service, new API integration – adjusted to this project).
4. **Integration rules** – the required patterns and constraints from Parts 3 and 4 as a clear list.
5. **Example prompt** – a sample request (e.g. "Add a searchable dropdown that filters trips by vehicle") and the exact set of files a correct answer would create, using only categories and file types that exist here.

Rules:
- No invented best practices.
- No categories or conventions the codebase does not support.
- No category or domain from the analysis left out.
- Create the parent folder of `{final_output_file}` if needed, and overwrite the file if it already exists.

When finished, reply with a short summary of the categories and domains covered and the path of the file you created.
