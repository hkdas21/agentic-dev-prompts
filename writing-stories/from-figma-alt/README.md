# Figma to User Stories (4 steps)

A shorter version of the [6-step Figma chain](../from-figma/README.md). It combines screen ordering, note extraction and stub creation into a single preparation step, so you run four prompts instead of six.

## The steps

| # | Prompt | What it does | Writes |
|---|---|---|---|
| 0 | [0-prepare-analysis.md](./0-prepare-analysis.md) | Reads the Figma page, orders the screens, creates analysis stubs and extracts design notes | `screens.yaml`, `{screen}.analysis.md` (stubs), `{screen}.notes.md` |
| 1 | [1-analyze-screens.md](./1-analyze-screens.md) | Documents every element and behaviour on each screen | `{screen}.analysis.md` (complete) |
| 2 | [2-shell-stories.md](./2-shell-stories.md) | Splits the work into small, prioritised shell stories | `.results/stories/shell-stories.md` |
| 3 | [3-write-story.md](./3-write-story.md) | Writes one shell story as a full story | `.results/stories/{story-id}-{story-title}.md` |

Files without a folder are in `.results/screens/`. Every story follows the shared [Story Writing Guide](../STORY-WRITING-GUIDE.md).

## Prerequisites

- **VS Code with GitHub Copilot** in agent mode
- **View access** to the Figma file
- **A Figma page URL** – every frame on that page will be analysed
- **A Figma downloads MCP server** with the tools `get-layers-for-a-page` and `get-figma-image-download` (see the [6-step README](../from-figma/README.md#prerequisites) for details)

## How to use

Run the prompts one at a time, in order.

### Step 0 – Prepare analysis
```
Run 0-prepare-analysis.md for https://www.figma.com/design/<file-id>/<file-name>?node-id=<page-node-id>
```
Creates:
- `.results/screens/screens.yaml` – screens in flow order
- `.results/screens/{screen}.analysis.md` – one stub per screen
- `.results/screens/{screen}.notes.md` – design notes linked to each screen

### Step 1 – Analyse screens
```
Run 1-analyze-screens.md
```
Fills in every analysis file: UI elements, behaviour, technical considerations and design notes.

### Step 2 – Create shell stories
```
Run 2-shell-stories.md
```
Creates `.results/stories/shell-stories.md`: a prioritised list of small stories with dependencies, scope and open questions.

### Step 3 – Write full stories
Run once per shell story:
```
Run 3-write-story.md for st001
```
Creates `.results/stories/{story-id}-{story-title}.md` with the user story, nested Gherkin acceptance criteria and embedded screenshots.

## Output

```
.results/
├── screens/
│   ├── screens.yaml
│   ├── {screen}.analysis.md
│   ├── {screen}.notes.md
│   └── {screen}.png            # downloaded in step 3 for embedding
└── stories/
    ├── shell-stories.md
    └── {story-id}-{story-title}.md
```

## My Figma page isn't organised

Create the preparation files yourself and start from step 1.

1. Create the folder:
   ```
   mkdir -p .results/screens
   ```
2. Create `.results/screens/screens.yaml` – a plain list of screen names in the order a user meets them:
   ```yaml
   order: "manual"
   screens:
     - sign-in
     - trip-list
     - trip-details
     - vehicle-settings
   ```
3. For every screen, create `.results/screens/{screen}.analysis.md`:
   ```markdown
   # Screen: trip-list

   - **Figma Node URL:** `https://www.figma.com/design/<file-id>/<file-name>?node-id=<frame-id>`
   ```
4. Optionally, add design notes as `.results/screens/{screen}.notes.md`:
   ```markdown
   ## Note 1

   Trips older than 30 days are archived and not shown here.
   ```
5. Continue with step 1.

Tips:
- Use short kebab-case names.
- Each Figma Node URL must point to a single frame, not the whole file.
- Notes are optional but give the analysis much better context.
