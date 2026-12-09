# Spec Loop

Four short prompts for building a feature from a Markdown spec in small, reviewed loops. You stay in control: the agent asks questions, you answer inline, and nothing gets built until the spec is solid.

| Prompt | When to use it |
|---|---|
| [spec.prompt.md](./spec.prompt.md) | Turn rough notes and links into a detailed, step-by-step implementation plan |
| [spec-check.prompt.md](./spec-check.prompt.md) | Review the spec for gaps, contradictions and repetition, against the real codebase |
| [spec-answered-questions.prompt.md](./spec-answered-questions.prompt.md) | After you answer the agent's questions, fold your answers into the spec |
| [spec-implement.prompt.md](./spec-implement.prompt.md) | Build the spec one step at a time, pausing for your review |

## Typical flow

```mermaid
flowchart LR
    A[spec.prompt.md] --> B[You answer the numbered questions]
    B --> C[spec-answered-questions.prompt.md]
    C --> D{More questions?}
    D -- yes --> B
    D -- no --> E[spec-check.prompt.md]
    E --> F{Issues found?}
    F -- yes --> B
    F -- no --> G[spec-implement.prompt.md]
```

## How to use

1. Create a Markdown file for the feature (for example `specs/vehicle-filter.md`) and paste in your notes, Jira links and Figma links.
2. Open that file in VS Code so it is the selected file, then run `spec.prompt.md` in Copilot Chat.
3. Answer the numbered questions directly under each question in the file.
4. Run `spec-answered-questions.prompt.md`. Repeat steps 3–4 until there are no open questions.
5. Run `spec-check.prompt.md` for a final review.
6. Run `spec-implement.prompt.md` and review each step as it lands.

> Tip: in VS Code you can store these files in `.github/prompts/` and run them with `/spec`, `/spec-check` and so on.
