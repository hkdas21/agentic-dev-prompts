# Step 0 – Prepare screens

**Input:** a Figma page URL
**Writes:** `.results/screens/screens.yaml`

Read every screen and design note on a Figma page, work out the order a user would see the screens in, link each note to its screen, and save the result as a YAML file. All paths are relative to the workspace root.

## 1. Create the output folder

Create `.results/screens/`. Note the leading dot in `.results`.

## 2. Read every layer on the page

Call `get-layers-for-a-page` (figma-downloads MCP server) with the Figma page URL, for example:

```
https://www.figma.com/design/<file-id>/<file-name>?node-id=<page-node-id>
```

Each layer in the response includes:

| Field | Meaning |
|---|---|
| `id` | Unique id of the layer |
| `name` | Layer name as shown in Figma |
| `type` | Layer type, e.g. `FRAME` or `INSTANCE` |
| `absoluteBoundingBox` | Position and size: `x`, `y`, `width`, `height` |
| `downloadUrl` | Direct Figma URL for the layer |

## 3. Separate screens from notes

- **Screens:** layers where `type` is `FRAME`.
- **Notes:** layers where `type` is `INSTANCE` and `name` is `Note`.

## 4. Put the screens in flow order

Designers usually lay screens out either in rows or in columns. Work out which:

1. Look at the `x` and `y` of every screen.
2. Group screens whose `y` values are close (a row) or whose `x` values are close (a column). Allow a reasonable tolerance – screens are rarely aligned to the pixel.
3. Use the screen names as clues:
   - If screens with related names (e.g. `Trip list`, `Trip list – filtered`, `Trip list – empty`) run **across** the page, the layout is most likely **"top-to-bottom, left-to-right"** – sort by `x` first (columns), then by `y` within each column.
   - If related screens run **down** the page, the layout is most likely **"left-to-right, top-to-bottom"** – sort by `y` first (rows), then by `x` within each row.
4. Sort the screens using the layout you chose.

## 5. Link notes to screens

For each note:

1. Measure the distance from the note to every screen, using the top-left corner of each bounding box:
   `distance = √((note.x − screen.x)² + (note.y − screen.y)²)`
2. Assign the note to the nearest screen.
3. If the note is far from every screen and clearly belongs to none of them, put it in `unassociated_notes` instead.

## 6. Name the screens

Turn every Figma layer name into a file-safe name:

- lower case
- spaces and special characters become hyphens
- no repeated hyphens, and none at the start or end

| Figma name | File-safe name |
|---|---|
| `Trip List` | `trip-list` |
| `Vehicle – Settings` | `vehicle-settings` |
| `Sign up (Step 2)` | `sign-up-step-2` |

If two screens end up with the same name, add `-2`, `-3`, … to the later ones.

## 7. Write `screens.yaml`

Write `.results/screens/screens.yaml` in this shape:

```yaml
# Flow order detected from the Figma layout
order: "top-to-bottom, left-to-right"   # or "left-to-right, top-to-bottom"
screens:
  - name: "trip-list"
    url: "https://www.figma.com/design/<file-id>/<file-name>?node-id=12-301"
    notes:
      - "https://www.figma.com/design/<file-id>/<file-name>?node-id=12-410"
      - "https://www.figma.com/design/<file-id>/<file-name>?node-id=12-411"
  - name: "trip-list-filtered"
    url: "https://www.figma.com/design/<file-id>/<file-name>?node-id=12-302"
    notes: []
  - name: "trip-details"
    url: "https://www.figma.com/design/<file-id>/<file-name>?node-id=12-303"
    notes:
      - "https://www.figma.com/design/<file-id>/<file-name>?node-id=12-412"
# Notes that could not be linked to a screen
unassociated_notes:
  - "https://www.figma.com/design/<file-id>/<file-name>?node-id=12-499"
```

| Key | Content |
|---|---|
| `order` | The layout you detected, as a string |
| `screens[].name` | File-safe screen name – later steps use it as the file name |
| `screens[].url` | The layer's exact `downloadUrl` – it must point to the frame, not the whole file |
| `screens[].notes` | `downloadUrl`s of the notes linked to this screen (`[]` if none) |
| `unassociated_notes` | Notes that belong to no screen (`[]` if none) |

## 8. When things go wrong

- **No sensible order:** keep the order returned by Figma and set `order: "figma-api-order"`.
- **A note is equally close to two screens:** assign it to the nearest one and add a YAML comment explaining the choice.
- **No notes at all:** use `notes: []` for every screen.

## 9. Report

When finished, tell the user:

- the order you detected and why
- how many screens you found
- how many notes you linked, and how many are unassociated
- the files you created
- anything that needs a human decision

**Next:** run [1-prepare-notes.md](./1-prepare-notes.md).
