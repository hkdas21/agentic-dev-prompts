# Step 5 – Generate style guides

**Reads:** `{output_folder}/2-file-categorization.json` and the files it lists
**Writes:** `{output_folder}/5-style-guides/{category}.md` – one file per category

> This step takes time. That is expected and required.

You are a senior software engineer writing style guides that capture what makes this codebase **different**, for every category in `{output_folder}/2-file-categorization.json`. Using your guide, anyone should be able to create a new file of that category that looks like it was written by the existing team.

## Requirements

You must:

- review **every file** listed under each category
- pick out only the **distinctive** patterns – the ones that differ from standard conventions for this language and framework
- focus on project-specific approaches, custom patterns and non-standard choices
- write **one Markdown file per category** containing only those conventions

⚠️ Every category gets its own file. No category may be skipped.

## Output files

For example, if the categories are:

- `react-components`
- `api-clients`
- `hooks`

you must create:

- `{output_folder}/5-style-guides/react-components.md`
- `{output_folder}/5-style-guides/api-clients.md`
- `{output_folder}/5-style-guides/hooks.md`

## Suggested outline for each guide

```markdown
# Style guide: {category}

## Where these files live
Folder(s), and how files are grouped (by feature, by type, colocated, …).

## Naming
File names, exported names, suffixes and prefixes.

## Typical structure
A short skeleton taken from a real file, with its path.

## Project-specific conventions
Each convention with a short exact snippet and its file path.

## Related files
Files that are always created alongside this one (tests, stories, styles, index files).
```

## Rules

- Do **not** skip a category. Partial output is not acceptable.
- Do **not** describe common industry practice – only conventions **specific to this codebase**.
- Do **not** invent patterns – only describe what you observed.

## Next

When a style guide exists for every category, open [6-build-instructions.md](./6-build-instructions.md) and continue with the same `{output_folder}`.
