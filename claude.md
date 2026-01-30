## Project overview
This repository is a **static UX portfolio landing page** (no framework, no build step). It’s designed to be easy to host anywhere (GitHub Pages / Netlify / any static host) and easy to customize by editing a few content blocks.

## Architecture (what lives where)
- **`index.html`**: Semantic page structure + content.
  - Sections are anchored by IDs (`#home`, `#about`, `#projects`, `#skills`, `#process`, `#contact`) so the nav can smooth-scroll.
  - Uses reusable CSS classes like `container`, `section-header`, `btn`, `project-card`.
- **`styles.css`**: Design system + layout + components.
  - Uses `:root` CSS variables for colors, typography, spacing, radii, transitions.
  - Layout uses CSS Grid/Flexbox and responsive breakpoints.
  - Includes accessibility styles: `:focus-visible` and `prefers-reduced-motion`.
- **`script.js`**: Interaction layer (vanilla JS).
  - Mobile menu open/close + body scroll lock.
  - Smooth scroll for internal anchors with header offset.
  - Navbar “scrolled” state + active nav link highlighting by section.
  - Back-to-top button visibility + behavior.
  - IntersectionObserver-based “scroll into view” reveal animations.
  - Contact form client-side validation + success/error message rendering (demo only).
- **`plan.md`**: Planning notes + best-practices checklist used to build the first iteration.

## Key UI/UX behaviors (current)
- **Sticky navigation**: always available; collapses to a slide-in menu on small screens.
- **Smooth scrolling**: clicking nav links scrolls to sections with an offset so the fixed header doesn’t cover the title.
- **Scroll reveals**: project cards, skill cards, process steps, etc. fade/slide in as they enter the viewport.
- **Active section highlighting**: nav link updates based on scroll position.
- **Contact form**:
  - Validates required fields and email format.
  - Shows a transient success/error message.
  - Does **not** send email by default (front-end UX only).

## Content placeholders you should replace
In `index.html`:
- **`<title>`**: replace `Your Name`.
- **Logo text** (`Portfolio`), hero headline/subtitle, about text.
- **Projects**: replace placeholder titles/descriptions/tags and `href="#"` links.
- **Contact email**: replace `hello@example.com`.
- **Social links**: replace `href="#"` with real URLs.

## Code style preferences (follow these for future edits)

### HTML
- **Use semantic elements** (`nav`, `section`, `article`, `footer`) and keep heading hierarchy valid (`h1` once, then `h2` per section).
- **Prefer meaningful class names** that describe component role (`project-card`, `section-header`) over presentational names.
- **Keep IDs stable** for anchor navigation (changing section IDs requires updating nav links and scroll logic).
- **Accessibility first**: add `aria-label` where link text isn’t descriptive; ensure form fields keep `<label for=...>`.

### CSS
- **Keep design tokens in `:root`** and prefer tokens over hard-coded values.
- **Mobile-first** and keep breakpoints consistent.
- **No inline styles for layout**: layout/visual styling should live in `styles.css`.
- **Prefer component-based blocks** (e.g., `.project-card { ... }`) and avoid over-specific selectors.
- **Respect reduced motion**: any new animation must degrade gracefully under `prefers-reduced-motion`.

### JavaScript
- **Vanilla JS only** unless there’s a clear reason to add a dependency.
- **Prefer `const`/`let`** (no `var`), keep functions small and readable.
- **No framework-style patterns**: keep it DOM-first, simple event listeners, and minimal global state.
- **Avoid creating new scroll listeners unnecessarily** (debounce/throttle if adding more work).
- **Prefer CSS classes over inline styles**:
  - Note: current code uses inline styles for reveal animations and form messages. If you refactor, move these to CSS classes (e.g., `.reveal`, `.reveal--visible`, `.form-message--success`).

## Accessibility & quality bar
- Target: **WCAG 2.1 AA** basics.
- Must-have:
  - Keyboard navigation works for menu + back-to-top.
  - Visible focus states (`:focus-visible`).
  - Adequate contrast for text and interactive states.
  - Forms have labels and clear error/success messaging.

## How to run locally (dev workflow)
- Quick view: open `index.html` in a browser.
- Recommended: run a local server from the repo root:

```bash
cd "/Users/mlim/Claude-2026-Jan"
python3 -m http.server 8000
```

Then open `http://localhost:8000`.

## Future session context (what we were doing / next good improvements)
- The portfolio is intentionally **framework-free** and uses **placeholders** for images/projects/links.
- Good next steps:
  - Replace project placeholders with real case studies (and add per-project pages if desired).
  - Refactor inline-style animations/messages into CSS classes for cleaner separation.
  - Add a real form backend (Netlify Forms, Formspree, or custom API).
  - Add `favicon.ico` + Open Graph image.
  - Add a print-friendly resume section or downloadable PDF link.
