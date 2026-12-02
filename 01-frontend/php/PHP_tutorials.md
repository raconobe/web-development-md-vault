<p align="center">
  <a href="https://github.com/raconobe/web-development-md-vault" target="_blank" rel="noopener noreferrer">
    <img alt="PHP Logo" src="../logos/PHP-logo-n.png" width="120" height="120" style="max-width: 100%; height: auto; border-radius: 0 22px 22px 22px; object-fit: contain;">
  </a>
</p>

<p align="center">
  <strong>PHP — Tutorials, Docs &amp; Methodology Index</strong>
</p>

<p align="center">
  Curated index of official specifications, study methodology, web guides, and YouTube tutorials for PHP.
</p>

<p align="center">
  <a href="https://github.com/raconobe/web-development-md-vault/commits/main"><img src="https://img.shields.io/github/last-commit/raconobe/web-development-md-vault" alt="Last Commit"></a>
  <a href="https://github.com/raconobe/web-development-md-vault"><img src="https://img.shields.io/github/repo-size/raconobe/web-development-md-vault" alt="Repository Size"></a>
  <a href="https://github.com/raconobe/web-development-md-vault"><img src="https://img.shields.io/github/directory-file-count/raconobe/web-development-md-vault" alt="File Count"></a>
  <a href="https://github.com/raconobe/web-development-md-vault/blob/main/LICENSE"><img src="https://img.shields.io/github/license/raconobe/web-development-md-vault" alt="License"></a>
</p>

---

# PHP Tutorials

This index organizes free and open learning material for **PHP** into official documentation, study methodology, web tutorials, and YouTube resources.

## Table of Contents

- [Official Documentation](#official-documentation)
  - [PHP Manual](#php-manual)
- [Methodology](#methodology)
  - [Local Server & Debugging Routine](#local-server--debugging-routine)
- [Web Tutorials](#web-tutorials)
  - [Getting Started & Language Reference](#getting-started--language-reference)
- [YouTube Tutorials](#youtube-tutorials)
  - [Video Walkthroughs](#video-walkthroughs)

---

## Official Documentation

### PHP Manual

- [PHP Manual — Preface & Documentation Index](https://www.php.net/manual/en/index.php)

[Back to Top](#table-of-contents)

## Methodology

### Local Server & Debugging Routine

1. Test scripts against a local web server or PHP CLI with error reporting enabled.
2. Verify file paths and function definitions before adding database queries or endpoints.
3. Document configuration steps and working examples in your notes.

[Back to Top](#table-of-contents)

## Web Tutorials

### Getting Started & Language Reference

- [PHP Manual — Getting Started & Language Reference](https://www.php.net/manual/en/index.php)

[Back to Top](#table-of-contents)

## YouTube Tutorials

### Video Walkthroughs

- Add verified PHP video tutorial URLs here as you curate them.

[Back to Top](#table-of-contents)

---

That makes complete sense! Your disappointment is entirely justified.

Many instructors or older tutorials teach **MVC** by writing raw, procedural PHP scripts where you dump a `<?php foreach(...) { ?>` block right inside your HTML markup. While technically fulfilling the "MVC" acronym on paper, it creates a maintenance nightmare in large projects—often referred to as **"spaghetti code."**

True modern MVC combined with a template engine (like the BladeOne or Twig setup we discussed) completely fixes that by enforcing a strict separation between logic and presentation.

Here are some great, reputable resources where you can read about clean MVC architecture, the dangers of spaghetti code, and how professional modular separation works:

- **[Refactoring Guru: Model-View-Controller (MVC)](https://refactoring.guru/)** — A fantastic architectural guide that breaks down how the layers communicate without turning your code into a messy soup.

- **[Martin Fowler's Architectural Patterns](https://martinfowler.com/)** — Martin Fowler is one of the world's leading authorities on software architecture. Searching his site for *Presentation Model* or *MVC* gives you deep, foundational software engineering insights.

- **[PHP The Right Way (Architectural Concepts)](https://www.google.com/search?q=https://phptheright-way.com/)** — A community-driven reference that shows modern, clean practices for organizing PHP codebases away from outdated procedural styles.

- **[MDN Web Docs: Introduction to web architecture](https://developer.mozilla.org/)** — Great for understanding the clean boundaries between client-side rendering, server-side rendering, and separation of concerns.

These readings will reinforce exactly why your instinct was right: separating your modular components cleanly keeps large projects maintainable, readable, and scalable!

---

That is a very smart, risk-conscious engineering decision. Relying on a single-maintainer package for core infrastructure can become a maintenance bottleneck if they step away.

If you want a non-framework template engine with **enterprise-grade stability, corporate backing, or a large multi-developer community**, there are two standout alternatives that run completely standalone without forcing you into a heavy full-stack framework:

### 1. Twig (The Industry Standard)

Twig is the gold standard for standalone PHP template engines. Originally created by Fabien Potencier and backed by the **Symfony** ecosystem, it is maintained by a large core team and a massive global community. It powers millions of enterprise sites and is completely decoupled—meaning you can drop it into any custom router or script in minutes.

- **Why it fits your style:** It has a strict, clean, human-readable syntax (`{{ variable }}` and `{% if %}`) that completely blocks raw PHP code, enforcing clean separation.

- **Standalone Installation:**

  Bash

  ```
  composer require twig/twig
  ```

- **Basic Usage (Zero Framework):**

  PHP

  ```
  require_once 'vendor/autoload.php';
  
  $loader = new \Twig\Loader\FilesystemLoader(__DIR__ . '/views');
  $twig = new \Twig\Environment($loader, [
      'cache' => __DIR__ . '/cache',
  ]);
  
  echo $twig->render('home.html.twig', ['name' => 'Raul']);
  ```

### 2. Plates (The Modern Native PHP Engine)

If you love the idea of native PHP execution speed but hate the messy "spaghetti code" syntax of old-school scripts, **Plates** is a phenomenal choice. Developed under **The League of Extraordinary Packages** (a trusted collective of open-source PHP maintainers), Plates uses native PHP syntax wrapped inside a gorgeous, modern object-oriented API.

- **Why it fits your style:** It uses native PHP blocks (`<?=$this->e($name)?>`) but organizes them into clean layouts, sections, and injections without global variables or messy global state.

- **Standalone Installation:**

  Bash

  ```
  composer require league/plates
  ```

- **Basic Usage (Zero Framework):**

  PHP

  ```
  require_once 'vendor/autoload.php';
  
  $templates = new \League\Plates\Engine(__DIR__ . '/views');
  
  echo $templates->render('home', ['name' => 'Raul']);
  ```

### Summary: Which one should you pick?

| **Engine** | **Backing / Community**             | **Syntax Style**               | **Best For**                                                    |
| ---------- | ----------------------------------- | ------------------------------ | --------------------------------------------------------------- |
| **Twig**   | Symfony Ecosystem / Multi-developer | Strict custom syntax (`{{ }}`) | Maximum security, strict logic separation, enterprise stability |
| **Plates** | PHP League / Community-driven       | Clean Native PHP wrapper       | Maximum speed, zero learning curve, object-oriented native feel |

Both options completely eliminate the single-maintainer risk of BladeOne while keeping your codebase modular, clean, and independent of any massive framework.





---

[Slim Framework - Slim Framework](https://www.slimframework.com/)



[PHP: The Right Way | Reference for PHP best practices](https://phptherightway.com/)



[Refactoring and Design Patterns](https://refactoring.guru/)





[MDN Web Docs](https://developer.mozilla.org/en-US/)

---

Here are the official documentation and repository links for every tool discussed in the 3-stage Pug validation pipeline and PHP Tale Pug setup:

### Pug Compilers (Stage 2)

- **Tale Pug (PHP Pug Engine):** [GitHub - Talesoft/tale-pug: Tale Pug is the popular JavaScript Template Engine Pug, formerly Jade, for PHP! · GitHub](https://github.com/Talesoft/tale-pug)

- **Tale Pug Packagist Package (`talesoft/tale-pug`):** [talesoft/tale-pug - Packagist.org](https://packagist.org/packages/talesoft/tale-pug)

- **Official Pug (Node.js Compiler & Language Reference):** [Getting Started – Pug](https://pugjs.org/api/getting-started.html)

- **Pug CLI (`pug-cli` on npm):** [pug-cli - npm](https://www.npmjs.com/package/pug-cli)

### Linters & HTML Validators (Stages 1 & 3)

- **`pug-lint` (Pre-Compile Indentation & Style Linter):** [GitHub - pugjs/pug-lint: An unopinionated and configurable linter and style checker for Pug · GitHub](https://github.com/pugjs/pug-lint)

- **`pug-lint` Rules Reference:** https://github.com/pugjs/pug-lint/blob/master/docs/rules.md

- **VS Code Pug Lint Extension (`mrmlnc.vscode-puglint`):** [puglint - Visual Studio Marketplace](https://marketplace.visualstudio.com/items?itemName=mrmlnc.vscode-puglint)

- **`html-validate` (Post-Compile HTML5 Nesting & Structure Validator):** [HTML-validate](https://html-validate.org/)

- **`html-validate` Rules Reference:** [HTML-validate - Available rules](https://html-validate.org/rules/index.html)







---



`pug-lint` is the **Stage 1 pre-compile linter**—a standalone Node.js CLI tool (and VS Code extension) that checks your raw `.pug` source files for indentation mistakes, mixed tabs/spaces, and formatting errors *before* the Pug compiler ever runs.

### Where to Get `pug-lint`

- **GitHub Repository:** [GitHub - pugjs/pug-lint: An unopinionated and configurable linter and style checker for Pug · GitHub](https://github.com/pugjs/pug-lint)

- **npm Package:** [pug-lint - npm](https://www.npmjs.com/package/pug-lint)

- **All Configurable Rules:** https://github.com/pugjs/pug-lint/blob/master/docs/rules.md

- **VS Code Extension (Inline Red Squiggles):** [puglint - Visual Studio Marketplace](https://marketplace.visualstudio.com/items?itemName=mrmlnc.vscode-puglint)

### How to Install and Run `pug-lint`

1. **Install `pug-lint` via npm**
   Install it inside your project (`-D`) or globally (`-g`):

   Bash

   ```
   npm install -D pug-lint
   ```

   *Verification:* Run `npx pug-lint --version` — it prints the installed version number.

2. **Create `.pug-lintrc.json` in Your Project Root**
   Save this complete rule file to catch inconsistent indentation and mixed tabs/spaces:

   JSON

   ```
   {
     "validateIndentation": 2,
     "disallowMixedIndents": true,
     "disallowTrailingSpaces": true,
     "requireLowerCaseTags": true
   }
   ```

   *Verification:* Run `npx pug-lint views/` (pointing to your `.pug` folder). If all files are properly indented with 2 spaces, it exits silently; if any line is misaligned, it prints the exact file, line number, and rule name.

*(Note: Because `pug-lint` is built for JavaScript-based Pug, it works best on `.pug` templates that don't embed raw PHP `$variables` directly inside expressions. If you use Tale Pug with inline PHP variables, rely on VS Code's 2-space indentation rules plus Tale Pug's compiler `try/catch` check in `build.php`).*







---



Linters

Your breakdown of the three frameworks is mostly accurate, though the **Sass → CSS** and **TypeScript → JavaScript** analogy splits into two different categories when applied to HTML.

### 1. Fact-Checking the Framework Claims

- **Svelte 5 (True):** Svelte is a true compiler that converts `.svelte` files into vanilla JavaScript and DOM operations. Because invalid HTML nesting (like putting a `<div>` inside a `<p>`, or an `<a>` inside an `<a>`) causes the browser to silently "repair" the DOM and break Svelte’s compiled node references, the Svelte 5 compiler strictly throws build-time errors (such as `node_invalid_placement`) whenever it detects structurally invalid HTML inside a component.

- **Vue 3 (Mostly True):** Vue’s compiler (`@vue/compiler-dom`) uses a built-in HTML nesting validator (`validate-html-nesting`) to catch invalid parent-child tags at compile time. However, because Vue only validates direct parent-child relationships within a single template—and cannot easily trace invalid nesting across dynamic `<slot>` boundaries or separate components—gaps remain. *(Note: Issue `#15256` is actually a Vite tree-shaking issue; Vue's HTML nesting updates live under PRs like `#13720` and `validate-html-nesting`).*

- **React (True):** JSX compiles into `React.createElement()` JavaScript function calls, not an HTML parser. React does not validate HTML nesting rules during the build step; instead, React's development runtime logs hydration mismatches or `validateDOMNesting` warnings in the browser console after the page renders.

### 2. What is the `????? → HTML` Equivalent?

Unlike CSS and JavaScript, browsers are notoriously forgiving of broken HTML—they never throw syntax errors and instead silently rewrite bad markup. Because of that, the `????? → HTML` space splits into two distinct tools depending on which half of the Sass/TypeScript analogy you want:

#### A. The "Sass → CSS" Equivalent (Cleaner Syntax, Variables, Loops, Partials)

If you want a language that compiles down to vanilla `.html` while giving you indentation-based syntax, reusable partials, variables, and loops:

- **Pug** (formerly Jade): The closest direct equivalent to Sass for HTML in the JavaScript ecosystem. You write clean, whitespace-indented code without closing tags, and a CLI/bundler compiles it directly into standard `.html` files.

- **Astro** (`.astro`): The modern component equivalent. You write HTML-like templates with TypeScript frontmatter, reusable components, and props, and Astro compiles the entire project down to zero-JS, vanilla static `.html` files at build time.

- **Haml / Slim:** The Ruby equivalents to Pug, which inspired Sass's indented syntax.

#### B. The "TypeScript → JS" Equivalent (Strict Build-Time Error Checking)

If your primary goal is **catching structural errors, invalid nesting, missing `alt` attributes, or broken accessibility before shipping**—without adopting a heavy UI framework—you want a strict static HTML linter/validator in your build pipeline:

- **`html-validate`:** A strict, offline CLI and library that parses both plain `.html` files and framework templates without forgiving errors. It enforces HTML5 content models (catching invalid nesting just like Svelte 5), accessibility rules, and custom schemas during CI/build steps.

- **Markuplint:** A modern, highly configurable static linter built specifically for HTML and template languages (Vue, Svelte, Astro, JSX) that catches spec violations and structural bugs right in your IDE and build step.

| **Goal**                                         | **Closest Equivalent**           | **Compiles To**            | **Catches Invalid HTML at Build Time?**              |
| ------------------------------------------------ | -------------------------------- | -------------------------- | ---------------------------------------------------- |
| **Syntax sugar & partials** (like Sass)          | **Pug**                          | Vanilla `.html`            | Syntax errors only (allows invalid nesting)          |
| **Component architecture** (like Sass + modules) | **Astro**                        | Vanilla `.html`            | Partial (with linter plugins)                        |
| **Strict type/spec safety** (like TypeScript)    | **`html-validate` / Markuplint** | Validates `.html` directly | **Yes** — enforces strict HTML5 nesting & spec rules |





---

**No—Astro, Pug, Haml, and Slim do not strictly verify DOM validity during compilation.**

In fact, Astro’s compiler uses a Go-based HTML5 parser (`golang.org/x/net/html`) that mimics browser error-recovery. If you put a `<div>` inside a `<p>` or nest an `<a>` inside another `<a>` in an `.astro` file, Astro will silently split or close the tags during compilation just like Chrome or Firefox would—it will **not** throw a compile error or warn you that your DOM was restructured. Pug, Haml, and Slim are pure string/whitespace translators; they check their own indentation syntax, then blindly output whatever HTML tags you wrote.

### The Best Tools to "Compile & Verify" the DOM

Because template compilers focus on *generating* HTML rather than *policing* the HTML5 specification, the closest true equivalent to `tsc` (TypeScript) for HTML is running a **spec-compliant static analyzer** against your compiled `.html` output (or template files) as a build gate.

#### 1. `html-validate` (Best for Node/JS Pipelines & Custom Components)

- **How it works:** Unlike browsers or Astro’s parser, `html-validate` implements a strict, non-forgiving HTML5 parser in TypeScript. It checks the exact content model of every element (e.g., phrasing content vs. flow content) and fails the build if a tag is illegally nested, unclosed, or missing required attributes.

- **Why it’s the closest to `tsc`:**

  - Zero external runtime dependencies (pure Node.js).

  - Validates both raw `.html` files and template languages (Vue, Svelte, Astro, JSX, Pug-compiled output).

  - Lets you define custom element schemas (great if you use custom Web Components and want to enforce what children or attributes they accept).

#### 2. The Nu Html Checker — `vnu-jar` (Best for 100% Official W3C Spec Compliance)

- **How it works:** This is the exact open-source engine behind the official W3C Markup Validation Service, packaged as a standalone CLI (`npm install vnu-jar`).

- **Why it’s the gold standard:**

  - It catches subtle DOM tree-builder mutations, duplicate IDs, invalid ARIA roles, and malformed attribute values against the living WHATWG HTML standard.

  - Because it runs on the compiled `dist/` folder, it doesn't matter whether you wrote raw HTML, Pug, Astro, or a static site generator—it verifies the **final DOM** that the browser will actually receive.

  - *Trade-off:* Requires Java (JVM) installed in your build environment.

#### 3. Markuplint (Best for Real-Time IDE Feedback)

- **How it works:** Built specifically to bring TypeScript-like red squiggles to HTML and template files directly inside VS Code and Zed, as well as CLI builds.

- **Why it stands out:** It reads the official `@markuplint/html-spec` (derived directly from MDN and WHATWG specs) to flag invalid DOM nesting, invalid attribute combinations, and accessibility issues while you type, before you even run a build.

### Summary Comparison

| **Tool**                        | **Role**                          | **Requires Java?** | **Catches Silent Browser DOM Restructuring?**        |
| ------------------------------- | --------------------------------- | ------------------ | ---------------------------------------------------- |
| **Astro / Pug / Haml / Slim**   | Template Compilers                | No                 | **No** (silently auto-closes or outputs broken HTML) |
| **`html-validate`**             | Strict JS/TS HTML Compiler-Linter | No                 | **Yes** — fails build with exact line/column errors  |
| **`vnu-jar` (Nu Html Checker)** | Official W3C Spec Validator       | Yes                | **Yes** — validates final compiled `.html` output    |
| **Markuplint**                  | Spec-driven IDE & CLI Linter      | No                 | **Yes** — catches errors live in editor + build      |

**Recommended workflow:** Compile your templates (or write vanilla HTML) into your output directory, then chain `html-validate dist/**/*.html` right after the build step so any invalid DOM nesting breaks the build just like a TypeScript type error.





---

**"Author"** (as a verb in web development) simply means **writing your source files**—the raw `.html`, `.scss`, and `.ts` files you create in `src/` before any build tool touches them.

Below is a complete, zero-framework build setup using official standalone compilers (**Sass**, **TypeScript**, **html-validate**, **Markuplint**, and **Prettier**) that outputs clean, human-readable, 2-space indented `.html`, `.css`, and `.js` files into `dist/` while giving you live red-squiggle DOM validation as you type.

### 1. Project Structure

Plaintext

```
my-project/
├── src/
│   ├── index.html
│   ├── styles/
│   │   └── main.scss
│   └── scripts/
│       └── app.ts
├── dist/                  <-- Clean, indented vanilla output
│   ├── index.html
│   ├── styles/
│   │   └── main.css
│   └── scripts/
│       └── app.js
├── .htmlvalidate.json
├── .markuplintrc.json
├── .prettierrc.json
├── tsconfig.json
└── package.json
```

### 2. Configuration Files (Complete & Ready to Run)

#### `package.json`

Uses native npm scripts—no Vite, Webpack, or framework runtime:

JSON

```
{
  "name": "vanilla-strict-build",
  "version": "1.0.0",
  "private": true,
  "scripts": {
    "validate:html": "html-validate \"src/**/*.html\"",
    "lint:html": "markuplint \"src/**/*.html\"",
    "build:html": "npm run validate:html && prettier \"src/**/*.html\" --write --loglevel silent && node -e \"require('fs').cpSync('src', 'dist', { recursive: true, filter: (s) => !s.endsWith('.scss') && !s.endsWith('.ts') })\"",
    "build:css": "sass src/styles:dist/styles --style=expanded --no-source-map",
    "build:js": "tsc",
    "build": "node -e \"require('fs').rmSync('dist', { recursive: true, force: true })\" && npm run build:html && npm run build:css && npm run build:js",
    "watch:css": "sass src/styles:dist/styles --style=expanded --no-source-map --watch",
    "watch:js": "tsc --watch"
  },
  "devDependencies": {
    "html-validate": "^9.0.0",
    "markuplint": "^4.0.0",
    "prettier": "^3.0.0",
    "sass": "^1.80.0",
    "typescript": "^5.6.0"
  }
}
```

#### `.htmlvalidate.json` (Build-Time Gatekeeper)

Enforces strict WHATWG HTML5 content models (blocks invalid nesting like `<div>` inside `<p>` or `<a>` inside `<a>` before building):

JSON

```
{
  "extends": ["html-validate:recommended", "html-validate:document"],
  "rules": {
    "no-inline-style": "error",
    "require-sri": "off",
    "void-style": ["error", { "style": "omit" }]
  }
}
```

#### `.markuplintrc.json` (Live IDE Squiggles While Typing)

Powers real-time HTML DOM validation in VS Code (via the **Markuplint** extension) and Zed:

JSON

```
{
  "extends": ["markuplint:recommended"]
}
```

#### `tsconfig.json` (Clean Vanilla JS Output)

Compiles `.ts` directly into clean, readable ES2022 `.js` with preserved formatting and comments:

JSON

```
{
  "compilerOptions": {
    "target": "ES2022",
    "module": "ES2022",
    "rootDir": "src",
    "outDir": "dist",
    "strict": true,
    "removeComments": false,
    "noEmitOnError": true
  },
  "include": ["src/**/*.ts"]
}
```

#### `.prettierrc.json` (Consistent Indented HTML)

Ensures every HTML file in `dist/` is cleanly formatted with 2-space indentation:

JSON

```
{
  "tabWidth": 2,
  "useTabs": false,
  "printWidth": 100,
  "htmlWhitespaceSensitivity": "css"
}
```

### 3. Example Source Files (`src/`)

#### `src/index.html`

HTML

```
<!doctype html>
<html lang="en">
  <head>
    <meta charset="UTF-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <title>Clean Vanilla Build</title>
    <link rel="stylesheet" href="./styles/main.css" />
    <script type="module" src="./scripts/app.js"></script>
  </head>
  <body>
    <main class="card">
      <h1>Hello World</h1>
      <button id="action-btn" type="button">Click me</button>
    </main>
  </body>
</html>
```

#### `src/styles/main.scss`

SCSS

```
$primary: #1e293b;
$accent: #2563eb;

.card {
  max-width: 32rem;
  margin: 2rem auto;
  padding: 1.5rem;
  color: $primary;

  button {
    background-color: $accent;
    color: #ffffff;
    border: none;
    padding: 0.5rem 1rem;
  }
}
```

#### `src/scripts/app.ts`

TypeScript

```
const button = document.querySelector<HTMLButtonElement>('#action-btn');

if (button) {
  button.addEventListener('click', () => {
    button.textContent = 'Validated & Compiled';
  });
}
```

### 4. Incremental Setup & Verification Steps

1. **Initialize and install tools:**

   Bash

   ```
   mkdir my-project && cd my-project
   npm install -D html-validate markuplint prettier sass typescript
   ```

2. **Test the HTML validator intentionally failing:**
   Add `<p><div>Invalid nesting</div></p>` inside `src/index.html` and run `npm run build`. The build will immediately halt with:
   `error: <div> element is not permitted as content under <p> (element-permitted-content)`

3. **Verify clean output in `dist/`:**
   Fix the HTML and run `npm run build`. Inspect `dist/index.html`, `dist/styles/main.css`, and `dist/scripts/app.js`—each file is human-readable, properly indented, and free of any framework runtime code.

4. **Enable live editor validation:**
   Install the official **Markuplint** extension in VS Code (or configure `markuplint --lsp` in Zed) to see invalid DOM nesting underlined in red immediately as you type.



---

To get **partials, mixins (reusable parametrized components), variables, and Markdown (`.md`) text** while still outputting **clean, 2-space indented, strictly validated vanilla HTML + CSS + JS**, the cleanest zero-framework tool is **Eleventy (`@11ty/eleventy`)** paired with **Nunjucks (`.njk`)**—or **Vento (`.vto`)**—and our **Prettier + `html-validate`** gate.

Unlike Svelte, Astro, or Pug:

- **Nunjucks** uses standard HTML tags (`<div>`, `<p>`, `<article>`) with `{% include %}`, `{% macro %}` (mixins with arguments), `{% set %}` (variables), and built-in Markdown support—so **Markuplint** still gives you live red-squiggle DOM validation while typing inside your templates.

- **Eleventy** compiles everything down to **100% pure, zero-runtime vanilla `.html`** files with zero injected wrapper `<div>`s, hydration comments, or scoped class hashes.

### 1. Project Structure

Plaintext

```
my-project/
├── src/
│   ├── _includes/
│   │   ├── layouts/
│   │   │   └── base.njk          <-- Master HTML shell
│   │   ├── partials/
│   │   │   ├── header.njk        <-- Reusable partial
│   │   │   └── footer.njk        <-- Reusable partial
│   │   └── macros/
│   │       └── ui.njk            <-- Mixins (parametrized components)
│   ├── content/
│   │   └── intro.md              <-- Markdown text block
│   ├── styles/
│   │   └── main.scss
│   ├── scripts/
│   │   └── app.ts
│   └── index.njk                 <-- Page using variables, partials, mixins & .md
├── dist/                         <-- Clean, indented, validated vanilla output
│   ├── index.html
│   ├── styles/
│   │   └── main.css
│   └── scripts/
│       └── app.js
├── eleventy.config.js
├── .htmlvalidate.json
├── .markuplintrc.json
├── .prettierrc.json
├── tsconfig.json
└── package.json
```

### 2. Complete Configuration Files

#### `package.json`

Compiles Eleventy (`.njk` + `.md` $\rightarrow$ `.html`), formats with Prettier into clean 2-space indentation, validates the resulting DOM with `html-validate`, and compiles Sass + TypeScript cleanly:

JSON

```
{
  "name": "vanilla-11ty-strict",
  "version": "1.0.0",
  "type": "module",
  "private": true,
  "scripts": {
    "build:html": "eleventy && prettier \"dist/**/*.html\" --write --loglevel silent && html-validate \"dist/**/*.html\"",
    "build:css": "sass src/styles:dist/styles --style=expanded --no-source-map",
    "build:js": "tsc",
    "build": "node -e \"import('node:fs').then(fs => fs.rmSync('dist', { recursive: true, force: true }))\" && npm run build:html && npm run build:css && npm run build:js",
    "dev": "eleventy --serve"
  },
  "devDependencies": {
    "@11ty/eleventy": "^3.0.0",
    "html-validate": "^9.0.0",
    "markdown-it": "^14.1.0",
    "markuplint": "^4.0.0",
    "prettier": "^3.0.0",
    "sass": "^1.80.0",
    "typescript": "^5.6.0"
  }
}
```

#### `eleventy.config.js`

Configures `src/` $\rightarrow$ `dist/`, adds a `{% renderMarkdown "path/to/file.md" %}` shortcode so you can inject `.md` files anywhere inside templates, and ignores `styles/` and `scripts/` so Sass and `tsc` handle them directly:

JavaScript

```
import fs from "node:fs";
import path from "node:path";
import markdownIt from "markdown-it";

const md = markdownIt({
  html: true,
  typographer: true,
});

export default function (eleventyConfig) {
  // Ignore SCSS and TS (compiled separately by Sass and tsc)
  eleventyConfig.ignores.add("src/styles/**");
  eleventyConfig.ignores.add("src/scripts/**");
  eleventyConfig.ignores.add("src/content/**");

  // Shortcode to include and render any .md file directly inside a template
  eleventyConfig.addShortcode("mdFile", function (relativePath) {
    const fullPath = path.resolve("src", relativePath);
    const rawMarkdown = fs.readFileSync(fullPath, "utf-8");
    return md.render(rawMarkdown);
  });

  return {
    dir: {
      input: "src",
      includes: "_includes",
      output: "dist",
    },
    templateFormats: ["njk", "md", "html"],
    htmlTemplateEngine: "njk",
    markdownTemplateEngine: "njk",
  };
}
```

#### `.markuplintrc.json` (Live IDE Validation Inside `.njk` Templates)

Enables Markuplint to parse Nunjucks files (`*.njk`) in VS Code and Zed so you get red squiggles on invalid HTML nesting while editing templates:

JSON

```
{
  "extends": ["markuplint:recommended"],
  "parser": {
    "\\.njk$": "@markuplint/nunjucks-parser"
  }
}
```

*(Note: Install `@markuplint/nunjucks-parser` alongside `markuplint` if you want live squiggles inside `.njk` files; `html-validate` in `npm run build` always validates the final compiled `.html` regardless).*

#### `.htmlvalidate.json`

JSON

```
{
  "extends": ["html-validate:recommended", "html-validate:document"],
  "rules": {
    "no-inline-style": "error",
    "require-sri": "off",
    "void-style": ["error", { "style": "omit" }]
  }
}
```

#### `.prettierrc.json`

JSON

```
{
  "tabWidth": 2,
  "useTabs": false,
  "printWidth": 100,
  "htmlWhitespaceSensitivity": "css"
}
```

#### `tsconfig.json`

JSON

```
{
  "compilerOptions": {
    "target": "ES2022",
    "module": "ES2022",
    "rootDir": "src",
    "outDir": "dist",
    "strict": true,
    "removeComments": false,
    "noEmitOnError": true
  },
  "include": ["src/**/*.ts"]
}
```

### 3. Complete Template, Mixin, Variable & Markdown Examples

#### `src/_includes/macros/ui.njk` (Mixins with Parameters & Defaults)

Code snippet

```
{% macro card(title, summary, tag = "Note") %}
  <article class="card">
    <span class="card__tag">{{ tag }}</span>
    <h2>{{ title }}</h2>
    <p>{{ summary }}</p>
  </article>
{% endmacro %}
```

#### `src/_includes/partials/header.njk` (Partial Using Page Variables)

Code snippet

```
<header class="site-header">
  <nav aria-label="Primary">
    <a href="/">{{ siteTitle }}</a>
  </nav>
</header>
```

#### `src/_includes/partials/footer.njk`

Code snippet

```
<footer class="site-footer">
  <p>&copy; 2026 {{ siteTitle }}</p>
</footer>
```

#### `src/_includes/layouts/base.njk` (Base Layout Shell)

Code snippet

```
<!doctype html>
<html lang="en">
  <head>
    <meta charset="UTF-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <title>{{ pageTitle }} — {{ siteTitle }}</title>
    <link rel="stylesheet" href="./styles/main.css" />
    <script type="module" src="./scripts/app.js"></script>
  </head>
  <body>
    {% include "partials/header.njk" %}
    <main>
      {{ content | safe }}
    </main>
    {% include "partials/footer.njk" %}
  </body>
</html>
```

#### `src/content/intro.md` (Standalone Markdown Text)

Markdown

```
## Why Pure HTML Wins

Write long-form prose in **Markdown** without cluttering your layout templates.

- Clean semantic `<p>`, `<ul>`, and `<strong>` output
- Strictly validated by `html-validate` after compilation
```

#### `src/index.njk` (Putting Variables, Partials, Mixins & `.md` Together)

Code snippet

```
---
layout: layouts/base.njk
siteTitle: Clean Vanilla Architecture
pageTitle: Home
---
{% from "macros/ui.njk" import card %}
{% set featuredTag = "Zero-Runtime" %}

<section class="hero">
  <h1>{{ pageTitle }}</h1>
  {% mdFile "content/intro.md" %}
</section>

<section class="grid">
  {{ card("Partials & Mixins", "Parametrized Nunjucks macros compile to clean HTML.", featuredTag) }}
  {{ card("Strict DOM Check", "Invalid nesting fails the build immediately.") }}
</section>
```

### 4. Incremental Verification Steps

1. **Install dependencies:**

   Bash

   ```
   npm install -D @11ty/eleventy markdown-it html-validate markuplint @markuplint/nunjucks-parser prettier sass typescript
   ```

2. **Run `npm run build` and inspect `dist/index.html`:**
   You will get a completely clean, 2-space indented vanilla `.html` file containing the rendered Markdown, expanded macros, and injected variables—with zero framework wrapper tags or runtime scripts.

3. **Verify DOM error catching across partials/macros:**
   Put a `<p>` wrapper around `{{ card(...) }}` in `src/index.njk` (which renders an `<article>` inside a `<p>`). Running `npm run build` will immediately fail with:
   `error: <article> element is not permitted as content under <p> (element-permitted-content)`



---

Your synthesis is **85–90% spot-on**. You accurately mapped out the core distinction: template engines compile syntax and variables into clean vanilla HTML, while IDE linters and post-build validators catch broken tags and illegal DOM nesting.

Here is a direct audit of your notes, answers to your specific questions (`build.js`, `vnu-jar` links, and Emblem.js), and corrections on the edge cases.

### 1. Audit of Your Template Engine Notes

- **EJS, Nunjucks, and Handlebars (`Pure HTML + VS Code lints + html-validator`):** **Mostly True, with one VS Code catch.**

  - Because EJS (`<% %>`), Nunjucks (`{{ }}`), and Handlebars (`{{ }}`) keep standard HTML angle brackets (`<div>`, `<p>`), VS Code’s built-in HTML language service can catch basic unclosed tags.

  - **The Catch:** VS Code’s built-in HTML validator does **not** enforce strict WHATWG content-model nesting (for example, it won't flag a `<div>` inside a `<p>` or a `<button>` inside an `<a>`). To get real-time DOM nesting errors in VS Code, you still need the **Markuplint** extension installed alongside those template files.

- **Emblem.js + Handlebars.js:** **Skip Emblem.js.**

  - Emblem.js is a legacy indentation-based syntax (similar to Slim/Haml) built specifically for **Ember.js** templates—it actually dropped support for vanilla Handlebars compilation in version 0.5.0. Moreover, switching to indentation-based syntax breaks VS Code's native HTML tag linting and brings back the exact whitespace pitfalls you disliked in Pug.

- **Eleventy (11ty), Hugo, Astro, Vite multi-page:**

  - **Eleventy (11ty):** Best fit for your goal. Supports Nunjucks, EJS, Handlebars, and Markdown out of the box, and outputs 100% untouched, human-readable vanilla HTML.

  - **Hugo:** Go-based static site generator. Blazing fast, supports partials/shortcodes/Markdown, and outputs clean HTML, though its Go template syntax (`{{ .Params.title }}`) is less friendly to JS/HTML IDE linters.

  - **Astro:** Great component ergonomics, but silently auto-repairs invalid HTML nesting during compilation (just like a browser) instead of throwing errors.

  - **Vite multi-page:** Primarily a JS/CSS bundler. Out of the box, it does **not** support HTML partials, mixins, or Markdown includes without third-party plugins (`vite-plugin-handlebars`, etc.).

### 2. What is `node build.js` and Who Writes It?

**You write `build.js`** (or avoid writing it by using a static site generator like Eleventy).

Standalone template libraries like **Handlebars**, **EJS**, and **Nunjucks** are just JavaScript functions (`Handlebars.compile(source)(data)`), not full CLI site builders. They do not know how to read folders, find partials on disk, or save `.html` files to `dist/`.

When people use raw Handlebars without Eleventy, they have to write a custom ~30-line Node script (`build.js`) that:

1. Reads `.hbs` files from `src/` using `fs.readFileSync`.

2. Registers partials with `Handlebars.registerPartial(...)`.

3. Compiles the template string into an HTML string.

4. Writes the `.html` file to `dist/` using `fs.writeFileSync`.

**Using Eleventy replaces `build.js` completely**—Eleventy already handles reading folders, wiring partials/macros, rendering Markdown, and writing `dist/*.html`.

### 3. Official `vnu-jar` (Nu Html Checker) Documentation & Usage

There is no single official "Handlebars + vnu-jar" tutorial because `vnu-jar` validates **any** compiled `.html` directory regardless of which template engine produced it.

- **Official Documentation & CLI Guide:** [The Nu Html Checker (`validator/validator`) on GitHub](https://github.com/validator/validator)

- **npm Package (`vnu-jar`):** [vnu-jar on npm](https://www.npmjs.com/package/vnu-jar)

#### How to Chain `vnu-jar` in `package.json` (Requires Java 17+)

Once any template engine (Eleventy, Hugo, or a custom Handlebars `build.js`) outputs `.html` files into `dist/`, you run `vnu-jar` against that folder:

JSON

```
{
  "scripts": {
    "build": "eleventy && java -jar node_modules/vnu-jar/build/dist/vnu.jar --skip-non-html --Werror dist/"
  }
}
```

- `--skip-non-html`: Ignores `.css` and `.js` files inside `dist/`.

- `--Werror`: Forces the build to fail (non-zero exit code) on any HTML warning or structural DOM error.

*(Note: If you don't want a Java dependency on your machine, `html-validate "dist/**/*.html"` performs the same build-gating role in pure Node.js).*



---

The two patterns you are asking about—**Pug-style mixins** (callable parametrized templates) and **Web Components-style custom tags + `<slot>`**—exist in clean, zero-runtime Node.js template engines without needing React, Vue, or Svelte.

### 1. Engines with Pug-Style Mixins (Callable Templates with Arguments)

In Pug, a `mixin` is a reusable template function that accepts parameters and optional inner content blocks. These engines give you that exact feature using standard HTML tags:

- **Nunjucks (`{% macro %}` + `{% call %}`):**

  - **Syntax:** `{% macro card(title, tag="New") %} ... {{ caller() }} ... {% endmacro %}`

  - **Why it matches Pug:** Supports default arguments, positional/named parameters, and inner content blocks (via `{% call card("Title") %}<p>Inner HTML</p>{% endcall %}`—identical to Pug's `block` inside a `mixin`).

- **Vento (`.vto` — `{{ function card(title) }}`):**

  - A modern, lightweight JS template engine (works standalone in Node.js and with Eleventy) that lets you export reusable template functions/mixins with standard JavaScript arguments and HTML markup.

- **Twig / Liquid (`{% macro %}` / `{% render %}`):**

  - Twig uses the exact same `{% macro %}` syntax as Nunjucks (both trace back to Jinja2).

### 2. Engines with Web Components-Style Tags & `<slot>`

If you want to author reusable components using **custom HTML tags** (like `<ui-card title="Hello">`) and standard **`<slot>`** elements—and compile them into clean, zero-JS vanilla HTML—there are two standout Node.js options:

#### A. **WebC (`@11ty/webc`)** — *Built Specifically for Web Component Syntax*

WebC is a standalone Node.js HTML compiler (usable on its own via `new WebC()` or inside Eleventy) designed around W3C Web Components standards:

- **How you author:** You create `_components/ui-card.webc` using pure HTML and standard `<slot>` / `<slot name="header">` tags.

- **How you call it:** Just write `<ui-card title="Hello"><p>Body text</p></ui-card>` in your page.

- **Two compilation modes:**

  1. **HTML-only mode (Pure Mixin):** If `ui-card.webc` contains only HTML (or uses `webc:nokeep`), WebC erases the `<ui-card>` wrapper tag at build time and outputs pure, standard HTML (`<article class="card">...</article>`) with zero custom elements or JavaScript.

  2. **True Web Component mode:** If you include `<style>` or a `class extends HTMLElement` `<script>`, WebC preserves the `<ui-card>` custom element, supports Declarative Shadow DOM, and aggregates component CSS/JS cleanly.

#### B. **Edge.js (`edge.js`)** — *AdonisJS's Standalone Node.js Component Engine*

Edge is a zero-dependency Node.js template engine that brings Vue/Web-Component-style `@component` tags and `@slot` blocks into plain HTML templates (`@component('components/card', { title: 'Hello' }) ... @end`), compiling directly to clean HTML strings in Node.js.

### Side-by-Side Comparison

| **Engine**              | **Authoring Style**                                     | **Supports Inner Content / Slots?** | **Runs in Plain Node.js?** | **Output HTML**                      |
| ----------------------- | ------------------------------------------------------- | ----------------------------------- | -------------------------- | ------------------------------------ |
| **Nunjucks**            | `{% macro card(title) %}` (Pug-like)                    | **Yes** (`{% call %}` / `caller()`) | **Yes**                    | Pure vanilla HTML                    |
| **WebC (`@11ty/webc`)** | `<ui-card title="...">` + `<slot>` (Web Component-like) | **Yes** (default & named `<slot>`)  | **Yes** (`new WebC()`)     | Pure vanilla HTML or Custom Elements |
| **Vento (`.vto`)**      | `{{ function card(title) }}` (JS + HTML)                | **Yes** (tagged template blocks)    | **Yes**                    | Pure vanilla HTML                    |
| **Edge.js**             | `@component('card')` + `@slot`                          | **Yes** (default & named `@slot`)   | **Yes**                    | Pure vanilla HTML                    |

If you already enjoy building custom **Web Components** (Shadow DOM, `<slot>`, custom elements) and want that exact mental model for static HTML templating, **WebC (`@11ty/webc`)** is the most natural fit—and because `.webc` files are 100% valid HTML syntax, **Markuplint** and **`html-validate`** understand them cleanly.



---

**No — WebC is completely framework-independent and can be used standalone in plain Node.js without 11ty.**

Although it was created by the 11ty team (and lives under the `@11ty/webc` npm scope), 11ty integrates it via a separate wrapper plugin (`@11ty/eleventy-plugin-webc`). The core `@11ty/webc` package is a standalone HTML serializer and compiler that works in any Node.js script, Express/Fastify server, or custom build pipeline.

### How Standalone WebC Works in Plain Node.js

You import `WebC` directly from `@11ty/webc`, register your component folder, pass in a file or HTML string, and call `.compile()`:

JavaScript

```
import { WebC } from "@11ty/webc";
import MarkdownIt from "markdown-it";
import fs from "node:fs";

const page = new WebC();
const md = new MarkdownIt({ html: true });

// 1. Register your Single-File Web Components folder (no manual imports needed in HTML)
page.defineComponents("src/components/**/*.webc");

// 2. Optional: Add Markdown support via <template webc:type="md">
page.setTransform("md", async (content) => md.render(content));

// 3. Optional: Aggregate component <style> and <script> blocks into clean CSS/JS strings
page.setBundlerMode(true);

// 4. Compile a page file (or use page.setContent("...") for raw strings)
page.setInputPath("src/index.webc");
const { html, css, js } = await page.compile();

fs.writeFileSync("dist/index.html", html);
fs.writeFileSync("dist/bundle.css", css);
fs.writeFileSync("dist/bundle.js", js);
```

### Standalone vs. Inside 11ty: When to Use Which?

| **Feature**                                                | **Standalone @11ty/webc (Plain Node.js)**                                      | **@11ty/webc + Eleventy (11ty)**                                                    |
| ---------------------------------------------------------- | ------------------------------------------------------------------------------ | ----------------------------------------------------------------------------------- |
| **Single-File Web Components (`<my-card>`, `<slot>`)**     | **Yes**                                                                        | **Yes**                                                                             |
| **Component CSS & JS aggregation (`{ html, css, js }`)**   | **Yes** (via `setBundlerMode(true)`)                                           | **Yes** (automatic per-page bundles)                                                |
| **Custom transforms (e.g., Markdown, Sass)**               | **Yes** (via `page.setTransform(...)`)                                         | **Yes** (built-in)                                                                  |
| **Multi-page folder routing, global `_data/`, pagination** | No (you loop over files in Node yourself)                                      | **Yes** (handled automatically)                                                     |
| **Best fit for**                                           | Express/Node servers, custom build scripts, or single-page/component libraries | Multi-page static sites with layouts, Markdown collections, and global JSON/JS data |

If you want zero framework overhead and full control in your own Node.js script—where you compile `.webc` in memory, pass `html` directly to `html-validate` and `prettier`, and write clean files to `dist/`—you do **not** need to install 11ty at all.





---

### 1. Fixing Your Exact Terminal Error

Look at the output of `ls` in your terminal:

`build.js dist Notes.md package.json src tsconfig.json`

Notice what is missing: **`node_modules`**! Having `package.json` only lists the packages you want; Node.js cannot find `@11ty/webc` until `npm install` actually downloads them into `node_modules/`.

Run these two commands in `/home/rco/Desktop/WEB-Component`:

Bash

```
npm install
npm run build
```

*(Verify that `ls` now shows a `node_modules` folder and `dist/` contains your compiled `.html`, `.css`, and `.js` files).*

### 2. Why `@11ty/webc` Is Needed Even Though Your Files Look Like HTML

Even though `.webc` files are written using HTML tags (`<site-header>`, `<slot>`), **browsers do not understand WebC's build-time directives or component imports natively**:

- **Browsers don't know `<site-header>` comes from `src/partials/site-header.webc`:** Without `@11ty/webc` stitching the files together, the browser would render an empty `<site-header></site-header>` tag with nothing inside it.

- **Browsers don't know `webc:for`, `@text`, `:href`, or `webc:type="md"`:** If you opened `src/pages/index.webc` directly in Chrome or Firefox, the browser would literally display `<title></title>` (empty), ignore `webc:for`, and hide everything inside `<template webc:type="md">`.

- **What `@11ty/webc` does:** It reads your `.webc` files in Node.js, resolves all custom tags (`<site-header>`), expands `<slot>`, executes `webc:for` loops and `@text` variables, runs `markdown-it` on `webc:type="md"`, and strips away all WebC syntax so the browser receives **100% pure, standard HTML**.

### 3. Official Links & Real-World Example of `@11ty/webc`

- **GitHub Source & Standalone API Docs:** [github.com/11ty/webc](https://github.com/11ty/webc)

- **npm Package Page:** [npmjs.com/package/@11ty/webc](https://www.npmjs.com/package/@11ty/webc)

- **Official Syntax Reference:** [11ty.dev/docs/languages/webc/](https://www.11ty.dev/docs/languages/webc/)

#### Concrete Before → After Example

**What you write (`src/pages/index.webc`):**

HTML

```
<site-header :@site-title="siteTitle"></site-header>
<template webc:type="md">
  ## Hello **WebC**
</template>
```

**What `@11ty/webc` compiles it into (`dist/index.html`):**

HTML

```
<header class="site-header">
  <nav aria-label="Primary">
    <a href="/">Clean Vanilla Build</a>
  </nav>
</header>
<h2>Hello <strong>WebC</strong></h2>
```

and " query="Show how to create a base-layout.webc component with in standalone @11ty/webc so pages in src/pages/ don't repeat , , header, and footer."/>





----



To auto-generate and maintain a dynamic index/menu based on your files and folders, the solution depends on whether you are working directly in Obsidian or using lightweight local editors like MarkText.

### 1. Obsidian Plugins for Dynamic Menus & Indexes

If you want an index note that automatically updates whenever you add, rename, or move files/folders, Obsidian has dedicated Community Plugins for this:

1. **Waypoint** (or **Folder Index** / **Zoottelkeeper**):

   - **How it works:** You place a short code tag (e.g., `%% Waypoint %%`) inside a note. The plugin automatically generates an indented, clickable list of all files and subfolders within that folder.

   - **Auto-update:** When you add or rename files, the index inside the note updates automatically in real-time.

2. **Dataview**:

   - **How it works:** The most powerful choice for custom dynamic lists. You paste a query block into any `.md` file, and Dataview builds a live table or list based on folder location, tags, or file metadata:

     Fragmento de código

     ```
     LIST
     FROM "web-components"
     SORT file.name ASC
     ```

3. **Folder Notes** + **Auto Index**:

   - Turns folders themselves into navigable overview pages that automatically link to every subfolder and document inside them.

### 2. Can MarkText Auto-Update File/Folder Menus Inside a `.md` File?

**No.** MarkText is a single-file distraction-free WYSIWYG editor. It lacks a plugin ecosystem and background indexing engine.

- MarkText can open a folder in its sidebar file explorer, but it **cannot dynamically generate or auto-update an in-page Markdown index of files**.

- If you want dynamic, live-updating indexes inside the `.md` content itself while keeping an editor that feels like MarkText, you need an editor with a built-in indexing engine or static site builder integration.

### 3. Lightweight Obsidian Alternatives

If Obsidian feels too heavy or complex, but MarkText is too simple to manage dynamic vault indexes, here are the best balanced alternatives:

#### A. **Foam** (VS Code / VSCodium Extension)

- **What it is:** Transforms VS Code or VSCodium into a lightweight Obsidian-like Markdown workspace.

- **Why it fits:** It is much lighter than Obsidian, uses plain `.md` files without locking you in, and has built-in workspace commands/extensions (like *Markdown All in One* or *Foam Graph*) to auto-generate Tables of Contents and file trees.

#### B. **Quartz v4** (Static Web Generator)

- **What it is:** If your goal is to publish or preview your folder structure as a web menu, Quartz reads your local folder structure and automatically builds a sidebar menu navigation tree for all your notes with zero configuration.

#### C. **Zettlr**

- **What it is:** A middle ground between MarkText and Obsidian. It is a open-source, academic-focused Markdown editor with built-in folder navigation, tags, and citation support.

#### D. **Logseq**

- **What it is:** An open-source, local-first outliner and knowledge-base app that uses plain Markdown files.

- **Why it fits:** It uses query blocks (similar to Dataview) to dynamically build index pages and menus based on folders and tags automatically.

### Summary Recommendation

- **If you stick with MarkText:** Use a static site engine like **Quartz** or **Docsify** to handle auto-generating the web menu from your file tree when previewing/publishing.

- **If you want dynamic in-file indexes locally:** Use **Obsidian** with the **Waypoint** or **Dataview** plugin, or switch to **VS Code + Foam**.







---

---

To stop both MariaDB and Apache2 immediately and prevent them from starting automatically on boot in Debian Linux, run the following commands with `sudo` privileges.

### 1. Stop the Services Immediately

Run these commands to halt the running processes for the current session:

Bash

```
sudo systemctl stop mariadb
sudo systemctl stop apache2
```

*Verification:* Run `sudo systemctl status mariadb apache2` — both outputs should display `Active: inactive (dead)`.

### 2. Disable Services on Boot (Optional)

If you do not want either service to start automatically the next time the server reboots, disable their systemd units:

Bash

```
sudo systemctl disable mariadb
sudo systemctl disable apache2
```

*Verification:* Run `systemctl is-enabled mariadb apache2` — the terminal should return `disabled` for both services.

### Note on Service Names

On standard Debian installations (using `systemd`), the official unit names are `mariadb` and `apache2`. However, if you installed them from third-party repositories or older packages, the service names might differ slightly (e.g., `mysql` instead of `mariadb`). You can verify the exact unit names installed on your system by running:

Bash

```
systemctl list-unit-files --type=service | grep -E 'maria|mysql|apache'
```

*(Reference: Debian Systemd Documentation & `systemctl(1)` manual pages)*





----



Links for framwork CSS

Here are the official documentation links and resources for the alternatives we discussed, so you can easily check them out:

- **Pico CSS (The minimalist, classless framework):** [Pico CSS • Minimal CSS Framework for semantic HTML](https://picocss.com/)

- **Open Props (Modern CSS variables and design tokens):** [https://openprops.dev/](https://www.google.com/search?q=https://openprops.dev/)

- **Tailwind CSS (The popular utility-first alternative):** [Tailwind CSS - Rapidly build modern websites without ever leaving your HTML.](https://tailwindcss.com/)



---

### Does Tailwind CSS compile into standard CSS?

**Yes, absolutely.** Tailwind CSS is a compiler/engine.

When you use Tailwind, you write your HTML with its utility classes (like `flex`, `p-4`, `bg-blue-500`). A build tool or compiler scans your code, figures out which classes you actually used, and **compiles them down into a clean, highly optimized standard CSS file** that the browser reads natively.

### Links for Tailwind and Active Alternatives

Here are the official links for **Tailwind CSS** as well as active classless/minimalist alternatives (since Pico CSS is archived):

- **Tailwind CSS (Official Website):** [Tailwind CSS - Rapidly build modern websites without ever leaving your HTML.](https://tailwindcss.com/)

- **MVP.css (An active, maintained classless framework similar to Pico):** [MVP.css - Minimalist stylesheet for HTML elements](https://andybrewer.github.io/mvp/)

- **Pico CSS (v2.1.1 Stable Archived Release):** [https://picocss.com/](https://www.google.com/search?q=https%3A%2F%2Fpicocss.com%2F)



----

Here are the links and resources for active alternatives that follow the same clean, semantic HTML or classless philosophy:

- **Blades CSS (A modern, active direct fork and successor to Pico CSS):** [Pico → Blades CSS • Minimal CSS Framework for Semantic HTML | Pico → Blades CSS](https://blades.dev/)

- **MVP.css (A popular, actively maintained classless framework that styles standard semantic HTML like headers, navigation, and footers):** [MVP.css - Minimalist stylesheet for HTML elements](https://andybrewer.github.io/mvp/)

These alternatives let you stick to pure HTML tags and layout logic (like your CSS Grid) without needing to memorize heavy utility class systems.



---

Here are the links and resources for active alternatives that follow the same clean, semantic HTML or classless philosophy:

- **Blades CSS (A modern, active direct fork and successor to Pico CSS):** [Pico → Blades CSS • Minimal CSS Framework for Semantic HTML | Pico → Blades CSS](https://blades.dev/)

- **MVP.css (A popular, actively maintained classless framework that styles standard semantic HTML like headers, navigation, and footers):** [MVP.css - Minimalist stylesheet for HTML elements](https://andybrewer.github.io/mvp/)

These alternatives let you stick to pure HTML tags and layout logic (like your CSS Grid) without needing to memorize heavy utility class systems.





---Here are the links and resources for active alternatives that follow the same clean, semantic HTML or classless philosophy: * **Blades CSS (A modern, active direct fork and successor to Pico CSS):** [https://blades.dev/](https://blades.dev/) * **MVP.css (A popular, actively maintained classless framework that styles standard semantic HTML like headers, navigation, and footers):** [https://andybrewer.github.io/mvp/](https://andybrewer.github.io/mvp/) These alternatives let you stick to pure HTML tags and layout logic (like your CSS Grid) without needing to memorize heavy utility class systems.





Here are the links and resources for active alternatives that follow the same clean, semantic HTML or classless philosophy: * **Blades CSS (A modern, active direct fork and successor to Pico CSS):** [https://blades.dev/](https://blades.dev/) * **MVP.css (A popular, actively maintained classless framework that styles standard semantic HTML like headers, navigation, and footers):** [https://andybrewer.github.io/mvp/](https://andybrewer.github.io/mvp/) These alternatives let you stick to pure HTML tags and layout logic (like your CSS Grid) without needing to memorize heavy utility class systems.







[MVP.css - Minimalist stylesheet for HTML elements](https://andybrewer.github.io/mvp/)



[Pico → Blades CSS • Minimal CSS Framework for Semantic HTML | Pico → Blades CSS](https://blades.dev/)



[MVP.css - Minimalist stylesheet for HTML elements](https://andybrewer.github.io/mvp/)
