## 📜 Table of Contents

- [⚙️ Official Documentation](#official-documentation)
  - [Executing JavaScript Code](#executing-javascript-code)
  - [Core Language & Runtime Overview](#core-language--runtime-overview)
- [✨ Core Language Concepts](#core-language-concepts)
  - [Some Basic Types & Values](#some-basic-types--values)
  - [Categories of Data Types](#categories-of-data-types)
  - [Why Data Behavior Matters](#why-data-behavior-matters)
  - [Code Examples on Values](#code-examples-on-values)
  - [Where to Apply Core Concepts](#where-to-apply-core-concepts)
- [📚 Methodology & Workflows](#methodology--workflows)
  - [Study & Practice Routine](#study--practice-routine)
  - [Understanding Closures & Scope](#understanding-closures--scope)
  - [Credits and Acknowledgements](#credits-and-acknowledgements)

---

## ⚙️ Official Documentation

### Executing JavaScript Code

Run JavaScript in a browser console, Node.js, or Deno depending on your target environment:

```bash
node app.js
```

This runs the script directly in Node.js without a separate compile step.

### Core Language & Runtime Overview

Reference primary specifications and official guides:

- [MDN JavaScript Guide](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Guide)

- [ECMAScript Specification (TC39)](https://tc39.es/ecma262/)

## ✨ Core Language Concepts

### Some Basic Types & Values

JavaScript includes primitive types (`string`, `number`, `boolean`, `undefined`, `null`, `symbol`, `bigint`) and object types.

### Categories of Data Types

Separate primitives (copied by value) from objects, arrays, and functions (referenced).

### Why Data Behavior Matters

Knowing value vs. reference semantics prevents accidental mutations in state and arrays.

### Code Examples on Values

JavaScript

```
const title = "JS Index";
const tags = ["docs", "tutorials"];
```

### Where to Apply Core Concepts

Use these patterns in DOM scripts, API clients, and small utility modules.

## 📚 Methodology & Workflows

### Study & Practice Routine

1. Read the official docs for the concept.

2. Build a small isolated example.

3. Save the link and key takeaway in `Index_js.md`.

### Understanding Closures & Scope

Trace lexical scope and block scoping (`let` and `const`) before writing async callbacks.

### Credits and Acknowledgements

List tutorial creators, documentation sources, and YouTube channels referenced in your notes.



```
---

### Quick Checklist for Editing in MarkText / GitHub

- Use **2 spaces** (`  - `) for level 2, **4 spaces** (`    - `) for level 3, and **6 spaces** (`      - `) for level 4.
- Keep every link formatted strictly as `[Link Text](#heading-slug)` with no spaces between `]` and `(`.
- If a heading has punctuation like `&`, GitHub slugs collapse spaces and drop `&` (for example, `## Core Language & Runtime Overview` becomes `#core-language--runtime-overview` or `#core-language-runtime-overview` depending on the renderer—click the link in preview/GitHub once to verify).

<ElicitationsGroup message="How would you like to continue with your Markdown index?">
  <Elicitation label="Add YouTube & tutorial links" query="Add a curated list of JavaScript tutorial links, official documentation links, and YouTube videos to my Index_js.md example."/>
  <Elicitation label="Fix 3rd & 4th TOC levels" query="Show an example of a 4-level nested Markdown Table of Contents with exact spacing."/>
  <Elicitation label="Check MarkText anchor behavior" query="Why do anchor links sometimes behave differently in MarkText compared to GitHub?"/>
</ElicitationsGroup>

<FollowUp label="Want me to populate this structure with specific JavaScript tutorial and YouTube links?" query="Populate this Index_js.md structure with official JavaScript documentation links, methodology notes, and YouTube tutorial links."/>
```




