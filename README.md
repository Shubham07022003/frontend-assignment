# Frontend assignment: "What do I do first?"

This repo is a working copy of one screen from a production studio's work tracker: **All work**, a list of 50 jobs across 5 clients. Every item has the same visual weight, so the late and blocked work hides among the rest.

![The starting screen](docs/starting-screen.png)

All names, clients and brands in this repo are made up.

## Your task

**1. Decide what matters (in your notes).** Write down the 3 questions a person opening this screen at 10 am most wants answered.

**2. Redesign the screen so each of those questions can be answered in under 5 seconds.** You may remove, group, hide behind a click, or reorder anything. You may not drop information the person needs.

**3. Build it here.** Change this page in place: HTML/CSS/JS, or move it to React or any framework you like. It must:

- work on a laptop screen and a phone screen, in light and dark themes
- read the real data from `data/` (filters must work on the data, not on a hard-coded mockup)
- show three states: normal, empty (no data), and overloaded (5x the normal data)

**Time:** about 5 hours in total. Take up to 5 days.

**AI tools are allowed.** Add a short note on how you used them.

## Run it

```bash
npm install
npm run dev      # http://localhost:5173
```

Production build (what you'd deploy to Vercel/Netlify/GitHub Pages):

```bash
npm run build    # type-check + build into dist/
npm run preview  # serve the production build
```

The app is a Vite + React single page. It reads the real data from `data/` at build
time (imported, not mocked), so no server-side API is needed. The old vanilla
`app.js`/`styles.css` version of the screen was replaced in place by the React app.

## The data

- `data/work-items.json`: `today` (treat this as the current date) and the 50 `items`. Each has `id`, `title`, `client`, `brand`, `type`, `status` (`todo`, `in_progress`, `client_review`, `blocked`, `done`), `priority` (`low`, `normal`, `high`, `urgent`), `owners` (initials) and `due` (YYYY-MM-DD).
- `data/people-and-clients.json`: who the initials belong to, and each client's brands.

You may add fields if your design needs them; say which and why.

## How to submit

1. Click **Use this template** (or fork) to make your own copy, and work there. Please don't open pull requests against this repo.
2. Commit as you go: we read your commit history to see how the design changed.
3. Deploy it (Vercel, Netlify or GitHub Pages) and send us:
   - the link to your repo
   - the live link
   - a short note (max 1 page): your 3 questions, and what you removed, grouped and moved, and why.

## What we look at

- **Clarity and hierarchy:** the 3 questions are answerable at a glance; late work is obvious without reading.
- **What you cut or grouped, and why:** clear reasons tied to what the person needs.
- **Built page quality:** the live link works on phone and laptop, with real data and both themes.
- **States and real data:** empty and overloaded states handled well.
- **Consistency:** the same spacing, type sizes and colours throughout.

## This solution

The screen is now a **morning triage board**. Full write-up (3 questions, what was
removed/grouped/moved and why, states, AI usage) is in
[`docs/design-notes.md`](docs/design-notes.md). In short:

1. *What needs my attention right now?* · 2. *What must ship today?* · 3. *What am I waiting on?*
   — each answered by a card at the top of the screen (count, breakdown, "do this first"),
   each card focusing the list to its set.
2. Work is banded: **Needs attention → Due today & tomorrow → Waiting on others →
   Upcoming → Done (collapsed)**, worst first. Due dates lead each row as plain language
   ("3d late", "Today"); late/blocked work carries a red edge so it's obvious without reading.
3. Laptop + phone layouts, light/dark themes (system-aware + toggle), working filters
   (search, client, owner, status, priority) on the real data, and three data states
   switchable in the header: **Normal / Empty / 5× load** (`?state=empty|overloaded` works too).

No fields were added to the source JSON; everything else (days late, band membership,
severity ordering, the 5× dataset) is derived at runtime in `src/lib/`.
