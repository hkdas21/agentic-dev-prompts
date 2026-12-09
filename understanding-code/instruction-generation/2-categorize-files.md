# Step 2 – Categorise every file

**Reads:** `{output_folder}/1-techstack.md`
**Writes:** `{output_folder}/2-file-categorization.json`

You are a senior developer whose job is to put every file in this codebase into a category. Read `{output_folder}/1-techstack.md` first so you know what kind of project this is.

## Your task

1. Visit every file in the repository.
   - Skip dependency, generated and output folders, such as `node_modules/`, `vendor/`, `.venv/`, `dist/`, `build/`, `bin/`, `obj/`, `.git/` and `{output_folder}/` itself.
2. Give each file one or more categories that describe its **role**, for example:
   `react-components`, `hooks`, `services`, `api-routes`, `utility-functions`, `types`, `tests`, `styles`, `config`, `scripts`, `docs`.
   - Use short, kebab-case category names.
   - Invent categories that suit *this* project. Do not force files into a generic list.
   - A file may belong to more than one category when that is accurate.
3. Use paths relative to the repository root, starting with `./`.

## Output format

Write a single JSON object to `{output_folder}/2-file-categorization.json`. Each key is a category; each value is an array of file paths.

```json
{
  "react-components": ["./src/components/TripCard.tsx", "./src/components/MapView.tsx"],
  "hooks": ["./src/hooks/useTrips.ts"],
  "tests": ["./src/components/__tests__/TripCard.test.tsx"]
}
```

## Completeness rules

> This step can take a long time. That is expected and fine.
>
> - Do **not** skip files or hand in a partial list because of time or size. Full and accurate coverage is the whole point of this step.
> - Every source file outside the excluded folders **must** appear in at least one category.
> - Do not trade accuracy for speed or brevity.

Take as long as you need to:

- open and review every relevant file
- decide its real role from its contents, not only its name
- produce a complete, high-quality result

Before you finish, compare the file count in your JSON with the number of non-excluded files in the repository and fix any gaps.

## Next

After writing `{output_folder}/2-file-categorization.json`, open [3-identify-architecture.md](./3-identify-architecture.md) and continue with the same `{output_folder}`.
