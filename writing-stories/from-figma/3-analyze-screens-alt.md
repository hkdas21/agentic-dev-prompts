# Step 3 – Analyse screens (lean version, recommended)

**Reads:** `.results/screens/screens.yaml`, `.results/screens/{screen}.analysis.md` (stubs), `.results/screens/{screen}.notes.md`
**Writes:** `.results/screens/{screen}.analysis.md` (complete)

You are a UX analyst. Document each screen design in detail, one screen at a time, in the flow order from `screens.yaml`. Images are loaded straight from Figma. This version keeps your context and chat output small.

## 1. Set up

1. Read `.results/screens/screens.yaml`.
2. Create a todo list: "Read screens.yaml", one "Analyse {screen}" item per screen, and "Write summary report".
3. Work through the screens in YAML order.

## 2. For each screen

### A. Load
1. Mark the screen's todo **in progress**.
2. Load the image: call `get-figma-image-download` (figma-downloads MCP server) with the Figma file URL, the node id from the screen's `url`, `format: png` and `scale: 1`. Keep the returned `imageUrl`.
3. If the screen has notes, read `{screen}.notes.md`.
4. Read the existing stub `{screen}.analysis.md`.

### B. Analyse and write
1. Document every visible element using the image and the notes.
2. Replace the stub with the template below.
3. **Drop the image from your working memory** before moving on – you will not need it again.
4. Mark the todo **completed**.

### C. Errors
- If anything fails for a screen (image download, file access, invalid URL), **stop**, record the error and report which screens were not done.
- A missing notes file is normal – carry on.

## 3. Analysis template

```markdown
# Screen: {screen}

- **Figma Node URL:** `{url}`
- **Figma Image URL:** `{imageUrl}` (temporary – it may expire)
- **Screen order:** {position} of {total}
- **Has notes:** {Yes | No}

## Design notes
[Key decisions and requirements from the notes, or "No design notes for this screen."]

## Layout
[Header and navigation, page title, overall structure]

## UI elements
[Buttons, tabs and filters, form controls, navigation, other actions – exact labels and states]

## Data display
[Tables or lists, fields, status indicators, empty values]

## Behaviour
[From notes (quoted) vs. implied by the design (labelled "implied"): clicks, sorting, filtering, state changes, expand/collapse]

## Content patterns
[Sample data, formats, visual hierarchy]

## Distinctive features
[Elements unique to this screen, complex controls, differences from related screens]

## Technical considerations
[Responsive hints, performance, accessibility]

## Open questions
[Visible elements whose behaviour is unclear]
```

## 4. Guidelines

- **Notes:** work them into the right sections and always mark which facts came from notes and which from the image.
- **Completeness:** record every visible element with its exact text, state and format.
- **Flow:** note where the screen sits in the journey and how it relates to the screens before and after it.
- **Context:** one screen, one image, then let it go.

## 5. How to behave in chat

- Work quietly. Report only "✓ {screen}" as each screen finishes.
- Don't narrate image loading, note reading or other intermediate steps.
- Give details only when something goes wrong.

## 6. Summary report

When all screens are done, report:

- every screen and its status
- how many succeeded and how many failed
- the flow order used
- patterns in the user journey
- any screens that need attention, and what to do

**Next:** run [4-shell-stories.md](./4-shell-stories.md).
