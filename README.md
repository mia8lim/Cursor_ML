# UX Portfolio Landing Page

## What this project is
A lightweight, static UX portfolio landing page built with **HTML + CSS + JavaScript** (no framework, no build step).

## What it does
- **Shows your portfolio content**: hero, about, featured projects, skills, process, contact, and footer.
- **Provides a polished UI**: responsive layout, consistent spacing/typography, and subtle animations.
- **Adds basic interactivity**: mobile navigation, smooth scrolling, active section highlighting, and a back-to-top button.
- **Includes a contact form**: client-side validation + success/error message UI (demo only).

## How to run locally

### Option A: Open directly (quickest)
Open `index.html` in your browser.

### Option B: Run a local server (recommended)
Some browsers restrict certain features when opening a file directly. A local server avoids that.

From the project directory:

```bash
cd "/Users/mlim/Claude-2026-Jan"
python3 -m http.server 8000
```

Then visit `http://localhost:8000`.

If you don’t have Python, you can also use:

```bash
npx http-server .
```

## Project structure
```
.
├── index.html   # Page structure/content
├── styles.css   # Design system + layout + components
├── script.js    # Interactions (menu, scroll, form UX)
└── plan.md      # Planning notes / best-practices checklist
```

## Notes
- **Contact form**: it currently does not send emails; it’s wired for front-end UX only. To make it functional, connect it to a form backend (e.g., Netlify Forms, Formspree, or your own API) and update `script.js`.
