---
title: "CSS Basics & Layout Foundations"
subtitle: "Core styling concepts, CUBE architecture, and living tutorials"
description: "A structured reference combining official CSS documentation, CUBE CSS methodology, and continuously updated tutorials."
date: 2026-11-30
last_modified: 2026-11-30
author: "Raul"
status: "draft" # draft | review | published
category: "web-development"
subcategory: "frontend"
topic: "css"
methodology: "CUBE"
tags: ["css", "frontend", "cube-css", "tutorials"]
---

> **<img src="../../assets/images/logo.svg" alt="CSS Logo" width="28" align="left" style="margin-right: 12px; margin-top: 2px;" /> CSS — Core Styling & Architecture**
> Quick hub for official specs, CUBE CSS patterns, and actively maintained tutorials.

---

---

## Official Resources

Keep canonical references and specifications here so they stay easy to scan as your tutorial list expands:

* **MDN Web Docs (CSS):** [developer.mozilla.org/en-US/docs/Web/CSS](https://developer.mozilla.org/en-US/docs/Web/CSS)
* **W3C CSS Specifications:** [w3.org/Style/CSS](https://www.w3.org/Style/CSS/)
* **Web.dev Learn CSS:** [web.dev/learn/css](https://web.dev/learn/css)

---

## Methodology: CUBE CSS

Document how you apply **CUBE** (Composition, Utilities, Blocks, Exceptions) in this technology so every tutorial follows the same mental model:

* **Composition:** Layout skeletons and flow rhythm (e.g., stacks, grids, wrappers, flow spacing) that control *how* elements sit in space.
* **Utilities:** Single-purpose helper classes doing one job well (e.g., spacing, colors, text alignment, visibility).
* **Blocks:** Component-specific styles scoped to a distinct UI pattern or widget.
* **Exceptions:** Data attributes or modifier hooks (such as `[data-state="open"]` or `[data-variant="compact"]`) for variations without multiplying class names.

---

## Tutorials (Living Section)

Add new tutorials chronologically or by difficulty level as you write them—each entry can link to a standalone note or expand directly below:

### Active & Recent Tutorials

* **[Tutorial 01 — Box Model, Flow & Sizing](#tutorial-01-box-model-flow--sizing):** Understanding `box-sizing`, intrinsic sizing, and spacing rhythm.
* **[Tutorial 02 — Flexbox & CSS Grid in Practice](#tutorial-02-flexbox--css-grid-in-practice):** Choosing between one-dimensional alignment and two-dimensional grids.
* **[Tutorial 03 — Building a Component with CUBE](#tutorial-03-building-a-component-with-cube):** Combining a layout composition, utility helpers, a block, and state exceptions.

### Tutorial 01: Box Model, Flow & Sizing

* **Goal:** Build predictable spacing without fighting margin collapse or unexpected widths.

* **Key Takeaways:** Use `border-box`, favor flow/gap spacing over ad-hoc margins, and test at narrow and wide widths.

* **Notes / Code:**

  ```css
  *, *::before, *::after {
    box-sizing: border-box;
  }
  
  
  Status: In progress — last updated 2026-11-30.
  ```

Tutorial 02: Flexbox & CSS Grid in Practice
Goal: Pick the right layout tool quickly for cards, navbars, and page shells.

Key Takeaways: Flexbox excels at content-driven rows/columns; Grid shines when rows and columns align together.

Status: Planned.

Tutorial 03: Building a Component with CUBE
Goal: Translate a UI card into CUBE layers cleanly.

Key Takeaways: Keep layout in composition/utilities, isolate component specifics in the block, and handle states via exceptions.

Status: Planned.

---

### 2. More Harmonious Ways to Place the Logo

A bold square emblem beside long headings can feel heavy[cite: 1]. Depending on how you preview and publish your notes, these placements integrate much more naturally:

* **Inline with the Page Header / Callout (Recommended for MarkEdit + Hugo/Jekyll):** A small badge (`24px–32px`) tucked into the top summary callout or right next to the `<h1>` title anchors the page identity without creating a giant empty column beside your text.
* **SVG over Raster PNG/JPG:** Using a clean `.svg` (or a small crisp icon) scales sharply on Retina/HiDPI displays and stays lightweight in your `assets/` folder.
* **Jekyll / Hugo Shortcode or Partial:** Instead of hardcoding HTML inside every `.md` file, pass `logo: "assets/css-logo.svg"` in your YAML front matter and let your Jekyll `_includes` or Hugo `layouts/partials` render a small header badge consistently across all pages.
* **Subtle Top-Right or Inline Breadcrumb Accent:** In rendered HTML/CSS for Jekyll or Hugo, placing a small muted/tinted icon next to the `category / subcategory` pill keeps the main reading column clean and distraction-free.

---

### 3. Tips for Scaling Constant Tutorial Updates

* **Use a `tutorial_count` or `updated_tutorials` field in YAML** if you want to filter or sort active study notes in Hugo/Jekyll, while keeping `date` for initial creation and `last_modified` for your latest edit.
* **Keep a short "Top Index" inside `## Tutorials`** as the section grows past 5–8 items so you can jump straight to a tutorial without scrolling through dozens of code snippets.
* **Consistent folder naming** (`kebab-case` everywhere—`web-development`, `frontend`, `css`, `css-basics.md`) avoids URL/slug headaches when building in Jekyll or Hugo.







----



### Example Layout Structure

Plaintext

```
web-development/
└── frontend/
    └── css/
        ├── index.md            <-- Full YAML + Official Resources + CUBE + links to tutorials
        └── tutorials/
            ├── 01-box-model.md <-- Minimal YAML (if using Jekyll) or plain Markdown (MarkEdit/GitHub)
            └── 02-flexbox-grid.md
```





## Tutorials (Living Section)

* [01 — Box Model, Flow & Sizing](./tutorials/01-box-model.md) — `border-box`, flow spacing, and sizing rules
* [02 — Flexbox & CSS Grid in Practice](./tutorials/02-flexbox-grid.md) — choosing layout tools and alignment patterns
* [03 — CUBE Card Component](./tutorials/03-cube-card.md) — Composition, Utilities, Blocks, and Exceptions in action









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
