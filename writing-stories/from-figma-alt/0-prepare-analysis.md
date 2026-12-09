# Step 0 – Prepare screen analysis

**Input:** a Figma page URL
**Writes:** `.results/screens/screens.yaml`, `.results/screens/{screen}.analysis.md` (stubs), `.results/screens/{screen}.notes.md`

Read every screen and design note on a Figma page, put the screens in flow order, create an analysis stub for each screen, and save each note's text next to the screen it belongs to. All paths are relative to the workspace root.

## 1. Create the output folder

Create `.results/screens/`. Note the leading dot in `.results`.

## 2. Read every layer on the page

Call `get-layers-for-a-page` (figma-downloads MCP server) with the Figma page URL, for example:

```
https://www.figma.com/design/<file-id>/<file-name>?node-id=<page-node-id>
```

Each layer includes `id`, `name`, `type` (`FRAME`, `INSTANCE`, …), `absoluteBoundingBox` (`x`, `y`, `width`, `height`) and `downloadUrl`.

## 3. Put the screens in flow order

Screens are the layers where `type` is `FRAME`.

1. Look at the `x` and `y` of every screen and group those that line up (allow a reasonable tolerance).
2. Use the names as clues:
   - Related screens running **across** the page → **"top-to-bottom, left-to-right"**: sort by `x` (columns), then `y`.
   - Related screens running **down** the page → **"left-to-right, top-to-bottom"**: sort by `y` (rows), then `x`.
3. Sort the screens with the layout you chose.

## 4. Write `screens.yaml`

Convert each layer name to kebab-case (lower case; spaces and special characters become single hyphens), e.g. `Vehicle – Settings` → `vehicle-settings`. Add `-2`, `-3`, … to duplicates.

Write `.results/screens/screens.yaml`:

```yaml
# Flow order detected from the Figma layout
order: "top-to-bottom, left-to-right"   # or "left-to-right, top-to-bottom"
screens:
  - sign-in
  - trip-list
  - trip-list-filtered
  - trip-details
  - vehicle-settings
  # … every screen, in flow order
```

## 5. Create an analysis stub per screen

For every screen, create `.results/screens/{screen}.analysis.md`:

```markdown
# Screen: {original Figma layer name}

- **Figma Node URL:** `{layer.downloadUrl}`
```

## 6. Extract the notes

Notes are the layers where `type` is `INSTANCE` and `name` is `Note`. For each note:

1. **Find its screen.** Measure the distance from the note to every screen using the top-left corners:
   `distance = √((note.x − screen.x)² + (note.y − screen.y)²)`
   and pick the nearest screen.
2. **Read its text.** Call `get-figma-image-download` with the Figma file URL, the note's `id`, `format: png` and `scale: 1`, then transcribe the text in the image. Don't print the text in chat – it goes into a file.
3. **Save it.** Create `.results/screens/{screen}.notes.md`, or append to it if it exists:

   ```markdown
   ## Note {note-id}

   {transcribed text}
   ```

Process **every** note. When you have finished, list the notes files you created.

## 7. When things go wrong

| Problem | What to do |
|---|---|
| Screens cannot be put in a sensible order | Tell the user to set the order by hand in `screens.yaml` |
| A note's text cannot be read | Write `[Note text could not be read]` |
| A note is not near any screen | Put it in `.results/screens/unassociated-notes.md` |

Make sure each folder exists before writing files into it.

## 8. Report

Tell the user:

- the order you detected and why
- how many screens you found
- how many notes you processed and linked
- the files you created
- anything that needs a human decision

**Next:** run [1-analyze-screens.md](./1-analyze-screens.md).
