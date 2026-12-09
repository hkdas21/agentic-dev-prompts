# Screenshots to User Stories

A prompt chain that turns a set of screen images into development-ready user stories. It works from local PNG files, so the designs can come from Figma, another design tool, or plain screenshots of an existing app.

Working directly in Figma? The [6-step](../from-figma/README.md) and [4-step](../from-figma-alt/README.md) Figma chains read designs straight from Figma instead.

## The steps

| # | Prompt | What it does | Writes |
|---|---|---|---|
| 0 | [0-get-images.md](./0-get-images.md) *(optional)* | Downloads every frame on a Figma page as a PNG and extracts design notes | `.results/screens/{screen}.png`, `.results/screens/{screen}.notes.md` |
| 1 | [1-analyze-individual-screens.md](./1-analyze-individual-screens.md) | Documents every element and behaviour on each image | `.results/analysis/{screen}.md` |
| 2 | [2-shell-stories.md](./2-shell-stories.md) | Splits the work into small, prioritised shell stories | `.results/stories/shell-stories.md` |
| 3 | [3-write-story.md](./3-write-story.md) | Writes one shell story as a full story | `.results/stories/{story-id}-{story-title}.md` |

Every story follows the shared [Story Writing Guide](../STORY-WRITING-GUIDE.md).

## Prerequisites

- **VS Code with GitHub Copilot** in agent mode (or another agent that can view images and write files)
- **Screen images**, either:
  - downloaded from Figma with step 0 – needs a Figma downloads MCP server with `get-layers-for-a-page` and `get-figma-image-download`, plus `curl` – **or**
  - copied by hand into `.results/screens/` (skip step 0)

## How to use

### Step 0 – Get the images (optional)
```
Run 0-get-images.md for https://www.figma.com/design/<file-id>/<file-name>?node-id=<page-node-id>
```

**Not using Figma?** Create `.results/screens/` and copy your PNGs into it. Give them short kebab-case names in flow order if you can (e.g. `01-sign-in.png`, `02-trip-list.png`). Add a `{screen}.notes.md` next to any image you have extra requirements for.

### Step 1 – Analyse screens
```
Run 1-analyze-individual-screens.md
```

### Step 2 – Create shell stories
```
Run 2-shell-stories.md
```

### Step 3 – Write full stories
Run once per shell story:
```
Run 3-write-story.md for st001
```

## Output

```
.results/
├── screens/
│   ├── {screen}.png
│   └── {screen}.notes.md        # optional
├── analysis/
│   └── {screen}.md
└── stories/
    ├── shell-stories.md
    └── {story-id}-{story-title}.md
```
