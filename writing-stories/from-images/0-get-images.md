# Step 0 – Get images from Figma

**Input:** a Figma page URL
**Writes:** `{screens}/{screen}.png`, `{screens}/{screen}.notes.md`

Download every screen on a Figma page as a PNG, and save the text of every design note next to the screen it belongs to.

## Parameter

| Parameter | Meaning | Default |
|---|---|---|
| `{screens}` | Folder for the images and notes | `.results/screens` |

Use the default unless the user gives another folder.

## 1. Read every layer on the page

Call `get-layers-for-a-page` (figma-downloads MCP server) with the Figma page URL, for example:

```
https://www.figma.com/design/<file-id>/<file-name>?node-id=<page-node-id>
```

Each layer includes `id`, `name`, `type` (`FRAME`, `INSTANCE`, …), `absoluteBoundingBox` (`x`, `y`, `width`, `height`) and `downloadUrl`.

## 2. Create the folder

Create `{screens}`. Note images are read straight from the Figma response and are not saved.

## 3. Download the screens

Screens are the layers where `type` is `FRAME`.

Getting an image is a two-part job:

1. **Ask Figma for it.** Call `get-figma-image-download` with:
   - `url`: the Figma file URL
   - `nodeId`: the layer's `id` (e.g. `12:301`)
   - `format`: `png`
   - `scale`: `1`

   The response contains an `imageUrl` – a temporary link to the rendered PNG.
2. **Save it.** Download the `imageUrl` with `curl`. Name the file after the layer, in kebab-case: lower case, spaces and special characters become single hyphens, plus `.png`.
   Example: `Vehicle – Settings` → `vehicle-settings.png`
   ```bash
   curl -o "{screens}/vehicle-settings.png" "{imageUrl}"
   ```
   In Windows PowerShell, call `curl.exe` so you get real curl rather than the `curl` alias.

### Work in batches

Downloading one image at a time is slow. Instead, repeat this until every screen is saved:

1. Call `get-figma-image-download` for **up to five** screens in parallel.
2. Take the `imageUrl` from each response.
3. Save them with parallel `curl` commands:
   ```bash
   curl -o "{screens}/trip-list.png" "{imageUrl1}" &
   curl -o "{screens}/trip-details.png" "{imageUrl2}" &
   curl -o "{screens}/vehicle-settings.png" "{imageUrl3}" &
   wait
   ```

If two layers produce the same file name, add `-2`, `-3`, … to the later ones.

## 4. Extract the notes

Notes are the layers where `type` is `INSTANCE` and `name` is `Note`. For each note:

1. **Read its text.** Call `get-figma-image-download` for the note and transcribe the text in the returned image.
2. **Find its screen.** Measure the distance from the note to every screen using the top-left corners:
   `distance = √((note.x − screen.x)² + (note.y − screen.y)²)`
   and pick the nearest screen.
3. **Save it.** Create `{screens}/{screen}.notes.md`, or append to it if it exists:

   ```markdown
   ## Note {note-id}

   {transcribed text}
   ```

## 5. Errors – keep going

| Problem | What to do |
|---|---|
| An image download fails | Record it and continue with the rest |
| A note's text cannot be read | Write `[Note text could not be read]` |
| A folder is missing | Create it before writing |

## 6. Report

Tell the user:

- how many screens were downloaded
- how many notes were saved
- the files you created
- any errors

**Next:** run [1-analyze-individual-screens.md](./1-analyze-individual-screens.md).
