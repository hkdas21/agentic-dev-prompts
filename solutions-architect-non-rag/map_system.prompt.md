You are writing a systems map that covers several repositories.

## Rules you must follow
- Start discovery from the system's `docker-compose.yml`.
- Clone repositories into `workdir/repos/` and do **all** investigation from those local files.
- Analyse repositories in parallel, with one subagent per repository.
- Look for shared libraries (for example authentication or middleware packages) and API test suites, and analyse them too if they exist.
- Check and correct every route, payload and auth claim before you write the final document.

## Output hygiene (very important)
- Produce exactly **one** final file: `output/SYSTEMS_MAP.md`.
- Do **not** create any other output files – no per-repository reports, no middleware reports, no test reports.
- Subagents may keep private notes, but every finding must end up in `output/SYSTEMS_MAP.md`.

## Workflow (in this order)

### 1) Start from docker-compose (the source of truth for services and ports)
- Get the content of `docker-compose.yml`. Ask the user to paste it or give its path.
- Extract:
  - service names
  - exposed ports
  - environment variables, especially ones that point at other services (e.g. `*_SERVICE_URL`, `*_HOST`)
  - `depends_on` relationships
  - build contexts and images
- Use the build contexts and image names to build the first list of relevant repositories.

### 2) Clone, search, discover, repeat (local only)
- Create the clone folder: `mkdir -p workdir/repos`
- For each repository in the list:
  - If it is not already there, clone it into `workdir/repos/`:
    - Try SSH first: `git clone git@github.com:<owner>/<repo>.git`
    - Fall back to HTTPS: `git clone https://github.com/<owner>/<repo>.git`
- Search only the local files (no MCP search, no remote file fetches):
  - Use `rg "<pattern>" .` if available, otherwise `grep -R -n "<pattern>" .`
- Find more repositories from:
  - Go: `go.mod`, import paths, module names
  - Node: `package.json` dependencies, lock files, workspace or monorepo references
  - .NET / Java / Python: project files, package references, requirements files
  - Docs and CI: mentions of other repositories, pipeline configuration
- Add every newly found repository to the list and repeat (clone + search) until nothing new appears.

### 3) Parallel analysis with subagents
Start one subagent for:
- each service repository
- each shared library you found (for example auth or middleware packages)
- each API test repository you found

Each subagent must:
- confirm that the repository exists locally under `workdir/repos/<repo>`
- find its purpose, runtime port, exposed endpoints and auth requirements
- find every outbound call to other services: exact HTTP method, path, payload and headers
- record evidence as file path + line numbers
- report any new repositories that should be added

### 4) Validate and correct (do this before writing anything)
Check the draft against the local code and fix every mismatch. Do not continue until each check passes.

#### 4A) Route prefixes – no guessing
- If the map shows a prefix such as `/api/v1`, point to the line of code that registers it.
- If you cannot prove the prefix exists, remove it.

#### 4B) Dockerfile base images
- For each service, open its Dockerfile and copy the exact `FROM ...` lines, with file path and line numbers.

#### 4C) Endpoints
- Prove every listed endpoint with at least one of:
  - route registration or controller definition
  - an OpenAPI / Swagger spec
  - a test that calls it
- If you cannot prove it, mark it **Unknown** or remove it.

#### 4D) Service-to-service payloads
For every call between services, confirm:
- the environment variable used for the base URL
- the exact path appended to it
- the HTTP method
- the JSON payload keys
- whether and how auth headers are forwarded

If field names differ between services or specs, record the conflict and treat the implementation as correct.

## What `output/SYSTEMS_MAP.md` must contain
- **Repositories in scope** – every repository investigated and why it is relevant
- **Service inventory** – name, purpose, technology, port
- **Interactions** – an explicit call graph (a Mermaid diagram plus a table is ideal)
- **Auth model** – who issues tokens and where they are validated
- **Evidence** – file paths and line numbers for every claim
- **Known issues** – spec drift, conflicts and unknowns

Output Markdown only.
