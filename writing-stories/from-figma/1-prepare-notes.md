# Step 1 – Prepare notes

**Reads:** `.results/screens/screens.yaml`
**Writes:** `.results/screens/{screen}.notes.md` and, if needed, `.results/screens/unassociated-notes.md`

Read the text inside every Figma design note listed in `screens.yaml`, and save it in one notes file per screen.

## 1. Read the screen list

Open `.results/screens/screens.yaml`. If it does not exist, stop and tell the user to run [0-prepare-screens.md](./0-prepare-screens.md) first.

Its shape is:

```yaml
order: "top-to-bottom, left-to-right"
screens:
  - name: "trip-list"
    url: "https://www.figma.com/design/..."
    notes:
      - "https://www.figma.com/design/..."
  - name: "trip-details"
    url: "https://www.figma.com/design/..."
    notes: []
unassociated_notes:
  - "https://www.figma.com/design/..."
```

## 2. Process each screen that has notes

Skip screens whose `notes` list is empty. For every other screen:

### A. Use the name from the YAML

`name` is already file-safe. Use it as is: `trip-list` → `trip-list.notes.md`.

### B. Read each note

For each note URL:

1. Take the node id from the URL's `node-id` parameter (e.g. `12-410`).
2. Call `get-figma-image-download` (figma-downloads MCP server) with:
   - `url`: the Figma file URL without the `node-id` parameter
   - `nodeId`: the node id
   - `format`: `png`
   - `scale`: `1`
3. Look at the returned image and transcribe all of its text, keeping lists and line breaks.
4. If you cannot read it, write `[Note text could not be read from the image]`.

### C. Write the notes file

Create `.results/screens/{screen}.notes.md`, or add to it if it exists:

```markdown
# Notes for {screen}

## Note {node-id}

**Source:** {note URL}

{transcribed text}

## Note {next-node-id}

**Source:** {note URL}

{transcribed text}
```

## 3. Process unassociated notes

If `unassociated_notes` is not empty, read each note the same way and write `.results/screens/unassociated-notes.md`:

```markdown
# Unassociated notes

These notes could not be linked to a specific screen.

## Note {node-id}

**Source:** {note URL}

{transcribed text}
```

## 4. Errors – keep going

One failed note must not stop the step.

| Problem | What to do |
|---|---|
| Image download fails | Record the error in the notes file in place of the text and move on |
| Text cannot be read | Use the placeholder text above and move on |
| URL is invalid | Record the error in the notes file and move on |
| `screens.yaml` is missing | Stop and ask the user to run step 0 |

## 5. Pace

- Process notes one at a time so you don't overload the Figma API.
- Finish one screen's notes before starting the next.
- If you are rate-limited, wait and retry.

## 6. Check before you finish

- [ ] Every screen with notes has a `{screen}.notes.md` file
- [ ] Every note URL was processed, successfully or with a recorded error
- [ ] `unassociated-notes.md` exists if there were unassociated notes
- [ ] All files are valid Markdown

## 7. Report

Tell the user:

- each screen processed and its notes file
- how many notes were read successfully
- every note that failed, and why
- what the user needs to do about any failures

**Next:** run [2-prepare-analysis.md](./2-prepare-analysis.md).
