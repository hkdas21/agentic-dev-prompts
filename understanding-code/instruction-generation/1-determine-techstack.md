# Step 1 – Determine the tech stack

**Reads:** the codebase
**Writes:** `{output_folder}/1-techstack.md`

Work out what kind of project this is. Describe both its technology and the problem it solves. Base every statement on evidence in the repository: package manifests, lock files, config files, imports, folder names and any README.

## 1. Technology

- Programming language(s), with versions if they are pinned
- The main framework
- Supporting frameworks and libraries (UI kit, data access, testing, build, linting, and so on)
- How state is managed
- Build, packaging and runtime tooling
- Any other notable technology or pattern

## 2. Problem domain

- What problem does the application solve?
  e.g. "fleet-tracking dashboard", "course enrolment portal", "internal invoicing REST API"
- What are its core business or technical concepts?
  e.g. "vehicles, trips and geofences", "learners, courses and seats", "invoices and payment terms"
- What do users actually do with it?
  e.g. "filter a live map", "enrol in a class", "call endpoints from other services"
- What are the main data types and structures?
  e.g. "GPS coordinates and trip records", "course catalogue entries", "invoice DTOs"

## 3. Boundaries

- Which features clearly belong in this application, judging by the existing code?
- Which kinds of features would clash with the current design?
- Do any specialised libraries or concepts limit what should be built here?

## Output

Create `{output_folder}/1-techstack.md` with three headed sections – **Technology**, **Problem domain** and **Boundaries** – and put all of your findings there. For each important claim, name the file that proves it (for example `package.json`, `tsconfig.json`, `src/store/index.ts`).

The domain and boundary sections matter. Later steps use them to judge whether a new feature fits the existing architecture or works against it.

## Next

Open [2-categorize-files.md](./2-categorize-files.md) and continue with the same `{output_folder}`.
