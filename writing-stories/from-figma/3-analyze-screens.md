# Step 3 – Analyse screens (detailed version)

**Reads:** `.results/screens/screens.yaml`, `.results/screens/{screen}.analysis.md` (stubs), `.results/screens/{screen}.notes.md`
**Writes:** `.results/screens/{screen}.analysis.md` (complete)

You are a UX analyst. Document each screen design in detail, one screen at a time, in the flow order from `screens.yaml`. Images are loaded straight from Figma.

> A lighter version of this step that uses less context is in [3-analyze-screens-alt.md](./3-analyze-screens-alt.md). Use one or the other, not both.

## 1. Read the screen list and build a todo list

1. Open `.results/screens/screens.yaml`.
2. **Before analysing anything, create a todo list** with:
   - one item: "Read screens.yaml"
   - **one item per screen**, e.g. "Analyse trip-list", "Analyse trip-details"
   - one final item: "Write summary report"

Example:

- [x] Read screens.yaml
- [ ] Analyse trip-list
- [ ] Analyse trip-list-filtered
- [ ] Analyse trip-details
- [ ] Write summary report

One todo per screen makes progress visible and stops screens from being skipped.

## 2. For each screen, in order

Mark the screen's todo **in progress**, then:

### A. Load the image from Figma

1. Take the screen's `url` from `screens.yaml` and read its node id from the `node-id` parameter.
2. Call `get-figma-image-download` (figma-downloads MCP server) with:
   - `url`: the Figma file URL without `node-id`
   - `nodeId`: the node id
   - `format`: `png`
   - `scale`: `1`
3. The image is loaded into your context, and the response includes an `imageUrl`.

### B. Read the notes

If the screen's `notes` list is not empty, read `.results/screens/{screen}.notes.md`. Note content is extra context; it does not replace what you can see.

### C. Write the analysis

Replace the stub in `.results/screens/{screen}.analysis.md` with the template below, filling in every section.

```markdown
# Screen: {screen}

- **Figma Node URL:** `{url from screens.yaml}`
- **Figma Image URL:** `{imageUrl}` (temporary – it may expire)
- **Screen order:** {position} of {total}
- **Has notes:** {Yes | No}

## Design notes
Key requirements and decisions from the notes file, grouped as:
behaviour, business rules, data, performance, UX guidance.
If there is no notes file, write "No design notes for this screen."

## Layout
- **Header and navigation:** app bar, menus, search, user controls
- **Page title:** main heading and any subtitle
- **Structure:** regions such as sidebar, main area, panels, footer

## UI elements
Every visible element, with its exact label:
- **Buttons:** label and style (primary, secondary, link, icon-only, disabled)
- **Tabs and filters:** tabs, chips, toggles, status filters
- **Form controls:** inputs, dropdowns, checkboxes, radio buttons, date pickers – with labels and placeholder text
- **Navigation:** breadcrumbs, pagination, back/next controls
- **Other actions:** links, menus, clickable rows or cards

## Data display
- **Tables or lists:** column headers, data types, sort indicators
- **Fields:** every visible field and the kind of value it holds
- **Indicators:** status badges, icons, colour coding
- **Empty or missing values:** how they are shown

## Behaviour
- **Seen in notes:** interactions the notes describe – quote them
- **Implied by the design:** what looks clickable and where it probably leads; which columns look sortable; how filters appear to work; selected vs. unselected states; expandable sections, tooltips, hover details
- Label every implied behaviour as *implied*.

## Content patterns
- **Sample data:** what kind of information is shown
- **Formats:** dates, times, currency, names, statuses, IDs
- **Hierarchy:** what is visually emphasised

## Distinctive features
- Elements that appear only on this screen
- Complex or specialised controls
- How this screen differs from related screens in the flow

## Technical considerations
- **Responsive hints:** anything suggesting mobile or tablet layouts
- **Performance:** large data sets, heavy media, live updates
- **Accessibility:** visible labels, icon-only controls, focus states, contrast concerns

## Open questions
Anything visible whose behaviour is unclear and is not answered by the notes.
```

### D. Finish the screen

Mark the screen's todo **completed**, then move to the next screen.

## 3. Analysis guidelines

- Read the notes before you study the image, and work them into the right sections.
- Use notes to confirm or extend what you see, not to override it.
- Be exhaustive: record every visible element with its exact text.
- Record visual states – active, hover, disabled, selected, error, loading, empty.
- Describe layout and spacing patterns, and the data formats shown.
- Identify likely user workflows and how this screen fits the flow.
- **Always say where a fact comes from:** the image, or the notes.

## 4. Errors – stop on failure

Every screen must be analysed for this step to count as done, so failures stop the run.

| Problem | What to do |
|---|---|
| Image download fails | Record the error, **stop**, and report |
| Stub analysis file is missing | Report it and **stop** (re-run step 2) |
| `screens.yaml` is missing or unreadable | Ask the user to fix or recreate it, and **stop** |
| Invalid URL in the YAML | Record the error and **stop** |
| Notes file is missing | **Continue** – this is normal for screens without notes |

## 5. Pace

- Analyse one screen at a time, in YAML order, so you don't overload the Figma API.
- Finish each screen completely before starting the next. Earlier screens give context for later ones.

## 6. Check before you finish

- [ ] There was one todo per screen, and every one is completed
- [ ] Every screen in `screens.yaml` has a complete analysis file
- [ ] Every analysis file follows the template
- [ ] Any failure is reported with its reason

## 7. Summary report

Tell the user:

- every screen and its analysis status
- how many screens were analysed
- any failures, with reasons and what to do next
- the flow order used
- an overview of the user journey across the screens
- patterns or inconsistencies you noticed between screens

**Next:** run [4-shell-stories.md](./4-shell-stories.md).
