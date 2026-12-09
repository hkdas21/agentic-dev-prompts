# Copilot Instructions Generator

A six-step prompt chain that studies a codebase and writes a project-specific instructions file, for example `.github/copilot-instructions.md`.

The finished file tells AI tools such as GitHub Copilot how *this* project is built: its stack, its architecture, the rules it follows and the conventions for each kind of file. With that context, the agent writes code that fits in instead of code that merely works.

## What the chain does

The agent works through the steps below. Each step saves its findings, and later steps build on them.

| Step | Prompt | What it produces |
|---|---|---|
| 1 | [1-determine-techstack.md](./1-determine-techstack.md) | `{output_folder}/1-techstack.md` – languages, frameworks, problem domain and boundaries |
| 2 | [2-categorize-files.md](./2-categorize-files.md) | `{output_folder}/2-file-categorization.json` – every file grouped by its role |
| 3 | [3-identify-architecture.md](./3-identify-architecture.md) | `{output_folder}/3-architectural-domains.json` – architectural domains, required patterns and constraints |
| 4 | [4-domain-deep-dive.md](./4-domain-deep-dive.md) | `{output_folder}/4-domains/{domain}.md` – how each domain is implemented, with real code |
| 5 | [5-styleguide-generation.md](./5-styleguide-generation.md) | `{output_folder}/5-style-guides/{category}.md` – the distinctive conventions of each file category |
| 6 | [6-build-instructions.md](./6-build-instructions.md) | `{final_output_file}` – the combined instructions file |

Prefer a single prompt? [all-in-one.md](./all-in-one.md) contains the same six steps in one file and produces the same outputs.

## Usage

Paste the following into your agent (for example Copilot Chat in agent mode, opened on the repository you want to analyse). Change the two parameters at the top if you need to.

```
{output_folder} = .results
{final_output_file} = .github/copilot-instructions.md

You are generating {final_output_file} by running a multi-step prompt chain.

1. Open this repository on GitHub: https://github.com/hkdas21/agentic-dev-prompts
2. Go to the `understanding-code/instruction-generation` folder.
3. Read every prompt file in that folder first. Do NOT run any of them yet.
   - This shows you the full scope of the chain before you start.
4. Confirm that you understand the whole sequence and what each step produces.
5. Run the prompts in numerical order:
   - 1-determine-techstack.md
   - 2-categorize-files.md
   - 3-identify-architecture.md
   - 4-domain-deep-dive.md
   - 5-styleguide-generation.md
   - 6-build-instructions.md
6. Save each step's output inside `{output_folder}/`, using the exact file or
   folder name that the step asks for. Every name starts with its step number,
   e.g. step 1 writes `{output_folder}/1-techstack.md`.

Stop ONLY when:
   - every step in `instruction-generation` is complete, and
   - {final_output_file} has been written.
```

## What the agent needs to be able to do

- Read and write individual files and whole folders
- Search and read across the full codebase
- Recognise languages, frameworks and libraries
- Analyse structure, file organisation and implementation patterns
- Write structured Markdown and JSON

## Parameters

| Parameter | Meaning | Example |
|---|---|---|
| `{output_folder}` | Folder for the intermediate results of steps 1–5 | `.results` |
| `{final_output_file}` | Path of the instructions file created in step 6 | `.github/copilot-instructions.md` |

### Suggested values per tool

| Tool | `{output_folder}` | `{final_output_file}` |
|---|---|---|
| GitHub Copilot | `.results` | `.github/copilot-instructions.md` |
| Windsurf | `.windsurf` | `.windsurf/instructions.md` |

**Windsurf note:** Windsurf loads rule files from `.windsurf/rules/`, but its agent may not be allowed to write there. If so, let the chain write `.windsurf/instructions.md` and then move it into `.windsurf/rules/` yourself.

## Tips

- Run the chain on a clean branch so you can review the generated file as a normal diff.
- `.results/` is git-ignored in this repository. Add it to the analysed project's `.gitignore` too, unless you want to keep the intermediate analysis.
- Large codebases take time. The prompts deliberately tell the agent not to cut corners; let it finish.
- Re-run the chain after big architectural changes. Step 6 overwrites the existing instructions file.
