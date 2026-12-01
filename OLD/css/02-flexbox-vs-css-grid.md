---
layout: page
title: Flexbox vs. CSS Grid
---

Updated: 2026-11-30

Goal: Choose between content-driven 1D alignment and track-driven 2D layout.

css
/* 1D wrapping cluster (Flexbox) */
.cluster {
  display: flex;
  flex-wrap: wrap;
  gap: var(--space-s, 0.75rem);
  align-items: center;
}

CSS


```
/* 2D responsive grid (CSS Grid) */
.grid-auto {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(min(16rem, 100%), 1fr));
  gap: var(--space-m, 1rem);
}
```

Key Takeaway: Use Flexbox when items determine their own width; use Grid when the layout defines the tracks.

