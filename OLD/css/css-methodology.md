---
title: "CSS — Core Styling & Architecture"
---
# <img src="../../assets/images/logo.svg" alt="CSS Logo" width="24" align="left" style="margin-right: 10px; margin-top: 3px;" /> Methodology — CUBE CSS

[← Back to CSS Hub](./index-css.md)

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
