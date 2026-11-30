Here is the clean, modular four-file structure for your `web-development/frontend/css/` folder. Only `index.md` carries the YAML front matter, while the three linked files stay pure, distraction-free Markdown for MarkEdit and GitHub.

### Folder Layout

```text
web-development/
├── assets/
│   └── images/
│       └── logo.svg
└── frontend/
    └── css/
        ├── index.md
        ├── official-resources.md
        ├── methodology.md
        └── tutorials.md

```

---

### 1. `index.md` (Main Hub with YAML)

```markdown
---
title: "CSS — Core Styling & Architecture"
subtitle: "Official documentation, CUBE CSS methodology, and living tutorials"
description: "Central knowledge hub for CSS standards, modular CUBE architecture, and continuously updated tutorials."
date: 2026-11-30
last_modified: 2026-11-30
author: "Raul"
status: "draft"
category: "web-development"
subcategory: "frontend"
topic: "css"
methodology: "CUBE"
logo: "../../assets/images/logo.svg"
tags: ["css", "frontend", "cube-css", "tutorials"]
---

> **<img src="../../assets/images/logo.svg" alt="CSS Logo" width="28" align="left" style="margin-right: 12px; margin-top: 2px;" /> CSS — Core Styling & Architecture**  
> Central hub for canonical specifications, CUBE CSS architecture, and continuously updated tutorials.

---

## Navigation

* **[01 — Official Resources](./official-resources.md)**  
  Canonical specifications, browser references, and authoritative guides.
* **[02 — Methodology (CUBE CSS)](./methodology.md)**  
  Architecture rules for Composition, Utilities, Blocks, and Exceptions.
* **[03 — Tutorials (Living Log)](./tutorials.md)**  
  Hands-on exercises, patterns, and code snippets updated continuously.

```

---

### 2. `official-resources.md` (No YAML)

```markdown
# <img src="../../assets/images/logo.svg" alt="CSS Logo" width="24" align="left" style="margin-right: 10px; margin-top: 3px;" /> Official Resources — CSS

[← Back to CSS Hub](./index.md)

---

## Core Specifications & References

* **MDN Web Docs (CSS):** [developer.mozilla.org/en-US/docs/Web/CSS](https://developer.mozilla.org/en-US/docs/Web/CSS)  
  Primary property reference, browser compatibility tables, and syntax guides.
* **W3C CSS Specifications:** [w3.org/Style/CSS](https://www.w3.org/Style/CSS/)  
  Official W3C working drafts, candidate recommendations, and module statuses.
* **Web.dev — Learn CSS:** [web.dev/learn/css](https://web.dev/learn/css)  
  Structured modern CSS curriculum maintained by Google Chrome Developers.

---

## Tooling & Validation

* **W3C CSS Validation Service:** [jigsaw.w3.org/css-validator](https://jigsaw.w3.org/css-validator/)
* **Can I Use:** [caniuse.com](https://caniuse.com/)

```

---

### 3. `methodology.md` (No YAML)

```markdown
# <img src="../../assets/images/logo.svg" alt="CSS Logo" width="24" align="left" style="margin-right: 10px; margin-top: 3px;" /> Methodology — CUBE CSS

[← Back to CSS Hub](./index.md)

---

## Overview

**CUBE** stands for **Composition, Utilities, Blocks, Exceptions** (created by Andy Bell). Instead of fighting the cascade, CUBE uses global CSS and cascade layers to do the heavy lifting, leaving components thin and predictable.

* **Official Reference:** [cube.fyi](https://cube.fyi/)

---

## The Four Layers

### 1. Composition
Macro-level layout skeletons that control flow, rhythm, and spatial relationships without styling visual details.
* Examples: `.flow`, `.wrapper`, `.cluster`, `.grid-auto`
* Rule: Never define colors, borders, or typography inside composition rules.

### 2. Utilities
Single-purpose helper classes that apply one CSS property or token cleanly.
* Examples: `.text-center`, `.bg-surface`, `.gap-m`, `.visually-hidden`
* Rule: One job per class, backed by CSS custom properties (`var(--space-m)`).

### 3. Blocks
Component-specific styles scoped to a distinct UI module.
* Examples: `.card`, `.site-header`, `.nav-pill`
* Rule: Keep blocks small; delegate layout to Composition and common styling to Utilities.

### 4. Exceptions
State or variant overrides controlled through `data-*` attributes rather than proliferating modifier classes.
* Examples: `[data-state="active"]`, `[data-variant="compact"]`
* Rule: Use data attributes so JavaScript state hooks and CSS styling share a single source of truth.

```

---

### 4. `tutorials.md` (No YAML)

```markdown
# <img src="../../assets/images/logo.svg" alt="CSS Logo" width="24" align="left" style="margin-right: 10px; margin-top: 3px;" /> Tutorials — CSS Living Log

[← Back to CSS Hub](./index.md)

---

## Quick Index

* [01 — Box Model, Sizing & Flow](#01--box-model-sizing--flow)
* [02 — Flexbox vs. CSS Grid](#02--flexbox-vs-css-grid)
* [03 — Building a Card with CUBE CSS](#03--building-a-card-with-cube-css)

---

## 01 — Box Model, Sizing & Flow

* **Updated:** 2026-11-30
* **Goal:** Establish predictable element sizing and vertical rhythm across components.

```css
*,
*::before,
*::after {
  box-sizing: border-box;
}

.flow > * + * {
  margin-block-start: var(--flow-space, 1em);
}

```

* **Key Takeaway:** Using `border-box` globally and `.flow` for vertical spacing eliminates collapsing-margin surprises.

---

## 02 — Flexbox vs. CSS Grid

* **Updated:** 2026-11-30
* **Goal:** Choose between content-driven 1D alignment and track-driven 2D layout.

```css
/* 1D wrapping cluster (Flexbox) */
.cluster {
  display: flex;
  flex-wrap: wrap;
  gap: var(--space-s, 0.75rem);
  align-items: center;
}

/* 2D responsive grid (CSS Grid) */
.grid-auto {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(min(16rem, 100%), 1fr));
  gap: var(--space-m, 1rem);
}

```

* **Key Takeaway:** Use Flexbox when items determine their own width; use Grid when the layout defines the tracks.

---

## 03 — Building a Card with CUBE CSS

* **Updated:** 2026-11-30
* **Goal:** Combine Composition, Utilities, a Block, and a `data-*` Exception in one minimal component.

```html
<article class="card flow" data-variant="featured">
  <h3 class="card__title">CUBE Pattern</h3>
  <p>Composition handles spacing; the block handles card chrome.</p>
</article>

```

```css
.card {
  padding: var(--space-m, 1.25rem);
  border: 1px solid var(--border-subtle, #334155);
  border-radius: 0.5rem;
}

.card[data-variant="featured"] {
  border-color: var(--accent, #6366f1);
}

```

* **Key Takeaway:** Keeping `.flow` separate from `.card` lets you reuse the spacing utility anywhere without coupling it to the card component.

```

---

### Verification Steps
1. Create the three new files (`official-resources.md`, `methodology.md`, `tutorials.md`) inside `web-development/frontend/css/` alongside `index.md`.
2. Open `index.md` in MarkEdit and verify that the CSS logo renders inline at the top and all three relative links (`./official-resources.md`, `./methodology.md`, `./tutorials.md`) open their respective files.
3. Click the `[← Back to CSS Hub](./index.md)` link inside each sub-file to confirm round-trip navigation works cleanly.

```