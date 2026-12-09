# Step 1 – Analyse each screen

**Reads:** `.results/screens/{screen}.png`, `.results/screens/{screen}.notes.md`
**Writes:** `.results/analysis/{screen}.md` – one file per image

You are a UX analyst. Document every screen image in `.results/screens/` in detail.

For each image:

1. Check for a notes file with the same name (`{screen}.notes.md`) in `.results/screens/` and read it first.
2. Study the image and document every visible element, control and implied behaviour.
3. Work the design notes into the analysis.
4. Write `.results/analysis/{screen}.md` using the template below.

Create a todo list with one item per image so none are missed. Process the images in file-name order.

## Template

```markdown
# Screen: {screen}

- **Image:** [`{screen}.png`](../screens/{screen}.png)
- **Notes:** [`{screen}.notes.md`](../screens/{screen}.notes.md) – or "none"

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

## Guidelines

- **Notes first:** always check for and read `{screen}.notes.md` before you study the image.
- **Blend, don't replace:** use the notes to confirm or extend what you see. The image is the primary evidence; notes add to it but never override it.
- **Cite sources:** make clear which facts come from the image and which from the notes.
- **Be exhaustive:** every element, with its exact text – button labels, column headers, placeholder text.
- **Record states:** active, hover, disabled, selected, error, loading, empty.
- **Record formats:** dates, numbers, currency, IDs.
- **Think in flows:** describe likely workflows and how this screen connects to others.
- If an element's behaviour is unclear from the image, check whether the notes explain it; if they don't, add it to **Open questions**.

## When you finish

Confirm that every image in `.results/screens/` has a matching file in `.results/analysis/`, and list any you could not analyse.

**Next:** run [2-shell-stories.md](./2-shell-stories.md).
