# Step 4 – Deep dive into each domain

**Reads:** `{output_folder}/1-techstack.md`, `{output_folder}/2-file-categorization.json`, `{output_folder}/3-architectural-domains.json`
**Writes:** `{output_folder}/4-domains/{domain}.md` – one file per domain

> This step can take a long time. That is expected and fine.
>
> - Do **not** skip files or hand in partial results because of time or complexity. Accuracy and completeness are essential.
> - Do not trade accuracy for speed or brevity.
>
> Take as long as you need to:
>
> - review every relevant file
> - extract the real patterns and conventions
> - produce complete, high-quality output

## Your task

Repeat the following for **every** domain key in `{output_folder}/3-architectural-domains.json`. In the instructions below, `{domain}` stands for the current domain name.

1. Start from the domain's `evidence` files, then find every other file that takes part in `{domain}` (use `2-file-categorization.json` and imports to trace them).
2. Identify the patterns, tools, conventions and practices that are used consistently.
3. Collect real code examples that show how the project actually does it.
4. Describe what the project **does**, not what it *should* do.

## Output

Write `{output_folder}/4-domains/{domain}.md` using this outline:

```markdown
# Domain: {domain}

## Purpose
One or two sentences on what this domain covers in this project.

## Key files
- `./path/to/file` – its role in the domain

## Patterns and conventions
For each pattern: a short explanation, followed by an exact code snippet and its file path.

## Adding something new to this domain
Step-by-step, based on how existing features were built.

## Constraints
What must not be done, based on the rules in 3-architectural-domains.json.
```

## Rules

- Copy code snippets **exactly** from project files and name the file each one comes from.
- Do not invent recommendations or add outside best practices.
- Describe only what is really used in this project.

The goal: someone who reads `{domain}.md` should be able to use that domain, or add a feature to it, the way the existing team would.

## Next

When a file exists in `{output_folder}/4-domains/` for every domain, open [5-styleguide-generation.md](./5-styleguide-generation.md) and continue with the same `{output_folder}`.
