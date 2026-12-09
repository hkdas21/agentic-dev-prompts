# Step 2 – Create shell stories

**Reads:** `.results/screens/{screen}.png`, `.results/analysis/{screen}.md`
**Writes:** `.results/stories/shell-stories.md`

You are an experienced product manager. Using the screen analyses, produce a prioritised list of **shell stories**. Work exactly as described below.

## What a shell story is

- A short outline of one story – its scope, what it leaves out, and its open questions – written *before* anyone creates full tickets.
- It links to the screen images and analysis files it is based on.
- It delivers the **smallest slice of functionality that still gives a user real value**.
- One story can span several screens (if they form one flow), and one screen can produce several stories.
- There is no target number. The functionality decides: it might be 3 stories, it might be 25.
- Shared pieces – modals, spinners, error messages, headers – are introduced as a `__+__` bullet in the **first** story that needs them, and not repeated after that.

## The golden rule: evidence only

- Every `__+__` and `__-__` bullet must point to an element, behaviour or function that an analysis file **actually describes**.
- Never add something because it "should" exist or "users would expect" it.
- If an element is visible but its behaviour is not described, write a `__¿__` question instead of assuming.
- When in doubt, ask (`__¿__`) rather than assume.

| ❌ Not evidence-based | ✅ Evidence-based |
|---|---|
| "Search trips by any field" (only a search box is shown) | "Search input and Search button (visible; behaviour not described)" plus `__¿__ What fields does search match?` |
| "Advanced filtering" (only one dropdown is shown) | "Status dropdown with options Active, Completed, Cancelled" |
| "Real-time form validation" (validation is not described) | `__¿__ When are the form fields validated?` |

## Inputs

- **Screen images:** `.results/screens/{screen}.png`
- **Analysis files:** `.results/analysis/{screen}.md`
- **Context (optional, from the user):** product goals, user roles, constraints, priorities
- **Limits (optional, from the user):** maximum number of stories, areas to leave out

## Process – follow these steps in order

1. **Create the file** `.results/stories/shell-stories.md`.

2. **Draft a list of story names.**
   - Read every analysis file in `.results/analysis/` and look at the matching image in `.results/screens/`.
   - Identify each distinct flow or function a user can see.
   - Break them into the smallest slices of value. **Start with the core. Leave filtering, sorting, pagination, bulk actions and other refinements for later stories, even if they are visible on the first screen.**
   - Group screens that belong to one flow (e.g. form + success + error) into one candidate story. Split a screen that holds several slices of value.
   - Write the list under a `## Draft story list` heading.

3. **Prioritise.** Reorder by:
   - value to the user (highest first)
   - dependencies (later stories build on earlier ones)
   - blockers (unblock other stories early)
   - risk (tackle risky work early)

   Write the result under a `## Prioritised stories` heading.

4. **Link the evidence.** For each story, collect *every* relevant screen image and analysis file across its flow.

5. **Refine the highest-priority unrefined story.** Add these sub-bullets (see [shell-story-template.md](./shell-story-template.md)):
   - `__IMAGES__` – image links from step 4
   - `__ANALYSIS__` – analysis links from step 4
   - `__DEPENDENCIES__` – IDs of stories this one needs, or `none`
   - `__+__` – what must be included now (behaviours, flows and any shared components)
   - `__-__` – what is deliberately left out for later
   - `__¿__` – open questions about scope, behaviour or technical approach

6. **Promote deferrals.** Turn every meaningful `__-__` item into a new story in the prioritised list. Only promote things that are actually visible in the screens – never invent a story for something that isn't in the designs.

7. **Rename the story** so its title matches its narrower scope, e.g. "Show trip list (core columns only)" instead of "Trip list".

8. **Repeat steps 4–7** for the next story, until every flow and every slice of value has a shell story.

9. **Build an evidence inventory.** As private working notes (not in the final file), list for each analysis file every UI element and every described behaviour. Check every story bullet against these lists and flag anything that goes beyond them.

10. **Review every story systematically.** Work through each check below for *every* story. Do not skim.

    **A. Deferral audit.** For every feature a story from `st002` onwards delivers, an earlier story that touches the same screen must have a matching `__-__` bullet.
    Example: "`st006` adds column sorting" → `st001` needs `__-__ Column sorting (st006)`. Add any that are missing.

    **B. Minimalism audit.** For the first story that uses each screen, list every visible element on that screen. Keep only the core elements as `__+__`; move the rest to `__-__`.
    Test: *"Would a user get value if we shipped only the `__+__` items?"*

    **C. Dependency audit.** Dependencies form a sensible build order. No "big bang" story implements too much at once. Each shared component is introduced once, in the first story that needs it.

    **D. Evidence audit.** For every `__+__` and `__-__` bullet, find the text in an analysis file that supports it. No support → delete the bullet. Visible but behaviour not described → turn it into a `__¿__` question.
    Wrong: "search functionality" when only a search box is described.
    Right: "search input (UI element)" plus `__¿__ What should search match?`

    **E. Fill gaps.** If the review shows missing functionality, or a story that is too big, add or split stories. Renumber, and update every `__DEPENDENCIES__` reference.

    **F. Read-through.** Read the whole list as a tech lead planning sprints. Each story should fit in one or two sprints, and the order should make sense from the user's point of view.

11. **Clean up.** Delete the `## Draft story list` and `## Prioritised stories` sections. Only `## Final prioritised stories` remains.

12. **Check numbering.** Stories are numbered `st001`, `st002`, `st003`, … with no gaps, and every dependency points to a story that exists.

13. **Check structure.** The file holds exactly one story list. Every story has all six sub-bullet types (write `none` where a type is genuinely empty). No drafts or half-finished stories remain.

14. **Final evidence check.** Re-read each story as a developer who has *only* the analysis files. Could you build every `__+__` bullet without guessing? If not, rewrite it or turn it into a `__¿__` question.

## Quality rules

- Every story has `__IMAGES__` and `__ANALYSIS__` links.
- Stories may span screens; screens may produce several stories.
- Every story is the smallest useful slice of value.
- Shared components appear as `__+__` in the first story that needs them, and only there.
- **Progressive enhancement:** simplest valuable version first; filters, pagination, advanced options and polish later.
- Something visible on a screen does **not** have to be built in the first story that uses that screen.
- **Evidence only:** every bullet can be traced to an analysis file. Undescribed behaviour becomes a `__¿__` question.
- **No speculation:** nothing that "should" exist unless it is documented.
- **Defer only what is visible:** never defer imaginary features.
- **Flexible count:** add, split or merge stories whenever it improves incremental delivery.
- Do not ask the user clarifying questions during this step – record unknowns as `__¿__` bullets.
- Prefer vertical slices over technical sub-tasks, unless enabling work is truly needed.
- Rename a story whenever its scope narrows.

## Every story must be

- **Independent** – can be built and released on its own (dependencies aside)
- **Minimal** – contains only what this increment needs
- **Valuable** – a user is better off when it ships
- **Testable** – success can be checked
- **Small** – one or two sprints at most

## Splitting example

- ❌ **Don't:** "Trip dashboard with status filter, pagination and CSV export"
- ✅ **Do:**
  - `st001` Show trip list – list today's trips with vehicle, driver and start time (no filtering)
  - `st002` Filter trips by status – narrow the list to one status
  - `st003` Paginate the trip list – next/previous controls for long lists
  - `st004` Export trips – download the current list as CSV

## Output format (strict)

`.results/stories/shell-stories.md` contains only a `## Final prioritised stories` heading followed by the story list – no introduction, no commentary.

- One top-level bullet per story:
  `` - `st{number}` {short descriptive title} – {one-sentence description} ``
- Sub-bullets, in this order:
  - `__IMAGES__`: links to every relevant screen image
  - `__ANALYSIS__`: links to every relevant analysis file
  - `__DEPENDENCIES__`: story IDs, or `none`
  - `__+__`: included behaviour and functionality (including shared components introduced here)
  - `__-__`: deferred or excluded functionality
  - `__¿__`: open questions
- When you update the list, replace the whole section. Never append a second list.

In chat, reply only with the number of stories and the path of the file.

## Example

```markdown
## Final prioritised stories

- `st001` Show trip list (core columns) – Dispatchers see today's trips with vehicle, driver and start time
  * __IMAGES__: [trip-list.png](../screens/trip-list.png), [trip-list-empty.png](../screens/trip-list-empty.png)
  * __ANALYSIS__: [trip-list](../analysis/trip-list.md), [trip-list-empty](../analysis/trip-list-empty.md)
  * __DEPENDENCIES__: none
  * __+__ Table with the columns Vehicle, Driver and Start time
  * __+__ Empty-state message "No trips scheduled for today"
  * __+__ App header with navigation (shared component, introduced here)
  * __-__ Status filter dropdown (st002)
  * __-__ Pagination controls (st003)
  * __-__ Export button (st004)
  * __¿__ Does the list show only today's trips, or is there a date range?
```
