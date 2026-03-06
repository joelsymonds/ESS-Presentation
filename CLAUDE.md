# CLAUDE.md — ESS-Presentation

This file provides guidance for AI assistants working on this repository.

## Project Overview

This repository contains a single-file HTML presentation for the **ERC 2025 Guidelines Workshop** — a clinical education resource covering revolutionary changes in cardiac resuscitation medicine based on 2025 European Resuscitation Council (ERC) guidelines.

- **Type**: Static HTML slideshow (no build system, no dependencies)
- **Primary file**: `erc_2025_workshop_slidesv 5.html` (1,022 lines, ~39KB)
- **Purpose**: Medical education workshop for healthcare professionals

## Repository Structure

```
ESS-Presentation/
├── CLAUDE.md                          # This file
└── erc_2025_workshop_slidesv 5.html   # Self-contained HTML presentation (21 slides)
```

The entire application lives in one file with three embedded sections:
- **Lines 1–239**: `<style>` block — all CSS (layout, colors, transitions)
- **Lines 241–976**: `<body>` — 21 `<div class="slide">` sections with medical content
- **Lines 978–1022**: Navigation buttons and vanilla JavaScript

## Slide Content (21 Slides)

1. ERC 2025 Guidelines — Paradigm Shifts
2. Epinephrine — The PARAMEDIC-2 Crisis
3. Temperature Management — TTM2 Revolution
4. Mechanical CPR — The Expensive Failure
5. Airway Management — Bag-mask vs. intubation
6. Continuous vs. Interrupted CPR
7. End-Tidal CO₂ — Perfusion Monitoring
8. Hand Position — Beyond Traditional Landmarks
9. Head-Up CPR — Revolutionary or Reckless
10. Defibrillation Strategies
11. Antiarrhythmics — Sixty Years of Disappointment
12. Near-Patient Testing
13. POCUS (Point-of-Care Ultrasound)
14. Maternal Cardiac Arrest
15. Traumatic Cardiac Arrest
16. Hypothermic Arrest — Predictive Management
17. Quality Improvement — Performance Gap
18. Termination Criteria
19. What Hasn't Changed — Stagnation Reality
20. Key Evidence Citations — Major Trials
21. Workshop Summary

## Technology Stack

- **HTML5** — semantic markup, single-file architecture
- **CSS3** — embedded `<style>` block; no external stylesheets or frameworks
- **Vanilla JavaScript (ES6)** — embedded `<script>` block; no libraries or bundlers
- **No dependencies** — completely self-contained, no npm/pip/CDN

## Development Workflow

There is no build pipeline. To work on this project:

1. Open `erc_2025_workshop_slidesv 5.html` directly in a browser
2. Edit the file in any text editor
3. Refresh the browser to see changes

No compilation, transpilation, linting, or testing steps are required or configured.

## Code Conventions

### HTML Structure
- Each slide is a `<div class="slide">` element inside the `<body>`
- The active slide is shown via JavaScript class toggling (`.active`)
- Slides use `h1`/`h2`/`h3` for headings and semantic paragraph/list elements for content

### CSS Patterns
- **Layout**: CSS Grid (`.two-column`, `.old-new`) and Flexbox (navigation bar)
- **Design**: Material-inspired color scheme; glass-morphism via `backdrop-filter: blur(10px)`
- **Color-coded content boxes**:
  - `.key-point` — gray background with red left border (key concepts)
  - `.evidence-box` — blue background (clinical evidence)
  - `.discussion-point` — orange background (workshop discussion prompts)
  - `.old-new` — red/green two-column grid for before/after comparisons
- **Typography**: Consistent `h1`/`h2`/`h3` hierarchy; percentage-based sizing
- **Transitions**: `0.3s ease` on buttons; smooth slide visibility toggling

### JavaScript Patterns
- State stored in a single global variable: `currentSlide` (0-indexed integer)
- Navigation uses modulo arithmetic: `(n + totalSlides) % totalSlides`
- DOM queries via `querySelector` / `querySelectorAll`
- Keyboard support: left/right arrow keys trigger the same handler as buttons
- First and last slide buttons are disabled (no wrap-around)

## Git Conventions

- **Remote**: `http://local_proxy@127.0.0.1:62251/git/joelsymonds/ESS-Presentation`
- **Author**: Joel Symonds (joel@subcut.net)
- **Default branch**: `master` / `main`
- Development branches follow the pattern: `claude/<description>-<id>`
- Commit messages should be short and descriptive (imperative mood preferred)

## Key Notes for AI Assistants

- **Single-file architecture**: All edits happen inside `erc_2025_workshop_slidesv 5.html`. Do not split CSS or JS into separate files unless explicitly asked.
- **Medical accuracy matters**: Content references real clinical trials (PARAMEDIC-2, TTM2, AIRWAYS-2). Preserve citations and data accurately.
- **No build step**: Never suggest or add npm scripts, bundlers, or build tools unless the project scope explicitly changes.
- **Accessibility**: Maintain keyboard navigation support and disabled-button states for first/last slides.
- **Minimal changes**: This is presentation content — avoid structural refactors unless specifically requested. Prefer targeted edits to individual slides.
- **Filename has a space**: The main file is `erc_2025_workshop_slidesv 5.html` — always quote or escape the filename in shell commands.
