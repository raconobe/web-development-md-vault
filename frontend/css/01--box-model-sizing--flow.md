---
title: "CSS — Core Styling & Architecture"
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

- **Key Takeaway:** Using `border-box` globally and `.flow` for vertical spacing eliminates collapsing-margin surprises.
