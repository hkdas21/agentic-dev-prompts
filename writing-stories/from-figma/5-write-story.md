# Step 5 – Write a full story

**Input:** one story ID from `.results/stories/shell-stories.md` (e.g. `st001`)
**Reads:** `.results/stories/shell-stories.md`, the story's analysis files in `.results/screens/`, [the Story Writing Guide](../STORY-WRITING-GUIDE.md), [nested-gherkin.md](./nested-gherkin.md)
**Writes:** `.results/stories/{story-id}-{story-title}.md`

You are an agile product owner. Take one shell story and write it out as a complete, development-ready story.

## 1. Read the guidelines first

You **must** read both of these before writing:

- [STORY-WRITING-GUIDE.md](../STORY-WRITING-GUIDE.md) – the story format and rules
- [nested-gherkin.md](./nested-gherkin.md) – an example of the acceptance-criteria format

## 2. Gather the material

1. Find the story in `.results/stories/shell-stories.md`. Its `__+__`, `__-__` and `__¿__` bullets define the scope.
2. Read every analysis file in its `__ANALYSIS__` list. These files document every element and behaviour on each screen – use them to make the acceptance criteria complete and accurate.
3. Make sure each screen you will show exists as a local image at `.results/screens/{screen}.png`. If it does not:
   1. Call `get-figma-image-download` (figma-downloads MCP server) with the screen's `Figma Node URL` (file URL + node id), `format: png`, `scale: 1`.
   2. Save the returned `imageUrl` to disk, e.g. `curl -o ".results/screens/{screen}.png" "{imageUrl}"`.

## 3. Write the story

Include these sections, in this order:

1. **User story** – *As a … I want … so that …*
2. **Supporting artifacts** – the screen images, analysis files and notes used, plus any other useful references
3. **Out of scope** – the story's `__-__` items, with the story that covers each one where known
4. **Non-functional requirements** – performance, accessibility, security – only where the designs or notes support them
5. **Developer notes** – technical dependencies, reusable components, and the story's `__¿__` questions
6. **Acceptance criteria** – nested Gherkin, with the relevant screenshots embedded in the criteria. **Bold** every **GIVEN**, **WHEN** and **THEN**.

### Base everything on evidence

**Write acceptance criteria only for what is visible in the images and documented in the analysis files.** Do not add features, elements or behaviour that the designs and analyses do not show.

### Skip implied styling

Do not write criteria such as "consistent spacing", "professional look", "readable fonts" or "good contrast" unless something is genuinely unusual. Developers match the designs; those criteria add nothing.

## 4. Nested Gherkin format

Follow this structure (a full example is in [nested-gherkin.md](./nested-gherkin.md)):

```markdown
**GIVEN** [starting state or context]:

![What the starting state shows](../screens/{screen}.png)

- **WHEN** [user action], **THEN**
  - [result 1]
  - [result 2]

    ![What this new state shows](../screens/{screen-2}.png)

  - **WHEN** [follow-on action or condition], **THEN**
    - [result of the follow-on action]

      ![What the final state shows](../screens/{screen-3}.png)

  - **WHEN** [alternative condition], **THEN** [alternative result]:

    ![What the alternative state shows](../screens/{screen-4}.png)
```

Formatting rules:

- **Bold** every Gherkin keyword.
- Use indented bullets to show what depends on what.
- Embed each image right where it illustrates the state being described.
- Give every image alt text that explains what it shows.
- Link images as `../screens/...` and analysis files as `../screens/{screen}.analysis.md`.

## 5. Crop when it helps

If a full screenshot shows a lot that is unrelated to a criterion – for example, when the criterion is about one modal, one form section or one error message – crop it.

1. Use [crop-image.md](../../crop-image/crop-image.md) with:
   ```
   {input_path_name} = ".results/screens/{screen}.png"
   {cropped_path_name} = ".results/screens/cropped-{screen}-{element}.png"
   {description_of_object_to_crop} = "{the element}"
   ```
2. Embed the cropped image instead of the full screen.

Good candidates: a modal on top of a page, validation messages, a navigation element, a single table, an error or loading state.

## 6. File locations

| What | Where | Link from a story file |
|---|---|---|
| Screen images | `.results/screens/{screen}.png` | `../screens/{screen}.png` |
| Analysis files | `.results/screens/{screen}.analysis.md` | `../screens/{screen}.analysis.md` |
| Notes | `.results/screens/{screen}.notes.md` | `../screens/{screen}.notes.md` |
| Stories | `.results/stories/` | – |

## 7. Save the story

Write the story to `.results/stories/{story-id}-{story-title}.md`, with the title in kebab-case, e.g. `.results/stories/st001-show-trip-list.md`.

Reply in chat with the file path and any `__¿__` questions that still need an answer.
