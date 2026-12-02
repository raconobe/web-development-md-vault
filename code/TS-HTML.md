That technique is **Client-Side Rendering (CSR)**—specifically building an **App Shell** (a minimal HTML file containing just a root mount node like `<div id="app"></div>`) and dynamically generating the entire DOM via **vanilla JavaScript** (using standard DOM APIs like `document.createElement`, `appendChild`, `innerHTML` / template literals, or a lightweight custom hyperscript/Virtual DOM function).

### How It Works Architecture-Wise

1. **Minimal HTML (`index.html`):** Serves only the document skeleton, styles, a root mount container (`<div id="app"></div>`), and a `<script type="module" src="app.js"></script>` tag.
2. **JavaScript View Engine (`app.js`):** Queries the root element and mounts components/views programmatically—either by constructing real DOM nodes (`document.createElement`) or injecting HTML templates (`insertAdjacentHTML` / `innerHTML`), and attaching event listeners via event delegation.
3. **Optional Client-Side Routing:** Listens to `window.location.hash` (`hashchange`) or the History API (`history.pushState` + `popstate`) to swap views in `#app` without reloading the page (making it a vanilla Single-Page Application, or SPA).

---

### Complete Working Example (App Shell + Vanilla JS)

#### 1. `index.html` (The Minimal Shell)

```html
<!DOCTYPE html>
<html lang="es">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Vanilla CSR App</title>
</head>
<body>
    <div id="app"></div>
    <script type="module" src="./app.js"></script>
</body>
</html>

```

#### 2. `app.js` (DOM Rendering & Component Composition)

```javascript
function createElement(tag, props = {}, ...children) {
    const el = document.createElement(tag);

    for (const [key, value] of Object.entries(props)) {
        if (key.startsWith("on") && typeof value === "function") {
            el.addEventListener(key.slice(2).toLowerCase(), value);
        } else {
            el.setAttribute(key, value);
        }
    }

    for (const child of children) {
        if (typeof child === "string") {
            el.appendChild(document.createTextNode(child));
        } else if (child instanceof Node) {
            el.appendChild(child);
        }
    }

    return el;
}

function Cabecera() {
    return createElement(
        "header",
        {},
        createElement("p", {}, "Esta cabeceira estará en todas as páxinas."),
        createElement("hr")
    );
}

function Pie() {
    return createElement(
        "footer",
        {},
        createElement("hr"),
        createElement("p", {}, "Este é o pé de páxina."),
        createElement("small", {}, "Autor: Webmaster.")
    );
}

function App() {
    return createElement(
        "main",
        {},
        Cabecera(),
        createElement("h1", {}, "Páxina 2"),
        createElement("p", {}, "Contido blabla. Comparte o pé e a cabeceira."),
        Pie()
    );
}

const root = document.getElementById("app");
root.replaceChildren(App());

```

---

### CSR (Vanilla JS) vs. SSR (`include` / `require_once` in PHP)

| Aspect | PHP (`include` / `require_once`) | Vanilla JS Client-Side Rendering |
| --- | --- | --- |
| **Where HTML is built** | On the server before sending the response | In the user's browser after downloading JS |
| **Initial HTML payload** | Complete, ready-to-read HTML document | Empty `<div id="app"></div>` shell |
| **SEO & First Paint** | Immediate content; crawlers read full HTML natively | Blank until JS executes; requires JS enabled |
| **State & Interactivity** | Full page reload per navigation unless paired with JS/AJAX | Instant in-memory state updates without page reloads |

### Verification

1. Place `index.html` and `app.js` in the same directory.
2. Serve them over HTTP (required for `<script type="module">`, e.g., via your local Apache server at `http://localhost:8080/` or `python3 -m http.server`).
3. Open DevTools (`F12`) -> **Elements** tab to confirm `#app` has been populated dynamically with `<main>`, `<header>`, and `<footer>`.

Would you like to add hash-based client-side routing (`#/paxina1`, `#/paxina2`) or reactive state updates to this setup?


----


**Yes.** In a client-side rendered (CSR) architecture, CSS Grid and Flexbox handle all structural layout and alignment in the browser, while **SASS/CSS** defines the static layout rules and **TypeScript/JavaScript** controls dynamic layout state (toggling classes, updating CSS Custom Properties, or rendering grid/flex containers).

### How Responsibilities Split Cleanly

1. **SASS / CSS (Static Layout & Responsive Rules):**
* Defines `display: grid` (two-dimensional page skeletons: header, sidebar, main content, footer) and `display: flex` (one-dimensional alignment: navigation bars, card headers, button groups).
* Uses SASS variables, mixins, and nesting—compiled to standard CSS—alongside native **CSS Custom Properties** (`--cols`, `--gap`) so layouts stay declarative and hardware-accelerated.


2. **TypeScript / JavaScript (Dynamic Structure & State):**
* **Structural generation:** Creates semantic layout containers (`<header>`, `<main>`, `<aside>`, `<footer>`) with typed attributes and attaches the corresponding CSS classes.
* **Runtime layout adjustments:** Updates CSS variables (`element.style.setProperty('--grid-cols', '4')`) or toggles modifier classes (`container.classList.toggle('is-compact')`) in response to user actions or data changes, rather than hardcoding inline `display: flex` styles everywhere.



---

### Complete Working Example (SASS + TypeScript + Minimal HTML)

#### 1. `styles.scss` (Compiled to `styles.css` via `sass styles.scss styles.css`)

```scss
$bp-tablet: 768px;
$space-md: 1rem;

:root {
  --grid-columns: 1;
  --layout-gap: #{$space-md};
}

@mixin flex-bar($justify: space-between, $align: center) {
  display: flex;
  justify-content: $justify;
  align-items: $align;
  gap: var(--layout-gap);
}

* {
  box-sizing: border-box;
  margin: 0;
}

body {
  font-family: system-ui, sans-serif;
  line-height: 1.5;
}

.app-shell {
  min-height: 100dvh;
  display: grid;
  grid-template-rows: auto 1fr auto;
  grid-template-areas:
    "header"
    "main"
    "footer";
}

.app-header {
  grid-area: header;
  padding: $space-md;
  border-bottom: 1px solid #d1d5db;
  @include flex-bar(space-between, center);
}

.app-nav {
  @include flex-bar(flex-end, center);
}

.app-main {
  grid-area: main;
  padding: $space-md;
}

.card-grid {
  display: grid;
  grid-template-columns: repeat(var(--grid-columns), minmax(0, 1fr));
  gap: var(--layout-gap);

  @media (min-width: $bp-tablet) {
    --grid-columns: 3;
  }

  &.is-single-column {
    --grid-columns: 1;
  }
}

.card {
  padding: $space-md;
  border: 1px solid #d1d5db;
  border-radius: 6px;
  display: flex;
  flex-direction: column;
  justify-content: space-between;
  gap: 0.5rem;
}

.app-footer {
  grid-area: footer;
  padding: $space-md;
  border-top: 1px solid #d1d5db;
  @include flex-bar(space-between, center);
}

```

#### 2. `app.ts` (Compiled to `app.js` via `tsc app.ts --target es2022 --module es2022`)

```typescript
type ChildNodeInput = Node | string;

interface ElementProps {
  className?: string;
  id?: string;
  onClick?: (event: MouseEvent) => void;
  [attr: string]: unknown;
}

function h(tag: string, props: ElementProps = {}, ...children: ChildNodeInput[]): HTMLElement {
  const el = document.createElement(tag);

  for (const [key, value] of Object.entries(props)) {
    if (key === "className" && typeof value === "string") {
      el.className = value;
    } else if (key.startsWith("on") && typeof value === "function") {
      el.addEventListener(key.slice(2).toLowerCase(), value as EventListener);
    } else if (value !== undefined && value !== null) {
      el.setAttribute(key, String(value));
    }
  }

  for (const child of children) {
    el.append(typeof child === "string" ? document.createTextNode(child) : child);
  }

  return el;
}

function Header(onToggleLayout: () => void): HTMLElement {
  return h(
    "header",
    { className: "app-header" },
    h("strong", {}, "Mi Aplicación"),
    h(
      "nav",
      { className: "app-nav" },
      h("button", { type: "button", onClick: onToggleLayout }, "Alternar Columnas")
    )
  );
}

function CardGrid(items: Array<{ title: string; body: string }>): HTMLElement {
  return h(
    "section",
    { className: "card-grid", id: "cards-container" },
    ...items.map((item) =>
      h(
        "article",
        { className: "card" },
        h("h2", {}, item.title),
        h("p", {}, item.body)
      )
    )
  );
}

function Footer(): HTMLElement {
  return h(
    "footer",
    { className: "app-footer" },
    h("span", {}, "Este é o pé de páxina."),
    h("small", {}, "Autor: Webmaster.")
  );
}

function mount(): void {
  const root = document.getElementById("app");
  if (!root) return;

  const toggleGridColumns = (): void => {
    const grid = document.getElementById("cards-container");
    grid?.classList.toggle("is-single-column");
  };

  const shell = h(
    "div",
    { className: "app-shell" },
    Header(toggleGridColumns),
    h(
      "main",
      { className: "app-main" },
      CardGrid([
        { title: "Bloque 1", body: "Distribución con CSS Grid." },
        { title: "Bloque 2", body: "Alineación interna con Flexbox." },
        { title: "Bloque 3", body: "Controlado con TypeScript e SASS." }
      ])
    ),
    Footer()
  );

  root.replaceChildren(shell);
}

mount();

```

#### 3. `index.html`

```html
<!DOCTYPE html>
<html lang="es">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Grid + Flexbox con SASS y TS</title>
    <link rel="stylesheet" href="./styles.css">
</head>
<body>
    <div id="app"></div>
    <script type="module" src="./app.js"></script>
</body>
</html>

```

### Verification

1. Compile SASS and TypeScript in your project folder:
```bash
sass styles.scss styles.css
tsc app.ts --target es2022 --module es2022

```


2. Open `index.html` through your local web server (`http://localhost:8080/...`) and resize the browser window above and below `768px` to verify the responsive 1-column / 3-column CSS Grid transition.
3. Click **Alternar Columnas** in the Flexbox header bar to verify TypeScript toggles `.is-single-column` dynamically without touching inline layout styles.


---


Client-side rendering (CSR) with compiled TypeScript and SASS gives you significant architectural advantages for interactive apps, though it is not strictly "better" in every situation—each model trades off server cost against initial load speed, security, and SEO.

### Where Client-Side Compiled JS/TS + SASS Excels

* **Zero Server Rendering Cost & Instant Navigation:** Once the browser downloads your compiled `.js` and `.css` bundles, every route change, modal, or UI update happens locally in RAM at 60fps without making round-trips to PHP/Apache. You can even host the frontend on static edge CDNs (like Cloudflare Pages or GitHub Pages) for free.
* **Compile-Time Safety & Maintainability:** TypeScript catches typos, missing properties, and mismatched DOM types *before* the code ever reaches the browser, while SASS enforces modular design tokens, nesting, and mixins that plain inline PHP `echo` strings cannot match.
* **Clean Separation of Concerns:** Your backend (PHP) stops generating HTML markup and becomes a pure JSON REST API (`header('Content-Type: application/json')`), allowing the exact same backend to serve a web app, a mobile app, or a CLI tool.

### Where PHP (Server-Side Rendering) Still Wins

* **Security & Secrets:** Because `.js` runs on the client's machine, **everything inside it is public**. You can never put database credentials, private API keys, or authorization checks inside TypeScript—those *must* live on the server in PHP.
* **Initial Page Load & SEO:** With CSR, the user downloads an empty `<div id="app"></div>` and sees a blank screen until the JS bundle downloads, parses, and executes. PHP delivers ready-to-read HTML on the very first HTTP response, which is faster on slow mobile connections and immediately indexable by search engines.

### The Hybrid Sweet Spot

In modern full-stack development, you combine both strengths instead of choosing only one:

1. **PHP + MariaDB (Backend API):** Handles authentication, SQL queries, validation, and returns clean JSON endpoints (`/api/posts.php`).
2. **TypeScript + SASS (Frontend Client):** Fetches that JSON via `fetch()` and renders the responsive CSS Grid/Flexbox UI dynamically in the browser.

Would you like to see a minimal example of how a PHP endpoint returns JSON to a vanilla TypeScript `fetch()` call?


---

Yes — PHP 8+ (with OPcache and JIT enabled) executes in microseconds, and the architecture you are describing is **HTML Partial / Fragment Transclusion** (the exact pattern behind hypermedia libraries like `htmx` or custom declarative DOM loaders).

Instead of writing massive HTML pages or constructing hundreds of `document.createElement()` calls in JavaScript, you store small, reusable HTML fragments (`partials/table.html`, `partials/form.html`), fetch them on demand with JavaScript, and bind JSON data from your PHP API into them using native `<template>` elements.

### Architecture Overview

1. **`api/items.php` (PHP 8+ JSON Endpoint):** Queries data and returns pure JSON with `json_encode()`.
2. **`partials/items-view.html` (Small HTML Fragment):** Contains *only* the structural markup for a form and a table—zero `<html>`, `<head>`, or `<body>` boilerplate.
3. **`app.ts` / `app.js` (Vanilla Loader & Data Binder):** Fetches the HTML partial, injects it into the shell, fetches the JSON from PHP, and clones `<template>` rows safely (preventing XSS via `textContent`).

---

### Complete Working Example

#### 1. `api/items.php` (Fast PHP JSON Backend)

```php
<?php
declare(strict_types=1);

header('Content-Type: application/json; charset=utf-8');

// Simulated dataset (in production, replace with PDO query)
$items = [
    ['id' => 1, 'titulo' => 'Introdución a PHP 8', 'estado' => 'Completado'],
    ['id' => 2, 'titulo' => 'Fragmentos HTML + JS', 'estado' => 'En progreso'],
    ['id' => 3, 'titulo' => 'Grid e Flexbox con SASS', 'estado' => 'Pendente'],
];

if ($_SERVER['REQUEST_METHOD'] === 'POST') {
    $rawBody = file_get_contents('php://input');
    $payload = json_decode($rawBody ?: '{}', true);

    $titulo = trim((string) ($payload['titulo'] ?? ''));
    if ($titulo === '') {
        http_response_code(400);
        echo json_encode(['error' => 'O título é obrigatorio']);
        exit;
    }

    $newItem = [
        'id' => count($items) + 1,
        'titulo' => $titulo,
        'estado' => 'Novo',
    ];

    http_response_code(201);
    echo json_encode($newItem, JSON_UNESCAPED_UNICODE);
    exit;
}

echo json_encode($items, JSON_UNESCAPED_UNICODE);

```

#### 2. `partials/items-view.html` (Small Reusable HTML Partial)

```html
<section class="panel">
    <h2>Xestión de Tarefas</h2>

    <form id="item-form" class="inline-form">
        <input type="text" name="titulo" placeholder="Nova tarefa..." required>
        <button type="submit">Engadir</button>
    </form>

    <table class="data-table">
        <thead>
            <tr>
                <th>ID</th>
                <th>Título</th>
                <th>Estado</th>
            </tr>
        </thead>
        <tbody id="items-tbody"></tbody>
    </table>

    <template id="row-template">
        <tr>
            <td data-field="id"></td>
            <td data-field="titulo"></td>
            <td data-field="estado"></td>
        </tr>
    </template>
</section>

```

#### 3. `app.ts` (Compile with `tsc app.ts --target es2022 --module es2022`)

```typescript
interface Item {
  id: number;
  titulo: string;
  estado: string;
}

async function loadPartial(url: string, target: HTMLElement): Promise<void> {
  const response = await fetch(url);
  if (!response.ok) {
    throw new Error(`Failed to load partial: ${response.status}`);
  }
  target.innerHTML = await response.text();
}

function appendRow(tbody: HTMLElement, template: HTMLTemplateElement, item: Item): void {
  const clone = template.content.cloneNode(true) as DocumentFragment;

  const idCell = clone.querySelector('[data-field="id"]');
  const tituloCell = clone.querySelector('[data-field="titulo"]');
  const estadoCell = clone.querySelector('[data-field="estado"]');

  if (idCell) idCell.textContent = String(item.id);
  if (tituloCell) tituloCell.textContent = item.titulo;
  if (estadoCell) estadoCell.textContent = item.estado;

  tbody.appendChild(clone);
}

async function init(): Promise<void> {
  const appRoot = document.getElementById("app");
  if (!appRoot) return;

  // 1. Load small HTML fragment (form + table + <template>)
  await loadPartial("./partials/items-view.html", appRoot);

  const tbody = document.getElementById("items-tbody") as HTMLElement;
  const template = document.getElementById("row-template") as HTMLTemplateElement;
  const form = document.getElementById("item-form") as HTMLFormElement;

  // 2. Fetch JSON data from PHP and populate rows
  const res = await fetch("./api/items.php");
  const items: Item[] = await res.json();
  items.forEach((item) => appendRow(tbody, template, item));

  // 3. Handle form submission asynchronously without page reload
  form.addEventListener("submit", async (event: SubmitEvent) => {
    event.preventDefault();
    const formData = new FormData(form);
    const titulo = String(formData.get("titulo") ?? "").trim();
    if (!titulo) return;

    const postRes = await fetch("./api/items.php", {
      method: "POST",
      headers: { "Content-Type": "application/json" },
      body: JSON.stringify({ titulo }),
    });

    if (postRes.ok) {
      const created: Item = await postRes.json();
      appendRow(tbody, template, created);
      form.reset();
    }
  });
}

init();

```

#### 4. `index.html` (Minimal App Shell)

```html
<!DOCTYPE html>
<html lang="es">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>PHP JSON + HTML Partials</title>
</head>
<body>
    <main id="app"></main>
    <script type="module" src="./app.js"></script>
</body>
</html>

```

### Why `<template>` + HTML Partials Works So Well

* **Zero string concatenation in JS:** Your HTML stays in clean `.html` files where VS Code gives full Emmet autocomplete and syntax highlighting.
* **XSS-safe by default:** Using `template.content.cloneNode(true)` with `.textContent` ensures user input from PHP/JSON is never parsed as raw HTML.
* **Browser-cached fragments:** Static `.html` partials can be cached directly by the browser or CDN, while `api/items.php` only transfers lightweight JSON payloads.

### Incremental Verification

1. **Verify the PHP JSON endpoint:** Open `http://localhost:8080/ud02/api/items.php` directly in your browser and confirm it outputs the raw JSON array (`[{"id":1,"titulo":"Introdución a PHP 8",...}]`).
2. **Compile TypeScript:** Run `tsc app.ts --target es2022 --module es2022` in your project directory and confirm `app.js` is generated without errors.
3. **Verify Full Flow:** Open `http://localhost:8080/ud02/index.html`, confirm the 3 rows render inside the table, type a new task into the input box, click **Engadir**, and verify the new row appends immediately without a page refresh.


---
HTML partials lack `<!DOCTYPE html>`, `<html>`, `<head>`, and `<body>`, which causes standard full-document validators (like W3C Nu HTML Checker's default mode) to flag missing root tags. However, you can validate and compile HTML partials with the exact same rigor as SASS and TypeScript using **fragment-aware linters** or **build-time HTML compilers**.

Here are the three best ways to close that gap in a lightweight, zero-framework workflow:

---

### 1. Validate Partials Directly with `html-validate` (Fragment Mode)

`html-validate` is an offline CLI and VS Code extension designed specifically to validate HTML fragments without requiring `<!DOCTYPE html>` or `<head>` tags. It catches unclosed tags, invalid nesting (like putting a `<div>` inside a `<p>` or a `<tr>` directly inside a `<table>` without `<tbody>`), duplicate IDs, and missing ARIA/form attributes.

#### Step 1: Install as a Dev Dependency

```bash
npm install --save-dev html-validate

```

#### Step 2: Create `.htmlvalidate.json` in Your Project Root

```json
{
  "extends": ["html-validate:recommended"],
  "rules": {
    "missing-doctype": "off",
    "no-inline-style": "error",
    "element-required-attributes": "error",
    "close-order": "error",
    "no-dup-id": "error"
  }
}

```

*(Setting `"missing-doctype": "off"` tells the validator to treat every `.html` file in `partials/` as a valid DOM fragment while strictly enforcing tag nesting and attribute rules.)*

#### Step 3: Run the Validator

```bash
npx html-validate "partials/**/*.html"

```

* **Verification:** Add an unclosed `<td>` or duplicate `id` inside `partials/items-view.html` and run the command—it will fail with the exact line and column number, just like `tsc` or `sass`.

---

### 2. Compile / Pre-Bundle Partials into TypeScript (Zero Runtime `fetch` Overhead)

Instead of loading `.html` partials via `fetch()` at runtime (which requires extra HTTP requests and can fail with 404s if a path changes), you can compile your `partials/*.html` files into a typed TypeScript module at build time—or validate them using Node's native/DOM parser during your build script.

#### Complete Build Script (`build-partials.mjs`)

This zero-dependency Node.js script reads all `.html` files in `partials/`, checks for malformed markup, minifies whitespace, and generates a strongly typed `src/partials.generated.ts` file:

```javascript
import { readdirSync, readFileSync, writeFileSync, mkdirSync } from "node:fs";
import { join, basename, extname } from "node:path";

const PARTIALS_DIR = "./partials";
const OUTPUT_FILE = "./src/partials.generated.ts";

mkdirSync("./src", { recursive: true });

const files = readdirSync(PARTIALS_DIR).filter((f) => extname(f) === ".html");
const entries = [];

for (const file of files) {
  const fullPath = join(PARTIALS_DIR, file);
  const rawHtml = readFileSync(fullPath, "utf-8");

  // Basic structural sanity check for unclosed angle brackets
  const openBrackets = (rawHtml.match(/</g) || []).length;
  const closeBrackets = (rawHtml.match(/>/g) || []).length;
  if (openBrackets !== closeBrackets) {
    console.error(`Syntax error in ${file}: mismatched '<' and '>' brackets.`);
    process.exit(1);
  }

  // Collapse inter-tag whitespace while preserving content
  const minified = rawHtml.replace(/>\s+</g, "><").trim();
  const key = basename(file, ".html");

  entries.push(`  ${JSON.stringify(key)}: ${JSON.stringify(minified)}`);
}

const tsOutput = `// AUTO-GENERATED FILE - DO NOT EDIT DIRECTLY
export const PARTIALS = {
${entries.join(",\n")}
} as const;

export type PartialName = keyof typeof PARTIALS;
`;

writeFileSync(OUTPUT_FILE, tsOutput, "utf-8");
console.log(`Compiled ${files.length} HTML partials into ${OUTPUT_FILE}`);

```

#### Using the Compiled Partials in TypeScript (`app.ts`)

```typescript
import { PARTIALS, PartialName } from "./partials.generated.js";

function renderPartial(name: PartialName, target: HTMLElement): void {
  // TypeScript guarantees 'name' exists at compile time!
  target.innerHTML = PARTIALS[name];
}

```

* **Why this completes the SASS + TS trinity:** If you rename or delete `partials/items-view.html`, TypeScript throws a compile error immediately because `PartialName` is generated directly from your files on disk.

---

### 3. Alternative: Write Templates in Pug (Compiled to HTML Partials)

If you want indentation-based syntax that cannot produce unclosed HTML tags at all, you can write your partials in **Pug** (`partials/items-view.pug`) and compile them to `.html` fragments alongside SASS and TypeScript:

```pug
section.panel
  h2 Xestión de Tarefas
  form#item-form.inline-form
    input(type="text" name="titulo" placeholder="Nova tarefa..." required)
    button(type="submit") Engadir
  table.data-table
    thead
      tr
        th ID
        th Título
        th Estado
    tbody#items-tbody
  template#row-template
    tr
      td(data-field="id")
      td(data-field="titulo")
      td(data-field="estado")

```

* **Verification:** Running `npx pug partials/ --out dist/partials/` guarantees 100% syntactically valid, properly closed HTML fragments on every build—an unclosed tag is impossible in Pug's grammar.

---

### Summary of the Complete Build Pipeline

You can wire all three checks into a single `"build"` script in `package.json`:

```json
{
  "scripts": {
    "validate:html": "html-validate \"partials/**/*.html\"",
    "build:partials": "node build-partials.mjs",
    "build:css": "sass styles/main.scss dist/styles.css --style=compressed",
    "build:ts": "tsc --target es2022 --module es2022 --outDir dist",
    "build": "npm run validate:html && npm run build:partials && npm run build:css && npm run build:ts"
  }
}

```

Would you like to set up a `DOMParser` validation check inside the Node build script so it validates the actual DOM tree structure of every partial without needing any external npm packages?



---
Here is how those two pieces lock together into a bulletproof build pipeline—using a zero-dependency DOM/XML parser in Node to validate the HTML structure *and* extracting the element IDs and `data-field` hooks directly into TypeScript types so your `.ts` code cannot reference a missing DOM element.

### How the Two Layers Work Together

1. **Build-Time Structural Validation (Node.js):**
HTML5 browsers silently auto-fix broken tags, which hides bugs. Instead, the build script wraps your HTML partial inside a root `<fragment>` tag, expands HTML5 void elements (`<input>`, `<br>`, `<hr>`, `<img>`, `<meta>`, `<link>`), and parses it in strict mode—or inspects every tag stack in Node. If a `<div>` is unclosed, a `<tr>` is outside a `<table>`, or two elements share the same `id="..."`, the build halts immediately with the exact file and line number.
2. **Build-Time Type Generation (TypeScript):**
While scanning the validated HTML partial, the Node script extracts every `id="..."` and `data-field="..."` attribute and generates a **typed helper object** in `src/partials.generated.ts`.
* If you mistype `getElementById("itms-tbody")` in TypeScript, `tsc` fails to compile.
* If you delete `data-field="estado"` from `partials/items-view.html` and re-run the build, `tsc` immediately flags every place in your `.ts` code that tried to populate `"estado"`.



---

### Complete Working Implementation

#### 1. `build-partials.mjs` (Zero-Dependency Validator + Type Generator)

Save this file in your project root. It validates tag nesting, void-element rules, and duplicate IDs across `partials/*.html`, then emits `src/partials.generated.ts`:

```javascript
import { readdirSync, readFileSync, writeFileSync, mkdirSync } from "node:fs";
import { join, basename, extname } from "node:path";

const PARTIALS_DIR = "./partials";
const OUTPUT_FILE = "./src/partials.generated.ts";

// Standard HTML5 void elements that must NOT have closing tags
const VOID_ELEMENTS = new Set([
  "area", "base", "br", "col", "embed", "hr", "img", "input",
  "link", "meta", "param", "source", "track", "wbr"
]);

// Nesting rules: child tag -> required ancestor tag
const REQUIRED_ANCESTORS = {
  tr: ["thead", "tbody", "tfoot", "table"],
  td: ["tr"],
  th: ["tr"],
  thead: ["table"],
  tbody: ["table"],
  option: ["select", "optgroup", "datalist"]
};

function validateAndInspectHtml(filename, html) {
  const stack = [];
  const ids = new Set();
  const dataFields = new Set();

  // Strip HTML comments before tokenizing
  const cleanHtml = html.replace(/<!--[\s\S]*?-->/g, "");
  const tagRegex = /<\/?([a-zA-Z][a-zA-Z0-9-]*)\b([^>]*)>/g;

  let match;
  while ((match = tagRegex.exec(cleanHtml)) !== null) {
    const fullTag = match[0];
    const tagName = match[1].toLowerCase();
    const attrs = match[2];
    const isClosing = fullTag.startsWith("</");
    const isSelfClosing = fullTag.endsWith("/>") || VOID_ELEMENTS.has(tagName);
    const line = cleanHtml.slice(0, match.index).split("\n").length;

    if (isClosing) {
      if (VOID_ELEMENTS.has(tagName)) {
        throw new Error(`[${filename}:${line}] Void element <${tagName}> cannot have a closing tag </${tagName}>.`);
      }
      const last = stack.pop();
      if (!last || last.tagName !== tagName) {
        const expected = last ? `</${last.tagName}> (opened at line ${last.line})` : "none";
        throw new Error(`[${filename}:${line}] Mismatched closing tag </${tagName}>. Expected ${expected}.`);
      }
      continue;
    }

    // Check required parent/ancestor rules (e.g., <td> inside <tr>)
    if (REQUIRED_ANCESTORS[tagName]) {
      const allowed = REQUIRED_ANCESTORS[tagName];
      const hasAncestor = stack.some((item) => allowed.includes(item.tagName));
      if (!hasAncestor) {
        throw new Error(`[${filename}:${line}] <${tagName}> must be nested inside <${allowed.join("> or <")}>.`);
      }
    }

    // Extract and validate unique IDs
    const idMatch = attrs.match(/\bid\s*=\s*["']([^"']+)["']/i);
    if (idMatch) {
      const idVal = idMatch[1];
      if (ids.has(idVal)) {
        throw new Error(`[${filename}:${line}] Duplicate id="${idVal}" found in the same partial.`);
      }
      ids.add(idVal);
    }

    // Extract data-field hooks for TypeScript autocomplete
    const fieldMatch = attrs.match(/\bdata-field\s*=\s*["']([^"']+)["']/i);
    if (fieldMatch) {
      dataFields.add(fieldMatch[1]);
    }

    if (!isSelfClosing) {
      stack.push({ tagName, line });
    }
  }

  if (stack.length > 0) {
    const unclosed = stack[stack.length - 1];
    throw new Error(`[${filename}:${unclosed.line}] Unclosed tag <${unclosed.tagName}>.`);
  }

  return {
    minified: cleanHtml.replace(/>\s+</g, "><").trim(),
    ids: Array.from(ids),
    dataFields: Array.from(dataFields)
  };
}

mkdirSync("./src", { recursive: true });

const files = readdirSync(PARTIALS_DIR).filter((f) => extname(f) === ".html");
const partialBlocks = [];

for (const file of files) {
  const fullPath = join(PARTIALS_DIR, file);
  const rawHtml = readFileSync(fullPath, "utf-8");

  try {
    const result = validateAndInspectHtml(file, rawHtml);
    const key = basename(file, ".html");

    const idUnion = result.ids.length > 0
      ? result.ids.map((id) => JSON.stringify(id)).join(" | ")
      : "never";

    const fieldUnion = result.dataFields.length > 0
      ? result.dataFields.map((f) => JSON.stringify(f)).join(" | ")
      : "never";

    partialBlocks.push(`  ${JSON.stringify(key)}: {
    html: ${JSON.stringify(result.minified)},
    ids: {} as Record<${idUnion}, HTMLElement>,
    fields: {} as Record<${fieldUnion}, string>
  }`);
  } catch (err) {
    console.error(`\nHTML Partial Validation Failed:\n  ${err.message}\n`);
    process.exit(1);
  }
}

const outputTs = `// AUTO-GENERATED BY build-partials.mjs - DO NOT EDIT
export const PARTIAL_REGISTRY = {
${partialBlocks.join(",\n")}
} as const;

export type PartialName = keyof typeof PARTIAL_REGISTRY;
export type PartialIds<K extends PartialName> = keyof typeof PARTIAL_REGISTRY[K]["ids"];
export type PartialFields<K extends PartialName> = keyof typeof PARTIAL_REGISTRY[K]["fields"];
`;

writeFileSync(OUTPUT_FILE, outputTs, "utf-8");
console.log(`Validated and compiled ${files.length} HTML partials -> ${OUTPUT_FILE}`);

```

---

#### 2. What `src/partials.generated.ts` Looks Like After Running `node build-partials.mjs`

When you run `node build-partials.mjs` against `partials/items-view.html`, it automatically generates:

```typescript
// AUTO-GENERATED BY build-partials.mjs - DO NOT EDIT
export const PARTIAL_REGISTRY = {
  "items-view": {
    html: "<section class=\"panel\"><h2>Xestión de Tarefas</h2>...</section>",
    ids: {} as Record<"item-form" | "items-tbody" | "row-template", HTMLElement>,
    fields: {} as Record<"id" | "titulo" | "estado", string>
  }
} as const;

export type PartialName = keyof typeof PARTIAL_REGISTRY;
export type PartialIds<K extends PartialName> = keyof typeof PARTIAL_REGISTRY[K]["ids"];
export type PartialFields<K extends PartialName> = keyof typeof PARTIAL_REGISTRY[K]["fields"];

```

---

#### 3. Type-Safe DOM Binding in `src/app.ts`

Now your TypeScript code gets **full autocomplete and compile-time checks** on HTML IDs and `data-field` attributes:

```typescript
import {
  PARTIAL_REGISTRY,
  PartialName,
  PartialIds,
  PartialFields
} from "./partials.generated.js";

function mountPartial<K extends PartialName>(name: K, container: HTMLElement) {
  container.innerHTML = PARTIAL_REGISTRY[name].html;

  return {
    getById<T extends HTMLElement>(id: PartialIds<K>): T {
      const el = container.querySelector(`#${String(id)}`);
      if (!el) throw new Error(`Missing element #${String(id)}`);
      return el as T;
    },
    fillTemplate(
      templateId: PartialIds<K>,
      values: Record<PartialFields<K>, string | number>
    ): DocumentFragment {
      const tpl = this.getById<HTMLTemplateElement>(templateId);
      const clone = tpl.content.cloneNode(true) as DocumentFragment;

      for (const [field, val] of Object.entries(values)) {
        const target = clone.querySelector(`[data-field="${field}"]`);
        if (target) target.textContent = String(val);
      }
      return clone;
    }
  };
}

// Usage in your app:
const appRoot = document.getElementById("app")!;
const view = mountPartial("items-view", appRoot);

// TypeScript autocompletes ONLY "item-form" | "items-tbody" | "row-template"
const tbody = view.getById<HTMLTableSectionElement>("items-tbody");

// TypeScript forces you to provide "id", "titulo", and "estado" — typos fail at compile time!
const row = view.fillTemplate("row-template", {
  id: 1,
  titulo: "Validación HTML + TS completa",
  estado: "Listo"
});

tbody.appendChild(row);

```

### Verification Steps

1. **Test HTML Validation Failure:** Open `partials/items-view.html`, delete a closing `</tr>` tag or duplicate `id="items-tbody"`, and run:
```bash
node build-partials.mjs

```


Confirm the script exits with code `1` and prints the exact file and line number of the broken tag.
2. **Test TypeScript Contract Enforcement:** Restore `partials/items-view.html`, run `node build-partials.mjs`, then change `"titulo"` to `"titlo"` in `src/app.ts` and run:
```bash
npx tsc --noEmit

```


Confirm TypeScript immediately reports `Object literal may only specify known properties, and '"titlo"' does not exist in type 'Record<"id" | "titulo" | "estado", string | number>'`.