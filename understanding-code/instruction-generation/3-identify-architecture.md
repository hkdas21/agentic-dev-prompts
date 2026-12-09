# Step 3 – Identify the architecture

**Reads:** `{output_folder}/1-techstack.md`, `{output_folder}/2-file-categorization.json`
**Writes:** `{output_folder}/3-architectural-domains.json`

You are analysing this codebase to understand its structure and its main concerns. The tech stack is described in `{output_folder}/1-techstack.md`, and every file is categorised in `{output_folder}/2-file-categorization.json`. Read both before you start.

> This step can take a long time. That is expected and fine.
>
> - Do **not** skip files or hand in partial results because of time or complexity. Accuracy and completeness are essential.
> - Every file listed in `{output_folder}/2-file-categorization.json` that relates to a domain **must** be considered.
> - Do not trade accuracy for speed or brevity.

## Your task

Decide which **architectural domains** exist in this project. Look at:

- folder structure and file naming
- framework conventions
- imports and how modules use each other
- configuration files
- common architectural markers such as `components/`, `routes/`, `handlers/`, `services/`, `store/`, `cli/`, `migrations/`

### Required patterns vs. constraints

For each domain you find, work out two things:

- **Required patterns** – which services, hooks, base classes, helpers or patterns are used *consistently* and therefore act as rules?
  e.g. "every HTTP call goes through `src/lib/httpClient.ts`"
- **Architectural constraints** – what kind of implementation is clearly expected, and what would break the design?
  e.g. "components never call `fetch` directly; they use a hook from `src/hooks/`"

### Example domains

Only include domains you have real evidence for. You may also add domains that are not in this list if they matter in this project.

- `ui` – components, templates, rendering
- `routing` – page or API routing (Next.js routes, Express routers, controllers)
- `design-system` – shared styling, theme or design tokens
- `state-management` – global or shared state (Redux, Zustand, Context, signals, …)
- `data-layer` – persistence and data fetching (ORMs, REST or GraphQL clients, repositories)
- `auth` – authentication and authorisation
- `testing` – test setup, fixtures, mocks and helpers
- `build-and-deploy` – build pipelines, containers, infrastructure as code

## Output format

Write a JSON object to `{output_folder}/3-architectural-domains.json`. Use one key per domain:

```json
{
  "data-layer": {
    "required_patterns": {
      "http-client": "All HTTP calls use the shared client in ./src/lib/httpClient.ts",
      "query-hooks": "Server data is read through React Query hooks in ./src/hooks/"
    },
    "architectural_constraints": {
      "http-client": "Do not call fetch or axios directly from components",
      "query-hooks": "Query keys are built with ./src/lib/queryKeys.ts"
    },
    "evidence": ["./src/lib/httpClient.ts", "./src/hooks/useTrips.ts"]
  }
}
```

- `required_patterns` and `architectural_constraints` are required for every domain.
- `evidence` lists the files that prove the rules. Step 4 starts from these files.

These rules make sure future changes follow the patterns that already exist instead of introducing new, inconsistent ones.

## Next

After writing `{output_folder}/3-architectural-domains.json`, open [4-domain-deep-dive.md](./4-domain-deep-dive.md) and continue with the same `{output_folder}`.
