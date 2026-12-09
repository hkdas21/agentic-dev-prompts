# Story Writing Guide

This is the story format used by every chain in `writing-stories/`. The "write story" step in each chain must follow it.

A good story is **small**, **testable** and **grounded in evidence**: every requirement can be traced back to a screen or a design note.

---

## Story file layout

Each story is one Markdown file with these sections, in this order.

### 1. Title

`# st{number} – {short descriptive title}`

The title describes the slice of value this story delivers, e.g. `st003 – Filter trip list by status`.

### 2. User story

One sentence in the standard form:

> **As a** {type of user}, **I want** {goal} **so that** {benefit}.

- Use a real role from the designs or notes (e.g. "dispatcher", "course admin"), not just "user", when one is known.
- The benefit explains *why*. It should not repeat the goal.

### 3. Supporting artifacts

Links to everything a developer needs to see:

- screen images (or cropped parts of screens)
- analysis files
- design notes
- other references such as API docs or related tickets

### 4. Out of scope

Things a reader might expect in this story but that are deliberately excluded – usually because a later story covers them. Name the story when you can, e.g. "Sorting by column (st005)".

### 5. Non-functional requirements

Only requirements that are stated or clearly implied by the designs or notes:

- performance (e.g. large lists, loading states)
- accessibility (e.g. keyboard use, labels for icon-only buttons)
- security and privacy (e.g. role restrictions, masked data)

Write "None identified" if there are none. Do not pad this section with generic statements.

### 6. Developer notes

Technical dependencies, reusable components, data sources, questions for engineering, or anything else that will help the implementer. Keep it factual.

### 7. Acceptance criteria

Written in **nested Gherkin** (see below), with screenshots embedded at the point where they show the state being described.

---

## Nested Gherkin

Plain Gherkin repeats the same setup over and over. Nested Gherkin puts follow-on behaviour *inside* the step it depends on, so the criteria read like the user's journey.

Rules:

- Bold every keyword: **GIVEN**, **WHEN**, **THEN** (and **AND** if you use it).
- Start with one **GIVEN** that sets the scene, followed by the screenshot of that starting state.
- Each **WHEN … THEN** is a bullet. Results are sub-bullets.
- A **WHEN** that can only happen after an earlier result is nested under that result.
- Embed the screenshot that shows each new state directly under the bullet it illustrates.
- Every image has alt text that says what it shows.

See the example in each chain folder: `nested-gherkin.md`.

---

## What not to write

- **No invented behaviour.** If something is visible but its behaviour is not described, raise it as a question in Developer notes instead of guessing.
- **No implied styling criteria.** Do not write criteria like "spacing is consistent", "fonts are readable" or "contrast is good". Developers match the designs; only call out styling that is unusual.
- **No technical tasks as stories.** "Create the database table" is a task inside a story, not a story.
- **No giant stories.** If the acceptance criteria run to many screens of unrelated behaviour, split the story.

---

## Quality checklist

A finished story is:

- [ ] **Independent** – can be built and released on its own (or its dependencies are listed)
- [ ] **Small** – fits in one or two sprints at most
- [ ] **Valuable** – a user is better off when it ships
- [ ] **Testable** – every acceptance criterion can be checked as pass or fail
- [ ] **Evidence-based** – every criterion traces back to a screen, analysis file or note
- [ ] **Illustrated** – screenshots appear where they help, with alt text
