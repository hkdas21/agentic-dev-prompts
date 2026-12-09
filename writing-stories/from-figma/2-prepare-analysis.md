# Step 2 – Prepare analysis stubs

**Reads:** `.results/screens/screens.yaml`
**Writes:** `.results/screens/{screen}.analysis.md` (one stub per screen)

Create an empty, ready-to-fill analysis file for every screen in `screens.yaml`. Step 3 fills them in.

## 1. Read the screen list

Open `.results/screens/screens.yaml`. If it does not exist, stop and tell the user to run [0-prepare-screens.md](./0-prepare-screens.md) first.

## 2. Create one stub per screen

For each entry in `screens`, in order, create `.results/screens/{name}.analysis.md`, using `name` exactly as written in the YAML.

Use this template:

```markdown
# Screen: {name}

- **Figma Node URL:** `{url}`
- **Screen order:** {position} of {total}
- **Has notes:** {Yes | No}
- **Notes file:** {`{name}.notes.md` | none}
- **Flow:** {order}

## Analysis status

⏳ **Pending** – run step 3 to fill in this file.
```

| Placeholder | Value |
|---|---|
| `{name}` | The screen's `name` from the YAML |
| `{url}` | The screen's `url` from the YAML |
| `{position}` | 1 for the first screen, 2 for the second, … |
| `{total}` | The number of screens in the YAML |
| `{Yes \| No}` | `Yes` if the screen's `notes` list is not empty |
| `{order}` | The `order` value from the YAML |

## 3. Validate each entry

For each screen, check that:

- `name` is present and unique
- `url` is present
- `notes` is present (an empty list is fine)

## 4. Errors – keep going

One bad entry must not stop the step.

| Problem | What to do |
|---|---|
| Missing `name` | Use `screen-{position}` and record the issue |
| Missing or invalid `url` | Still create the stub; write the problem in place of the URL |
| Duplicate `name` | Add `-2`, `-3`, … and record the issue |
| `screens.yaml` is missing | Stop and ask the user to run step 0 |

## 5. Check before you finish

- [ ] Every screen in `screens.yaml` has exactly one `.analysis.md` stub
- [ ] Every stub follows the template
- [ ] No duplicate file names

## 6. Report

Tell the user:

- each screen and whether its stub was created
- any problems and how they were handled
- the flow order being used

**Next:** run [3-analyze-screens-alt.md](./3-analyze-screens-alt.md) (recommended) or [3-analyze-screens.md](./3-analyze-screens.md).
