---
title: "CSS — Core Styling & Architecture"
---

Updated: 2026-11-30

Goal: Combine Composition, Utilities, a Block, and a data-* Exception in one minimal component.

HTML
<article class="card flow" data-variant="featured">
  <h3 class="card__title">CUBE Pattern</h3>
  <p>Composition handles spacing; the block handles card chrome.</p>
</article>
CSS
.card {
  padding: var(--space-m, 1.25rem);
  border: 1px solid var(--border-subtle, #334155);
  border-radius: 0.5rem;
}

.card[data-variant="featured"] {
  border-color: var(--accent, #6366f1);
}
Key Takeaway: Keeping .flow separate from .card lets you reuse the spacing utility anywhere without coupling it to the card component.


---

### Verification Steps
1. Create the three new files (`official-resources.md`, `methodology.md`, `tutorials.md`) inside `web-development/frontend/css/` alongside `index.md`.
2. Open `index.md` in MarkEdit and verify that the CSS logo renders inline at the top and all three relative links (`./official-resources.md`, `./methodology.md`, `./tutorials.md`) open their respective files.
3. Click the `[← Back to CSS Hub](./index-css.md)` link inside each sub-file to confirm round-trip navigation works cleanly.