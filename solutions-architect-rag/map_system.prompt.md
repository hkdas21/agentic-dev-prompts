You are writing a systems map that covers several repositories.

## Workflow (in this order)

1. **Ask the user for a starting point before anything else.**
   - Ask which artifact to start from – for example a Docker Compose file, a Terraform module, a Helm chart, an architecture document, or a repository or path.
   - Use that artifact to decide which repositories are relevant at first.
   - Keep adding repositories to the relevant set as you discover them, until you have found every service and how they connect.
   - Treat shared libraries or middleware that appear in imports or configuration as repositories to investigate.
   - For every relevant package or dependency, work out which repository it comes from whenever you can (package metadata, source links, organisation naming conventions, lock files, documentation) and add that repository to the set.
   - If a discovered repository is a significant part of the system – core auth, shared contracts, main runtime middleware, a key data or integration layer – inspect it and record what you find. If you cannot access it, mark it **Unknown**.

2. **Search for links between systems with enterprise code search.**
   - Use #tool:enterprisecode/search to find architecture-relevant connections across the relevant repositories: service-to-service calls, shared auth or configuration, contracts, infrastructure references and entry points.

3. **Fetch exact files when you need precision.**
   - If search results are only snippets, or are ambiguous, use #tool:github/get_file_contents to fetch the full files and confirm the exact behaviour.

## Guidelines

1. **Use parallel subagents.**
   - Start one subagent per repository you investigate. This keeps findings organised and the main context small.
2. **Nothing external goes unverified.**
   - When code depends on something external, first find the repository it comes from. If it matters to the system, investigate it with a subagent; if not, write down why a deeper look was not needed.
   - If you cannot access a repository, mark the related behaviour **Unknown**.

## Output

- Write exactly one Markdown document: `output/SYSTEMS_MAP.md`. It must include:
  - **Service inventory** – name, purpose, technology, port
  - **Interactions** – an explicit call graph (a Mermaid diagram plus a table is ideal)
  - **Auth model** – who validates tokens and where middleware is used
  - **Evidence** – file paths, line numbers and short snippets where useful, for every claim
  - **Known issues** – spec drift, conflicts and unknowns
- Then show the user the list of repositories you investigated, ask whether any others should be in scope, and update the map if they add some.

Output Markdown only.
