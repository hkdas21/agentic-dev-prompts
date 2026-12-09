# Figma to User Stories (6 steps)

A prompt chain that turns a Figma page into development-ready user stories. The agent documents every screen, splits the functionality into small "shell stories", and then writes each one as a full story with nested Gherkin acceptance criteria and embedded screenshots.

Prefer fewer steps? See [from-figma-alt](../from-figma-alt/README.md) (4 steps). Already have PNG screenshots? See [from-images](../from-images/README.md).

## The steps

| # | Prompt | What it does | Writes |
|---|---|---|---|
| 0 | [0-prepare-screens.md](./0-prepare-screens.md) | Reads every frame and note on the Figma page and puts the screens in flow order | `.results/screens/screens.yaml` |
| 1 | [1-prepare-notes.md](./1-prepare-notes.md) | Reads the text of each design note | `.results/screens/{screen}.notes.md` |
| 2 | [2-prepare-analysis.md](./2-prepare-analysis.md) | Creates an empty analysis file per screen | `.results/screens/{screen}.analysis.md` (stubs) |
| 3 | [3-analyze-screens-alt.md](./3-analyze-screens-alt.md) *(recommended)* or [3-analyze-screens.md](./3-analyze-screens.md) | Documents every element and behaviour on each screen | `.results/screens/{screen}.analysis.md` (complete) |
| 4 | [4-shell-stories.md](./4-shell-stories.md) | Splits the work into small, prioritised shell stories | `.results/stories/shell-stories.md` |
| 5 | [5-write-story.md](./5-write-story.md) | Writes one shell story as a full story | `.results/stories/{story-id}-{story-title}.md` |

**Which step 3?** `3-analyze-screens-alt.md` is lighter on the agent's context window and keeps chat output short – use it by default. `3-analyze-screens.md` gives the agent a more detailed template and checklist; use it if the lean version misses detail.

Every story follows the shared [Story Writing Guide](../STORY-WRITING-GUIDE.md).

## Prerequisites

- **VS Code with GitHub Copilot** in agent mode
- **View access** to the Figma file
- **A Figma page URL** – every frame on that page will be analysed
- **A Figma downloads MCP server** that provides these tools:
  - `get-layers-for-a-page` – lists every layer on a page with its id, name, type, bounding box and URL
  - `get-figma-image-download` – renders a node as an image and returns an `imageUrl`

  The starter [`.vscode/mcp.json`](../../.vscode/mcp.json) expects it at `http://localhost:3005/mcp` under the name `figma-downloads`. If your server uses other tool names, update them in the prompts.

## How to use

Run the prompts one at a time, in order, in the workspace where you want `.results/` to be created.

### Step 0 – Prepare screens
```
Run 0-prepare-screens.md for https://www.figma.com/design/<file-id>/<file-name>?node-id=<page-node-id>
```
Creates `.results/screens/screens.yaml` – the screens in flow order, each with its notes.

### Step 1 – Prepare notes
```
Run 1-prepare-notes.md
```
Creates one `.results/screens/{screen}.notes.md` per screen that has notes (plus `unassociated-notes.md` if needed).

### Step 2 – Prepare analysis stubs
```
Run 2-prepare-analysis.md
```
Creates one stub `.results/screens/{screen}.analysis.md` per screen.

### Step 3 – Analyse screens
```
Run 3-analyze-screens-alt.md
```
Fills in every analysis file: UI elements, implied behaviour, technical considerations and design notes.

### Step 4 – Create shell stories
```
Run 4-shell-stories.md
```
Creates `.results/stories/shell-stories.md`: a prioritised list of small stories with dependencies, scope and open questions.

### Step 5 – Write full stories
Run once per shell story:
```
Run 5-write-story.md for st001
```
Creates `.results/stories/{story-id}-{story-title}.md` with the user story, supporting artifacts, nested Gherkin acceptance criteria and embedded screenshots.

## Output

```
.results/
├── screens/
│   ├── screens.yaml
│   ├── {screen}.notes.md
│   ├── {screen}.analysis.md
│   └── {screen}.png            # downloaded in step 5 for embedding
└── stories/
    ├── shell-stories.md
    └── {story-id}-{story-title}.md
```

Every output file links to its sources, so the stories are ready to hand to a development team.

## My Figma page isn't organised

If the screens are spread over several pages, or not laid out in a sensible order, write `screens.yaml` yourself and start from step 1.

1. Create the folder:
   ```
   mkdir -p .results/screens
   ```
2. Create `.results/screens/screens.yaml`:
   ```yaml
   # Order set by hand
   order: "manual"
   screens:
     - name: "sign-in"
       url: "https://www.figma.com/design/<file-id>/<file-name>?node-id=<frame-id>"
       notes:
         - "https://www.figma.com/design/<file-id>/<file-name>?node-id=<note-id>"
     - name: "trip-list"
       url: "https://www.figma.com/design/<file-id>/<file-name>?node-id=<frame-id>"
       notes: []
     - name: "trip-details"
       url: "https://www.figma.com/design/<file-id>/<file-name>?node-id=<frame-id>"
       notes: []
   unassociated_notes: []
   ```
3. Continue with step 1.

Tips:
- Use short kebab-case names (`trip-list`, `vehicle-settings`).
- Each `url` must point to a single frame, not the whole file.
- Use `notes: []` for screens without notes.
- List screens in the order a user would meet them.
