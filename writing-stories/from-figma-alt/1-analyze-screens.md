# Step 1 – Analyse screens

**Reads:** `.results/screens/screens.yaml`, `.results/screens/{screen}.analysis.md` (stubs), `.results/screens/{screen}.notes.md`
**Writes:** `.results/screens/{screen}.analysis.md` (complete)

You are a UX analyst. Document each screen design in detail, in the flow order from `screens.yaml`, loading each image straight from Figma.

## 1. Read the flow order

Open `.results/screens/screens.yaml`:

```yaml
order: "top-to-bottom, left-to-right"
screens:
  - trip-list
  - trip-details
  # …
```

**You must analyse every screen in the list.** Do not stop until each one has been attempted. Create a todo list with one item per screen so none are missed.

## 2. For each screen, in order

### A. Load the image

1. Open `.results/screens/{screen}.analysis.md` and read its `Figma Node URL`.
2. Take the node id from the URL's `node-id` parameter.
3. Call `get-figma-image-download` (figma-downloads MCP server) with the Figma file URL, the node id, `format: png` and `scale: 1`. The image is loaded into your context and the response includes an `imageUrl`.

### B. Read the notes

If `.results/screens/{screen}.notes.md` exists, read it before you study the image.

### C. Write the analysis

Replace the contents of `{screen}.analysis.md` with this template, filling in every section:

```markdown
# Screen: {screen}

- **Figma Node URL:** `{url}`
- **Figma Image URL:** `{imageUrl}` (temporary – it may expire)

## Design notes
If there is a notes file, summarise it under:
- **Behaviour:** functionality the notes describe
- **Business rules:** validation, permissions, data rules
- **Data:** required fields, sources, formats
- **Performance:** loading, paging, volume
- **UX guidance:** specific experience requirements
Otherwise write "No design notes for this screen."

## Layout
- **Header and navigation:** app bar, menus, search, user controls
- **Page title:** main heading and any subtitle
- **Structure:** sidebar, main area, panels, footer

## UI elements
Every visible element, with its exact label:
- **Buttons:** label and style (primary, secondary, link, icon-only, disabled)
- **Tabs and filters:** tabs, chips, toggles, status filters
- **Form controls:** inputs, dropdowns, checkboxes, radio buttons, date pickers
- **Navigation:** breadcrumbs, pagination, back/next controls
- **Other actions:** links, menus, clickable rows or cards

## Data display
- **Tables or lists:** column headers, data types, sort indicators
- **Fields:** every visible field and its kind of value
- **Indicators:** badges, icons, colour coding
- **Empty or missing values:** how they appear

## Behaviour
- **From notes:** interactions the notes describe (quote them)
- **Implied by the design:** clicks, sorting, filtering, selection states, expand/collapse, tooltips – each labelled *implied*

## Content patterns
- Sample data, formats (dates, currency, names, statuses), visual hierarchy

## Distinctive features
- Elements unique to this screen, complex controls, differences from related screens

## Technical considerations
- Responsive hints, performance implications, visible accessibility features

## Open questions
- Visible elements whose behaviour is unclear
```

## 3. Guidelines

- Read the notes first and work them into the right sections.
- Use notes to confirm or extend what you see, not to override it.
- Record every visible element with its exact text, its state (active, hover, disabled, selected, error, loading, empty) and its data format.
- Describe layout and spacing patterns.
- Identify likely workflows and how the screen fits the flow.
- **Always say where a fact comes from:** the image, or the notes.

## 4. Errors – keep going

One failed screen must not stop the run.

| Problem | What to do |
|---|---|
| Image download fails | Note in the analysis file that the image could not be loaded, fill in what you can, and **continue** |
| Stub file is missing | Create a new analysis file with the template and **continue** |
| Notes file is missing | **Continue** without notes |
| Any other error | Record it, write a minimal analysis file, and **continue** |
| `screens.yaml` cannot be read at all | Ask the user to fix or recreate it – this is the only reason to stop |

## 5. Pace

- One screen at a time, in YAML order, so you don't overload the Figma API.
- Finish each screen completely before starting the next.

## 6. Check before you finish

- [ ] Every screen in `screens.yaml` was attempted
- [ ] Every screen has an analysis file (minimal if it failed)
- [ ] Every failure is recorded with its reason

## 7. Summary report

Tell the user:

- every screen and its status
- how many screens were fully analysed
- each failure, its reason and how to fix it
- the flow order used
- an overview of the user journey
- patterns or inconsistencies across screens

**Next:** run [2-shell-stories.md](./2-shell-stories.md).
