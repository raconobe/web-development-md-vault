---
title: "CSS — Core Styling & Architecture"
---

# <img src="../../assets/images/logo.svg" alt="CSS Logo" width="24" align="left" style="margin-right: 10px; margin-top: 3px;" /> Tutorials — CSS Living Log

[← Back to CSS Hub](./index-css.md)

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
