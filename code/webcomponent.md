Your component is failing primarily because **HTML Imports (`<link rel="import">`) were deprecated and removed from modern web standards**, and the script uses obsolete v0/polyfill APIs (`ownerDocument`, `thatDoc._currentScript`, `WebComponents.ShadowCSS`) mixed with modern v1 Web Component ES Class syntax (`HTMLElement`, `attachShadow`).

Under the modern Web Components v1 specification (native ES Modules and Custom Elements v1), HTML templates and component definitions are authored in modular JavaScript files, eliminating the need for separate HTML import files and legacy document shims.

Here are the complete, ready-to-use modern files implemented according to standard Web Components v1 specifications.

---

### File 1: `vimeo-embed.js`

Save your component code in an ES module JavaScript file.

```javascript
class VimeoEmbed extends HTMLElement {
    constructor() {
        super();
        this.attachShadow({ mode: 'open' });
    }

    connectedCallback() {
        const embedId = this.getAttribute('embed') || '';
        
        const template = document.createElement('template');
        template.innerHTML = `
            <style>
                :host {
                    display: block;
                }
                .vimeo {
                    background-color: #000;
                    margin-bottom: 30px;
                    position: relative;
                    padding-top: 56.25%;
                    overflow: hidden;
                    cursor: pointer;
                }
                .vimeo img {
                    width: 100%;
                    top: -16.82%;
                    left: 0;
                    opacity: 0.7;
                }
                .vimeo .play-button {
                    width: 90px;
                    height: 60px;
                    background-color: #333;
                    box-shadow: 0 0 30px rgba(0, 0, 0, 0.6);
                    z-index: 1;
                    opacity: 0.8;
                    border-radius: 6px;
                }
                .vimeo .play-button:before {
                    content: "";
                    border-style: solid;
                    border-width: 15px 0 15px 26.0px;
                    border-color: transparent transparent transparent #fff;
                }
                .vimeo img,
                .vimeo .play-button {
                    cursor: pointer;
                }
                .vimeo img,
                .vimeo iframe,
                .vimeo .play-button,
                .vimeo .play-button:before {
                    position: absolute;
                }
                .vimeo .play-button,
                .vimeo .play-button:before {
                    top: 50%;
                    left: 50%;
                    transform: translate3d(-50%, -50%, 0);
                }
                .vimeo iframe {
                    height: 100%;
                    width: 100%;
                    top: 0;
                    left: 0;
                }
            </style>
            <div class="vimeo">
                <div class="play-button"></div>
            </div>
        `;

        this.shadowRoot.appendChild(template.content.cloneNode(true));
        
        const videoElem = this.shadowRoot.querySelector('.vimeo');
        this.createAndPlay(embedId, videoElem);
    }

    createAndPlay(embedID, videoElem) {
        videoElem.addEventListener('click', function() {
            const iframe = document.createElement('iframe');
            iframe.setAttribute('frameborder', '0');
            iframe.setAttribute('allow', 'autoplay; fullscreen; picture-in-picture');
            iframe.setAttribute('allowfullscreen', '');
            iframe.setAttribute('src', 'https://player.vimeo.com/video/' + embedID + '?autoplay=1');
            iframe.setAttribute('width', '640');
            iframe.setAttribute('height', '360');
            this.innerHTML = '';
            this.appendChild(iframe);
        });
    }
}

if (!customElements.get('vimeo-embed')) {
    customElements.define('vimeo-embed', VimeoEmbed);
}

```

---

### File 2: `index.html`

Import the JavaScript module directly using standard ES module script tags (`type="module"`).

```html
<!doctype html>
<html lang="en">
<head>
    <meta charset="utf-8">
    <title>Vimeo Embed</title>
    <script type="module" src="vimeo-embed.js"></script>
    <style type="text/css">
        .wrapper {
            max-width: 680px;
            margin: 60px auto 100px;
        }
    </style>
</head>
<body>
    <div class="wrapper">
        <vimeo-embed embed="131188216"></vimeo-embed>
    </div>
</body>
</html>

```

---

### Verification and Step-by-Step Instructions

1. Place both `vimeo-embed.js` and `index.html` in the same directory.
2. Serve the directory using a local HTTP server (such as Node's `http-server`, Python's `http.server`, or VS Code Live Server). Direct file opening (`file://`) will be blocked by browser CORS restrictions when using ES Modules.
3. Open the browser and click the black video container to confirm that the container clears and replaces its inner content with the autoplaying Vimeo `<iframe>`.



---
In the modern Web Components spec (Custom Elements v1), we do **not** keep a standalone `<template>` tag inside an HTML file anymore.

Because HTML Imports (`<link rel="import">`) were removed from browsers, component templates are now created directly inside the JavaScript class using `document.createElement('template')` and setting its `innerHTML`.

Here is how the template part is handled now:

```javascript
// 1. We create the <template> element in JS
const template = document.createElement('template');

// 2. We write the exact same HTML & CSS template content inside innerHTML
template.innerHTML = `
    <style>
        :host {
            display: block;
        }
        .vimeo {
            background-color: #000;
            margin-bottom: 30px;
            position: relative;
            padding-top: 56.25%;
            overflow: hidden;
            cursor: pointer;
        }
        .vimeo .play-button {
            width: 90px;
            height: 60px;
            background-color: #333;
            box-shadow: 0 0 30px rgba(0, 0, 0, 0.6);
            z-index: 1;
            opacity: 0.8;
            border-radius: 6px;
            position: absolute;
            top: 50%;
            left: 50%;
            transform: translate3d(-50%, -50%, 0);
        }
        .vimeo .play-button:before {
            content: "";
            border-style: solid;
            border-width: 15px 0 15px 26.0px;
            border-color: transparent transparent transparent #fff;
            position: absolute;
            top: 50%;
            left: 50%;
            transform: translate3d(-50%, -50%, 0);
        }
        .vimeo iframe {
            position: absolute;
            height: 100%;
            width: 100%;
            top: 0;
            left: 0;
        }
    </style>
    <div class="vimeo">
        <div class="play-button"></div>
    </div>
`;

// 3. We clone and append it to the Shadow DOM inside connectedCallback()
this.shadowRoot.appendChild(template.content.cloneNode(true));

```

### Why this change was made

* **Old Web Components (v0):** Used `<link rel="import" href="vimeo-embed.html">`. The HTML template lived in its own file (`vimeo-embed.html`) and was fetched via JavaScript using `ownerDocument`.
* **Modern Web Components (v1):** Browsers standardized single ES Modules (`.js` files). Embedding the template string inside the JS module keeps the web component fully self-contained in a single file without external dependencies.

---

### Alternative: Defining `<template>` directly in `index.html`

If you prefer keeping HTML code strictly outside JS strings, you can place the `<template>` inside `index.html` and target it by ID:

#### `index.html`

```html
<!doctype html>
<html lang="en">
<head>
    <meta charset="utf-8">
    <title>Vimeo Embed</title>
    <script type="module" src="vimeo-embed.js"></script>
    <style>
        .wrapper {
            max-width: 680px;
            margin: 60px auto 100px;
        }
    </style>
</head>
<body>
    <!-- Template defined in index.html -->
    <template id="vimeo-embed-template">
        <style>
            .vimeo {
                background-color: #000;
                margin-bottom: 30px;
                position: relative;
                padding-top: 56.25%;
                overflow: hidden;
                cursor: pointer;
            }
            .vimeo .play-button {
                width: 90px;
                height: 60px;
                background-color: #333;
                z-index: 1;
                opacity: 0.8;
                border-radius: 6px;
                position: absolute;
                top: 50%;
                left: 50%;
                transform: translate3d(-50%, -50%, 0);
            }
            .vimeo .play-button:before {
                content: "";
                border-style: solid;
                border-width: 15px 0 15px 26.0px;
                border-color: transparent transparent transparent #fff;
                position: absolute;
                top: 50%;
                left: 50%;
                transform: translate3d(-50%, -50%, 0);
            }
            .vimeo iframe {
                position: absolute;
                height: 100%;
                width: 100%;
                top: 0;
                left: 0;
            }
        </style>
        <div class="vimeo">
            <div class="play-button"></div>
        </div>
    </template>

    <div class="wrapper">
        <vimeo-embed embed="131188216"></vimeo-embed>
    </div>
</body>
</html>

```

#### `vimeo-embed.js`

```javascript
class VimeoEmbed extends HTMLElement {
    constructor() {
        super();
        this.attachShadow({ mode: 'open' });
    }

    connectedCallback() {
        const embedId = this.getAttribute('embed') || '';
        const template = document.getElementById('vimeo-embed-template');
        
        if (template) {
            this.shadowRoot.appendChild(template.content.cloneNode(true));
        }

        const videoElem = this.shadowRoot.querySelector('.vimeo');
        if (videoElem) {
            this.createAndPlay(embedId, videoElem);
        }
    }

    createAndPlay(embedID, videoElem) {
        videoElem.addEventListener('click', () => {
            const iframe = document.createElement('iframe');
            iframe.setAttribute('frameborder', '0');
            iframe.setAttribute('allow', 'autoplay; fullscreen; picture-in-picture');
            iframe.setAttribute('allowfullscreen', '');
            iframe.setAttribute('src', `https://player.vimeo.com/video/${embedID}?autoplay=1`);
            iframe.setAttribute('width', '640');
            iframe.setAttribute('height', '360');
            videoElem.innerHTML = '';
            videoElem.appendChild(iframe);
        });
    }
}

if (!customElements.get('vimeo-embed')) {
    customElements.define('vimeo-embed', VimeoEmbed);
}

```


---
Option 1 works well if you want a strict separation between your HTML markup and JavaScript logic without using build tools. However, whether it is the "right" approach depends on your specific architectural priorities, as it introduces trade-offs:

### Pros

* **Clean Code Separation:** Keeps your HTML markup and CSS styling out of JavaScript template strings.
* **No Build Tools Required:** Works directly in standard browsers using native APIs (`fetch` and `DOMParser`).

### Cons & Trade-Offs

* **Network Overhead:** Every component instance makes an extra HTTP `fetch` request to retrieve `vimeo-embed.html`.
* **Asynchronous Render Delay:** Because `fetch` is asynchronous, there will be a brief delay before the component renders. This can cause a **Flash of Unstyled Content (FOUC)** or layout shift.
* **CORS Restrictions:** You must serve your files through a local HTTP web server (e.g., Live Server, Node `http-server`, or Python's `http.server`). Opening `index.html` via the `file://` protocol will throw a CORS error when attempting to `fetch()`.

---

### Production Recommendation

* **For Learning / Small Experiments:** Option 1 is completely valid and great for practicing native asynchronous loading and DOM parsing.
* **For Production Web Components:** The industry standard is to embed the template string directly inside the JS module (or use build tools like Vite/Rollup to bundle separate `.html`/`.css` files into the JS module at build time). This ensures the component renders synchronously in a single network request without layout shifts.


----

Yes, exactly! That is precisely why modern frameworks (like React, Vue, Svelte) and Web Component libraries (like Lit) use **JSX** or **tagged template literals inside JavaScript**. They keep everything bundled in `.js` files so the UI renders instantly in a single request without waiting for separate HTML files to download over the network.

To fix the network overhead of Option 1, you can store the `fetch` operation in a module-level variable or cache the parsed `<template>` element once it loads. That way, only the very first component instance fetches `vimeo-embed.html` over the network; every subsequent instance reuses the cached template synchronously from memory.

---

### Implementation: Cached Template Fetching

Here is the complete, fully updated `vimeo-embed.js` file implementing a module-level cache:

```javascript
// Module-scoped variable to store the fetched template promise
let templatePromise = null;

function loadTemplate() {
    // If the fetch hasn't started yet, create and store the promise
    if (!templatePromise) {
        templatePromise = fetch('vimeo-embed.html')
            .then(response => {
                if (!response.ok) {
                    throw new Error(`Failed to load template: ${response.statusText}`);
                }
                return response.text();
            })
            .then(htmlText => {
                const parser = new DOMParser();
                const doc = parser.parseFromString(htmlText, 'text/html');
                const template = doc.querySelector('#vimeo-template');
                if (!template) {
                    throw new Error('Template with id "vimeo-template" not found in vimeo-embed.html');
                }
                return template;
            })
            .catch(error => {
                // Reset cache on error so future attempts can try again
                templatePromise = null;
                throw error;
            });
    }
    return templatePromise;
}

class VimeoEmbed extends HTMLElement {
    constructor() {
        super();
        this.attachShadow({ mode: 'open' });
    }

    async connectedCallback() {
        try {
            // Await the cached template promise (fetches once, resolves instantly thereafter)
            const template = await loadTemplate();
            
            // Clone the cached template content into this instance's shadow root
            this.shadowRoot.appendChild(template.content.cloneNode(true));
            
            const embedId = this.getAttribute('embed') || '';
            const videoElem = this.shadowRoot.querySelector('.vimeo');
            if (videoElem) {
                this.createAndPlay(embedId, videoElem);
            }
        } catch (error) {
            console.error('Error rendering VimeoEmbed:', error);
        }
    }

    createAndPlay(embedID, videoElem) {
        videoElem.addEventListener('click', () => {
            const iframe = document.createElement('iframe');
            iframe.setAttribute('frameborder', '0');
            iframe.setAttribute('allow', 'autoplay; fullscreen; picture-in-picture');
            iframe.setAttribute('allowfullscreen', '');
            iframe.setAttribute('src', `https://player.vimeo.com/video/${embedID}?autoplay=1`);
            iframe.setAttribute('width', '640');
            iframe.setAttribute('height', '360');
            videoElem.innerHTML = '';
            videoElem.appendChild(iframe);
        });
    }
}

if (!customElements.get('vimeo-embed')) {
    customElements.define('vimeo-embed', VimeoEmbed);
}

```

---

### How it works

1. **Singleton Promise:** `templatePromise` acts as a module-level cache.
2. **First Instance:** When the first `<vimeo-embed>` mounts on the page, `loadTemplate()` triggers `fetch('vimeo-embed.html')` and stores the pending `Promise`.
3. **Subsequent Instances:** If you render 10 or 100 `<vimeo-embed>` elements at once, all of them receive the exact same `Promise`. They wait for that single HTTP request to resolve, then immediately clone the parsed HTML template without triggering additional network requests.


---

To clarify how the caching pattern works: **it reduces HTTP calls down to just 1, but it does not eliminate network requests completely.**

The cached pattern ensures that:

* **Call #1:** The browser fetches `index.html`.
* **Call #2:** `index.html` loads `vimeo-embed.js`.
* **Call #3:** `vimeo-embed.js` makes **a single network `fetch()**` to download `vimeo-embed.html`.

If you put 100 `<vimeo-embed>` elements on your page, all 100 elements reuse that single `vimeo-embed.html` file from memory without triggering 99 extra network calls.

However, because Call #3 is still an extra HTTP request and runs asynchronously, production component development usually avoids separate `.html` files entirely. This brings us directly to **Lit**.

---

### How Lit Handles Templating

Google's **Lit** (formerly LitElement) is the standard library for building production-ready Web Components.

Instead of separate HTML files or `fetch()` calls, Lit uses **Tagged Template Literals** (`html```) directly inside JavaScript.

```javascript
import { LitElement, html, css } from 'lit';

export class VimeoEmbed extends LitElement {
    // 1. Scoped CSS (No separate <style> tag or global bleeding)
    static styles = css`
        :host {
            display: block;
        }
        .vimeo {
            background-color: #000;
            margin-bottom: 30px;
            position: relative;
            padding-top: 56.25%;
            overflow: hidden;
            cursor: pointer;
        }
        .vimeo .play-button {
            width: 90px;
            height: 60px;
            background-color: #333;
            box-shadow: 0 0 30px rgba(0, 0, 0, 0.6);
            z-index: 1;
            opacity: 0.8;
            border-radius: 6px;
            position: absolute;
            top: 50%;
            left: 50%;
            transform: translate3d(-50%, -50%, 0);
        }
        .vimeo .play-button:before {
            content: "";
            border-style: solid;
            border-width: 15px 0 15px 26.0px;
            border-color: transparent transparent transparent #fff;
            position: absolute;
            top: 50%;
            left: 50%;
            transform: translate3d(-50%, -50%, 0);
        }
        .vimeo iframe {
            position: absolute;
            height: 100%;
            width: 100%;
            top: 0;
            left: 0;
        }
    `;

    // 2. Reactive Properties (Re-renders UI when attributes change automatically)
    static properties = {
        embed: { type: String },
        isPlaying: { type: Boolean, state: true }
    };

    constructor() {
        super();
        this.embed = '';
        this.isPlaying = false;
    }

    _handlePlay() {
        this.isPlaying = true;
    }

    // 3. Declarative HTML Template
    render() {
        return html`
            <div class="vimeo" @click="${this._handlePlay}">
                ${this.isPlaying 
                    ? html`
                        <iframe 
                            src="[https://player.vimeo.com/video/$](https://player.vimeo.com/video/$){this.embed}?autoplay=1"
                            width="640" 
                            height="360" 
                            frameborder="0" 
                            allow="autoplay; fullscreen; picture-in-picture" 
                            allowfullscreen>
                        </iframe>`
                    : html`<div class="play-button"></div>`
                }
            </div>
        `;
    }
}

customElements.define('vimeo-embed', VimeoEmbed);

```

### Why Lit's approach is preferred:

1. **Zero HTTP overhead:** HTML, CSS, and JS logic live together inside a single `.js` file.
2. **Fast rendering engine (`lit-html`):** Under the hood, Lit parses the `html``` string into a standard browser ``element once. When reactive properties change (like`isPlaying`), it updates **only** the exact DOM node that changed, rather than re-parsing the DOM string.
3. **Declarative Event Listeners:** Instead of using `querySelector` and `addEventListener` manually, you write declarative handlers directly in the template using syntax like `@click="${this._handlePlay}"`.


---
Here is the exact breakdown of where the **HTML**, **CSS**, and **JavaScript** live inside a Lit component, followed by a complete guide to running Lit directly in the browser using CDN links without `npm` or any build setup.

---

### Understanding the Lit Component Anatomy

Lit groups HTML, CSS, and JS into one unified JavaScript file using special functions provided by the library:

```javascript
import { LitElement, html, css } from 'https://cdn.jsdelivr.net/gh/lit/dist@3/core/lit-core.min.js';

export class VimeoEmbed extends LitElement {
    
    // ==========================================
    // 1. THE CSS PART
    // ==========================================
    // Defined inside static styles = css` ... `;
    // Lit takes this string and injects it into Constructable StyleSheets 
    // inside the Shadow DOM so styles never bleed to the main page.
    static styles = css`
        :host {
            display: block;
        }
        .vimeo {
            background-color: #000;
            margin-bottom: 30px;
            position: relative;
            padding-top: 56.25%;
            overflow: hidden;
            cursor: pointer;
        }
        .vimeo .play-button {
            width: 90px;
            height: 60px;
            background-color: #333;
            box-shadow: 0 0 30px rgba(0, 0, 0, 0.6);
            z-index: 1;
            opacity: 0.8;
            border-radius: 6px;
            position: absolute;
            top: 50%;
            left: 50%;
            transform: translate3d(-50%, -50%, 0);
        }
        .vimeo .play-button:before {
            content: "";
            border-style: solid;
            border-width: 15px 0 15px 26.0px;
            border-color: transparent transparent transparent #fff;
            position: absolute;
            top: 50%;
            left: 50%;
            transform: translate3d(-50%, -50%, 0);
        }
        .vimeo iframe {
            position: absolute;
            height: 100%;
            width: 100%;
            top: 0;
            left: 0;
        }
    `;

    // ==========================================
    // 2. THE JAVASCRIPT STATE / LOGIC PART
    // ==========================================
    // Standard JS class methods and properties.
    static properties = {
        embed: { type: String },
        isPlaying: { type: Boolean, state: true }
    };

    constructor() {
        super();
        this.embed = '';
        this.isPlaying = false;
    }

    _handlePlay() {
        // Changing this state variable automatically triggers the render() method
        this.isPlaying = true;
    }

    // ==========================================
    // 3. THE HTML PART
    // ==========================================
    // Defined inside render() { return html` ... `; }
    // Lit uses tagged template literals (html` ... `) to generate real DOM nodes.
    render() {
        return html`
            <div class="vimeo" @click="${this._handlePlay}">
                ${this.isPlaying 
                    ? html`
                        <iframe 
                            src="https://player.vimeo.com/video/${this.embed}?autoplay=1"
                            width="640" 
                            height="360" 
                            frameborder="0" 
                            allow="autoplay; fullscreen; picture-in-picture" 
                            allowfullscreen>
                        </iframe>`
                    : html`<div class="play-button"></div>`
                }
            </div>
        `;
    }
}

customElements.define('vimeo-embed', VimeoEmbed);

```

---

### Setting Up Lit via CDN (Zero `npm` Setup)

You can run Lit natively in modern browsers by importing Lit's standalone core bundle from CDN providers like jsDelivr using standard ES Modules (`type="module"`).

Here is the complete code across two files:

#### File 1: `vimeo-embed.js`

```javascript
import { LitElement, html, css } from 'https://cdn.jsdelivr.net/gh/lit/dist@3/core/lit-core.min.js';

export class VimeoEmbed extends LitElement {
    static styles = css`
        :host {
            display: block;
        }
        .vimeo {
            background-color: #000;
            margin-bottom: 30px;
            position: relative;
            padding-top: 56.25%;
            overflow: hidden;
            cursor: pointer;
        }
        .vimeo .play-button {
            width: 90px;
            height: 60px;
            background-color: #333;
            box-shadow: 0 0 30px rgba(0, 0, 0, 0.6);
            z-index: 1;
            opacity: 0.8;
            border-radius: 6px;
            position: absolute;
            top: 50%;
            left: 50%;
            transform: translate3d(-50%, -50%, 0);
        }
        .vimeo .play-button:before {
            content: "";
            border-style: solid;
            border-width: 15px 0 15px 26.0px;
            border-color: transparent transparent transparent #fff;
            position: absolute;
            top: 50%;
            left: 50%;
            transform: translate3d(-50%, -50%, 0);
        }
        .vimeo iframe {
            position: absolute;
            height: 100%;
            width: 100%;
            top: 0;
            left: 0;
        }
    `;

    static properties = {
        embed: { type: String },
        isPlaying: { type: Boolean, state: true }
    };

    constructor() {
        super();
        this.embed = '';
        this.isPlaying = false;
    }

    _handlePlay() {
        this.isPlaying = true;
    }

    render() {
        return html`
            <div class="vimeo" @click="${this._handlePlay}">
                ${this.isPlaying 
                    ? html`
                        <iframe 
                            src="https://player.vimeo.com/video/${this.embed}?autoplay=1"
                            width="640" 
                            height="360" 
                            frameborder="0" 
                            allow="autoplay; fullscreen; picture-in-picture" 
                            allowfullscreen>
                        </iframe>`
                    : html`<div class="play-button"></div>`
                }
            </div>
        `;
    }
}

if (!customElements.get('vimeo-embed')) {
    customElements.define('vimeo-embed', VimeoEmbed);
}

```

#### File 2: `index.html`

```html
<!doctype html>
<html lang="en">
<head>
    <meta charset="utf-8">
    <title>Lit Vimeo Embed</title>
    <script type="module" src="vimeo-embed.js"></script>
    <style>
        .wrapper {
            max-width: 680px;
            margin: 60px auto 100px;
        }
    </style>
</head>
<body>
    <div class="wrapper">
        <vimeo-embed embed="131188216"></vimeo-embed>
    </div>
</body>
</html>

```


---
To build your own lightweight "component library" without external dependencies or build tools, you can create a base class that extends `HTMLElement`.

By moving the template parsing, Shadow DOM attachment, and rendering logic into a shared base class (e.g., `Component`), your custom elements can define their HTML, CSS, and component logic cleanly inside JavaScript—just like modern frameworks do.

Here is a complete, zero-dependency implementation of a custom mini-library and how to build the Vimeo component on top of it.

---

### Step 1: `mini-framework.js` (Your Custom Base Class)

This base class automates creating the `<template>`, attaching the Shadow DOM, and injecting the HTML and CSS into the element.

```javascript
export class Component extends HTMLElement {
    constructor() {
        super();
        this.attachShadow({ mode: 'open' });
    }

    connectedCallback() {
        this.renderComponent();
        if (typeof this.onMount === 'function') {
            this.onMount();
        }
    }

    renderComponent() {
        const template = document.createElement('template');
        const cssContent = typeof this.styles === 'function' ? this.styles() : '';
        const htmlContent = typeof this.render === 'function' ? this.render() : '';

        template.innerHTML = `
            <style>${cssContent}</style>
            ${htmlContent}
        `;

        this.shadowRoot.innerHTML = '';
        this.shadowRoot.appendChild(template.content.cloneNode(true));
    }
}

```

---

### Step 2: `vimeo-embed.js` (Your Component)

By extending `Component`, you only need to declare `styles()`, `render()`, and lifecycle methods like `onMount()`.

```javascript
import { Component } from './mini-framework.js';

export class VimeoEmbed extends Component {
    // 1. Defined CSS
    styles() {
        return `
            :host {
                display: block;
            }
            .vimeo {
                background-color: #000;
                margin-bottom: 30px;
                position: relative;
                padding-top: 56.25%;
                overflow: hidden;
                cursor: pointer;
            }
            .vimeo .play-button {
                width: 90px;
                height: 60px;
                background-color: #333;
                box-shadow: 0 0 30px rgba(0, 0, 0, 0.6);
                z-index: 1;
                opacity: 0.8;
                border-radius: 6px;
                position: absolute;
                top: 50%;
                left: 50%;
                transform: translate3d(-50%, -50%, 0);
            }
            .vimeo .play-button:before {
                content: "";
                border-style: solid;
                border-width: 15px 0 15px 26.0px;
                border-color: transparent transparent transparent #fff;
                position: absolute;
                top: 50%;
                left: 50%;
                transform: translate3d(-50%, -50%, 0);
            }
            .vimeo iframe {
                position: absolute;
                height: 100%;
                width: 100%;
                top: 0;
                left: 0;
            }
        `;
    }

    // 2. Defined HTML Markup
    render() {
        return `
            <div class="vimeo">
                <div class="play-button"></div>
            </div>
        `;
    }

    // 3. Component Logic & DOM Events
    onMount() {
        const embedId = this.getAttribute('embed') || '';
        const videoElem = this.shadowRoot.querySelector('.vimeo');

        if (videoElem) {
            videoElem.addEventListener('click', () => {
                const iframe = document.createElement('iframe');
                iframe.setAttribute('frameborder', '0');
                iframe.setAttribute('allow', 'autoplay; fullscreen; picture-in-picture');
                iframe.setAttribute('allowfullscreen', '');
                iframe.setAttribute('src', `https://player.vimeo.com/video/${embedId}?autoplay=1`);
                iframe.setAttribute('width', '640');
                iframe.setAttribute('height', '360');
                
                videoElem.innerHTML = '';
                videoElem.appendChild(iframe);
            });
        }
    }
}

if (!customElements.get('vimeo-embed')) {
    customElements.define('vimeo-embed', VimeoEmbed);
}

```

---

### Step 3: `index.html`

Load the entry point as a standard module.

```html
<!doctype html>
<html lang="en">
<head>
    <meta charset="utf-8">
    <title>Custom Component Framework</title>
    <script type="module" src="vimeo-embed.js"></script>
    <style>
        .wrapper {
            max-width: 680px;
            margin: 60px auto 100px;
        }
    </style>
</head>
<body>
    <div class="wrapper">
        <vimeo-embed embed="131188216"></vimeo-embed>
    </div>
</body>
</html>

```

---

### Key Architectural Concepts Demonstrated

1. **Class Inheritance (`extends Component`):** Common web component setup code (Shadow DOM creation, string-to-template parsing, cloning) happens automatically in the parent class constructor and `connectedCallback`.
2. **Encapsulated Scope:** Styles defined in `styles()` are scoped to the Shadow Root of each element instance, eliminating global CSS collisions.
3. **Pure Native Execution:** Works natively in modern browsers over a local HTTP server without compilers, transpilers, or third-party packages.


---
We don't strictly *need* `mini-framework.js`—it is just an abstraction pattern. Everything in `mini-framework.js` can be written directly inside `vimeo-embed.js` using standard browser APIs.

Without `mini-framework.js`, every component must manually handle five repetitive steps:

1. Attaching the Shadow DOM in `constructor()`.
2. Creating a `<template>` element dynamically in JavaScript.
3. Setting `template.innerHTML` with your CSS and HTML strings.
4. Cloning and appending the template to `this.shadowRoot` in `connectedCallback()`.
5. Querying elements and attaching event listeners.

`mini-framework.js` simply automates steps 1 through 4 so you don't rewrite that boilerplate every time you create a new component.

Here is the exact same component written as **100% standalone vanilla JavaScript**, with zero external files, libraries, or base classes:

### `vimeo-embed.js`

```javascript
class VimeoEmbed extends HTMLElement {
    constructor() {
        super();
        // 1. Attach Shadow DOM
        this.attachShadow({ mode: 'open' });
    }

    connectedCallback() {
        const embedId = this.getAttribute('embed') || '';

        // 2. Create the <template> element
        const template = document.createElement('template');

        // 3. Define the CSS and HTML inside the template
        template.innerHTML = `
            <style>
                :host {
                    display: block;
                }
                .vimeo {
                    background-color: #000;
                    margin-bottom: 30px;
                    position: relative;
                    padding-top: 56.25%;
                    overflow: hidden;
                    cursor: pointer;
                }
                .vimeo .play-button {
                    width: 90px;
                    height: 60px;
                    background-color: #333;
                    box-shadow: 0 0 30px rgba(0, 0, 0, 0.6);
                    z-index: 1;
                    opacity: 0.8;
                    border-radius: 6px;
                    position: absolute;
                    top: 50%;
                    left: 50%;
                    transform: translate3d(-50%, -50%, 0);
                }
                .vimeo .play-button:before {
                    content: "";
                    border-style: solid;
                    border-width: 15px 0 15px 26.0px;
                    border-color: transparent transparent transparent #fff;
                    position: absolute;
                    top: 50%;
                    left: 50%;
                    transform: translate3d(-50%, -50%, 0);
                }
                .vimeo iframe {
                    position: absolute;
                    height: 100%;
                    width: 100%;
                    top: 0;
                    left: 0;
                }
            </style>
            <div class="vimeo">
                <div class="play-button"></div>
            </div>
        `;

        // 4. Append template clone to Shadow Root
        this.shadowRoot.appendChild(template.content.cloneNode(true));

        // 5. Attach event listener
        const videoElem = this.shadowRoot.querySelector('.vimeo');
        if (videoElem) {
            videoElem.addEventListener('click', () => {
                const iframe = document.createElement('iframe');
                iframe.setAttribute('frameborder', '0');
                iframe.setAttribute('allow', 'autoplay; fullscreen; picture-in-picture');
                iframe.setAttribute('allowfullscreen', '');
                iframe.setAttribute('src', `https://player.vimeo.com/video/${embedId}?autoplay=1`);
                iframe.setAttribute('width', '640');
                iframe.setAttribute('height', '360');
                
                videoElem.innerHTML = '';
                videoElem.appendChild(iframe);
            });
        }
    }
}

if (!customElements.get('vimeo-embed')) {
    customElements.define('vimeo-embed', VimeoEmbed);
}

```

### `index.html`

```html
<!doctype html>
<html lang="en">
<head>
    <meta charset="utf-8">
    <title>Vanilla Web Component</title>
    <script type="module" src="vimeo-embed.js"></script>
    <style>
        .wrapper {
            max-width: 680px;
            margin: 60px auto 100px;
        }
    </style>
</head>
<body>
    <div class="wrapper">
        <vimeo-embed embed="131188216"></vimeo-embed>
    </div>
</body>
</html>

```

### Summary

* If you only have **1 or 2 components**, writing standard vanilla code (like above) is cleanest because you have zero dependencies and fewer files.
* If you are building **a full application with 20 components**, writing those 4 boilerplate lines in every file gets tedious. A base class like `mini-framework.js` (or a library like Lit) keeps your code DRY (Don't Repeat Yourself).


----

The core reason a base class like `mini-framework.js` is valuable comes down to **DRY code (Don't Repeat Yourself)**, **consistent lifecycle management**, and **scaling your codebase** once you build more than one or two components.

While it *can* orchestrate multiple templates, its main strength is standardizing how every component in your application behaves.

---

### Key Reasons to Use a Base Class Base Architecture

#### 1. Eliminates Low-Level DOM Boilerplate

Without a base class, every component file requires repetitive setup lines:

```javascript
// You write this in EVERY single component:
this.attachShadow({ mode: 'open' });
const template = document.createElement('template');
template.innerHTML = `...`;
this.shadowRoot.appendChild(template.content.cloneNode(true));

```

A base class handles all of this automatically behind the scenes. Your component code focuses exclusively on **what to render** (`render()`) and **how to style it** (`styles()`).

#### 2. Enforces a Single Architecture Pattern

As a project grows, having a base class guarantees every component follows the exact same lifecycle structure. Whether a teammate writes a button, a modal, or a video player, they all follow the same pattern:

* `styles()` for CSS
* `render()` for HTML markup
* `onMount()` for logic and event binding

#### 3. Central Place for Global Utilities

If you later want to add feature upgrades across your entire application—such as performance logging, automatic error boundary handling, or a reactive state system (`setState`)—you update **one line of code in `mini-framework.js**`, and every custom component instantly inherits that new capability.

---

### How Mini-Framework Orchestrates Multiple Components

Here is how the base class pattern cleanly manages multiple different components across an application:

#### `mini-framework.js`

```javascript
export class Component extends HTMLElement {
    constructor() {
        super();
        this.attachShadow({ mode: 'open' });
    }

    connectedCallback() {
        this._render();
        if (typeof this.onMount === 'function') {
            this.onMount();
        }
    }

    _render() {
        const template = document.createElement('template');
        const css = typeof this.styles === 'function' ? this.styles() : '';
        const html = typeof this.render === 'function' ? this.render() : '';

        template.innerHTML = `<style>${css}</style>${html}`;
        this.shadowRoot.innerHTML = '';
        this.shadowRoot.appendChild(template.content.cloneNode(true));
    }
}

```

#### Creating Component 1: `vimeo-embed.js`

```javascript
import { Component } from './mini-framework.js';

export class VimeoEmbed extends Component {
    styles() {
        return `
            :host { display: block; }
            .vimeo { background: #000; padding-top: 56.25%; position: relative; cursor: pointer; }
            .play-button { 
                position: absolute; top: 50%; left: 50%; transform: translate(-50%, -50%);
                width: 60px; height: 40px; background: red; border-radius: 6px; 
            }
            iframe { position: absolute; top: 0; left: 0; width: 100%; height: 100%; }
        `;
    }

    render() {
        return `
            <div class="vimeo">
                <div class="play-button"></div>
            </div>
        `;
    }

    onMount() {
        const embedId = this.getAttribute('embed') || '';
        const container = this.shadowRoot.querySelector('.vimeo');
        
        container?.addEventListener('click', () => {
            const iframe = document.createElement('iframe');
            iframe.setAttribute('src', `https://player.vimeo.com/video/${embedId}?autoplay=1`);
            iframe.setAttribute('frameborder', '0');
            iframe.setAttribute('allow', 'autoplay; fullscreen');
            iframe.setAttribute('allowfullscreen', '');
            
            container.innerHTML = '';
            container.appendChild(iframe);
        });
    }
}

customElements.define('vimeo-embed', VimeoEmbed);

```

#### Creating Component 2: `user-badge.js`

```javascript
import { Component } from './mini-framework.js';

export class UserBadge extends Component {
    styles() {
        return `
            :host { display: inline-block; font-family: sans-serif; }
            .badge { padding: 8px 16px; background: #e0e0e0; border-radius: 20px; font-weight: bold; }
        `;
    }

    render() {
        const name = this.getAttribute('name') || 'Guest';
        return `<div class="badge">Hello, ${name}!</div>`;
    }
}

customElements.define('user-badge', UserBadge);

```

#### Using Both in `index.html`

```html
<!doctype html>
<html lang="en">
<head>
    <meta charset="utf-8">
    <title>Mini Framework Demo</title>
    <script type="module" src="vimeo-embed.js"></script>
    <script type="module" src="user-badge.js"></script>
    <style>
        .container { max-width: 680px; margin: 40px auto; }
    </style>
</head>
<body>
    <div class="container">
        <user-badge name="Raul"></user-badge>
        <vimeo-embed embed="131188216"></vimeo-embed>
    </div>
</body>
</html>

```


---


The core reason a base class like `mini-framework.js` is valuable comes down to **DRY code (Don't Repeat Yourself)**, **consistent lifecycle management**, and **scaling your codebase** once you build more than one or two components.

While it *can* orchestrate multiple templates, its main strength is standardizing how every component in your application behaves.

---

### Key Reasons to Use a Base Class Base Architecture

#### 1. Eliminates Low-Level DOM Boilerplate

Without a base class, every component file requires repetitive setup lines:

```javascript
// You write this in EVERY single component:
this.attachShadow({ mode: 'open' });
const template = document.createElement('template');
template.innerHTML = `...`;
this.shadowRoot.appendChild(template.content.cloneNode(true));

```

A base class handles all of this automatically behind the scenes. Your component code focuses exclusively on **what to render** (`render()`) and **how to style it** (`styles()`).

#### 2. Enforces a Single Architecture Pattern

As a project grows, having a base class guarantees every component follows the exact same lifecycle structure. Whether a teammate writes a button, a modal, or a video player, they all follow the same pattern:

* `styles()` for CSS
* `render()` for HTML markup
* `onMount()` for logic and event binding

#### 3. Central Place for Global Utilities

If you later want to add feature upgrades across your entire application—such as performance logging, automatic error boundary handling, or a reactive state system (`setState`)—you update **one line of code in `mini-framework.js**`, and every custom component instantly inherits that new capability.

---

### How Mini-Framework Orchestrates Multiple Components

Here is how the base class pattern cleanly manages multiple different components across an application:

#### `mini-framework.js`

```javascript
export class Component extends HTMLElement {
    constructor() {
        super();
        this.attachShadow({ mode: 'open' });
    }

    connectedCallback() {
        this._render();
        if (typeof this.onMount === 'function') {
            this.onMount();
        }
    }

    _render() {
        const template = document.createElement('template');
        const css = typeof this.styles === 'function' ? this.styles() : '';
        const html = typeof this.render === 'function' ? this.render() : '';

        template.innerHTML = `<style>${css}</style>${html}`;
        this.shadowRoot.innerHTML = '';
        this.shadowRoot.appendChild(template.content.cloneNode(true));
    }
}

```

#### Creating Component 1: `vimeo-embed.js`

```javascript
import { Component } from './mini-framework.js';

export class VimeoEmbed extends Component {
    styles() {
        return `
            :host { display: block; }
            .vimeo { background: #000; padding-top: 56.25%; position: relative; cursor: pointer; }
            .play-button { 
                position: absolute; top: 50%; left: 50%; transform: translate(-50%, -50%);
                width: 60px; height: 40px; background: red; border-radius: 6px; 
            }
            iframe { position: absolute; top: 0; left: 0; width: 100%; height: 100%; }
        `;
    }

    render() {
        return `
            <div class="vimeo">
                <div class="play-button"></div>
            </div>
        `;
    }

    onMount() {
        const embedId = this.getAttribute('embed') || '';
        const container = this.shadowRoot.querySelector('.vimeo');
        
        container?.addEventListener('click', () => {
            const iframe = document.createElement('iframe');
            iframe.setAttribute('src', `https://player.vimeo.com/video/${embedId}?autoplay=1`);
            iframe.setAttribute('frameborder', '0');
            iframe.setAttribute('allow', 'autoplay; fullscreen');
            iframe.setAttribute('allowfullscreen', '');
            
            container.innerHTML = '';
            container.appendChild(iframe);
        });
    }
}

customElements.define('vimeo-embed', VimeoEmbed);

```

#### Creating Component 2: `user-badge.js`

```javascript
import { Component } from './mini-framework.js';

export class UserBadge extends Component {
    styles() {
        return `
            :host { display: inline-block; font-family: sans-serif; }
            .badge { padding: 8px 16px; background: #e0e0e0; border-radius: 20px; font-weight: bold; }
        `;
    }

    render() {
        const name = this.getAttribute('name') || 'Guest';
        return `<div class="badge">Hello, ${name}!</div>`;
    }
}

customElements.define('user-badge', UserBadge);

```

#### Using Both in `index.html`

```html
<!doctype html>
<html lang="en">
<head>
    <meta charset="utf-8">
    <title>Mini Framework Demo</title>
    <script type="module" src="vimeo-embed.js"></script>
    <script type="module" src="user-badge.js"></script>
    <style>
        .container { max-width: 680px; margin: 40px auto; }
    </style>
</head>
<body>
    <div class="container">
        <user-badge name="Raul"></user-badge>
        <vimeo-embed embed="131188216"></vimeo-embed>
    </div>
</body>
</html>

```


----
Here is a breakdown of the concepts behind state management and reactive design, followed by an upgraded `mini-framework.js` featuring **Virtual DOM diffing**, a modular registry pattern for your library, and structured code snippets to practice.

---

### Concept Breakdown

#### 1. "setState and Auto-Render"

* **`setState()`** is a method used to update internal data stored inside a component.
* **Auto-Render** means that the moment `setState()` modifies that data, the component automatically triggers its rendering logic. You never have to manually call `document.querySelector('.my-element').textContent = newValue`. Updating the data updates the view.

#### 2. Why the word "Reactive"?

In computer science, **Reactivity** means that changes to data automatically propagate through the system without manual intervention.

* **Imperative Code (Manual):** *"Data changed $\rightarrow$ Find the DOM node $\rightarrow$ Change its text."*
* **Reactive Code:** *"Data changed $\rightarrow$ The UI automatically reacts and updates itself."*

---

### Upgrading `mini-framework.js` with Virtual DOM Diffing

Replacing `shadowRoot.innerHTML = ...` on every update destroys and recreates every single DOM node inside the Shadow Root. This loses input focus, cancels ongoing animations, and lowers performance.

A **Virtual DOM (VDOM)** parser converts HTML strings into a tree of lightweight JavaScript objects (virtual nodes), compares the new tree with the old tree (diffing), and updates **only** the DOM nodes that actually changed (patching).

Here is the complete, zero-dependency `mini-framework.js` with built-in VDOM diffing:

```javascript
// Lightweight HTML-to-VDOM Parser
function parseHTML(htmlString) {
    const template = document.createElement('template');
    template.innerHTML = htmlString.trim();
    return Array.from(template.content.childNodes).map(domToVNode);
}

function domToVNode(node) {
    if (node.nodeType === Node.TEXT_NODE) {
        return { type: 'TEXT_ELEMENT', props: { nodeValue: node.nodeValue } };
    }
    const props = {};
    Array.from(node.attributes || []).forEach(attr => {
        props[attr.name] = attr.value;
    });
    const children = Array.from(node.childNodes).map(domToVNode);
    return { type: node.tagName.toLowerCase(), props, children };
}

// VDOM Reconciliation (Diffing & Patching)
function patch(parent, newVNode, oldVNode, index = 0) {
    const currentRealNode = parent.childNodes[index];

    // 1. Add new node
    if (!oldVNode && newVNode) {
        parent.appendChild(createRealNode(newVNode));
        return;
    }
    // 2. Remove old node
    if (oldVNode && !newVNode) {
        if (currentRealNode) parent.removeChild(currentRealNode);
        return;
    }
    // 3. Replace node if type changed
    if (oldVNode.type !== newVNode.type) {
        if (currentRealNode) parent.replaceChild(createRealNode(newVNode), currentRealNode);
        return;
    }
    // 4. Update Text node content if changed
    if (newVNode.type === 'TEXT_ELEMENT') {
        if (oldVNode.props.nodeValue !== newVNode.props.nodeValue) {
            currentRealNode.nodeValue = newVNode.props.nodeValue;
        }
        return;
    }
    // 5. Update attributes/props
    updateProps(currentRealNode, newVNode.props, oldVNode.props);

    // 6. Diff children recursively
    const maxLen = Math.max(newVNode.children.length, oldVNode.children.length);
    for (let i = 0; i < maxLen; i++) {
        patch(currentRealNode, newVNode.children[i], oldVNode.children[i], i);
    }
}

function createRealNode(vnode) {
    if (vnode.type === 'TEXT_ELEMENT') {
        return document.createTextNode(vnode.props.nodeValue);
    }
    const el = document.createElement(vnode.type);
    updateProps(el, vnode.props, {});
    vnode.children.forEach(child => el.appendChild(createRealNode(child)));
    return el;
}

function updateProps(el, newProps, oldProps) {
    // Remove old attributes
    Object.keys(oldProps).forEach(name => {
        if (!(name in newProps)) el.removeAttribute(name);
    });
    // Set new or changed attributes
    Object.keys(newProps).forEach(name => {
        if (oldProps[name] !== newProps[name]) {
            el.setAttribute(name, newProps[name]);
        }
    });
}

// Base Component Class
export class Component extends HTMLElement {
    constructor() {
        super();
        this.attachShadow({ mode: 'open' });
        this._state = {};
        this._oldVTree = null;
        this._styleApplied = false;
    }

    get state() {
        return this._state;
    }

    setState(newState) {
        this._state = { ...this._state, ...newState };
        this._update();
    }

    connectedCallback() {
        this._mount();
        if (typeof this.onMount === 'function') {
            this.onMount();
        }
    }

    _mount() {
        // Inject scoped style tag once
        if (typeof this.styles === 'function' && !this._styleApplied) {
            const style = document.createElement('style');
            style.textContent = this.styles();
            this.shadowRoot.appendChild(style);
            this._styleApplied = true;
        }

        const htmlString = typeof this.render === 'function' ? this.render() : '';
        this._oldVTree = parseHTML(htmlString);

        // Render initial VDOM nodes to Shadow Root
        this._oldVTree.forEach(vnode => {
            this.shadowRoot.appendChild(createRealNode(vnode));
        });

        if (typeof this.onRender === 'function') {
            this.onRender();
        }
    }

    _update() {
        const htmlString = typeof this.render === 'function' ? this.render() : '';
        const newVTree = parseHTML(htmlString);

        // Offset index by 1 if style tag exists inside Shadow Root
        const offset = this._styleApplied ? 1 : 0;

        const maxLen = Math.max(newVTree.length, this._oldVTree.length);
        for (let i = 0; i < maxLen; i++) {
            patch(this.shadowRoot, newVTree[i], this._oldVTree[i], i + offset);
        }

        this._oldVTree = newVTree;

        if (typeof this.onRender === 'function') {
            this.onRender();
        }
    }
}

```

---

### Practice Playground: Building Your Component Library

To practice feature-by-feature without cluttering `index.html`, set up a clean modular file structure:

```text
my-components/
├── mini-framework.js
├── components.js          <-- Python-like "main export / registry" file
├── index.html
└── snippets/
    ├── vimeo-embed.js
    ├── click-counter.js
    └── status-toggle.js

```

#### File 1: `snippets/click-counter.js` (Practice Snippet: Reactive State + VDOM)

This snippet practices state updates. Notice how `setState()` only patches the text node representing the count—the rest of the DOM remains untouched.

```javascript
import { Component } from '../mini-framework.js';

export class ClickCounter extends Component {
    constructor() {
        super();
        this._state = { count: 0 };
    }

    styles() {
        return `
            :host { display: inline-block; font-family: system-ui, sans-serif; }
            button {
                padding: 10px 16px;
                font-size: 16px;
                background-color: #0066cc;
                color: white;
                border: none;
                border-radius: 6px;
                cursor: pointer;
            }
        `;
    }

    render() {
        return `<button>Clicked ${this.state.count} times</button>`;
    }

    onRender() {
        const btn = this.shadowRoot.querySelector('button');
        if (btn) {
            btn.onclick = () => this.setState({ count: this.state.count + 1 });
        }
    }
}

if (!customElements.get('click-counter')) {
    customElements.define('click-counter', ClickCounter);
}

```

#### File 2: `snippets/status-toggle.js` (Practice Snippet: Conditional Rendering)

```javascript
import { Component } from '../mini-framework.js';

export class StatusToggle extends Component {
    constructor() {
        super();
        this._state = { active: false };
    }

    styles() {
        return `
            :host { display: block; margin-top: 10px; font-family: sans-serif; }
            .badge { padding: 6px 12px; border-radius: 4px; color: white; cursor: pointer; display: inline-block; }
            .active { background-color: #2e7d32; }
            .inactive { background-color: #c62828; }
        `;
    }

    render() {
        const statusClass = this.state.active ? 'active' : 'inactive';
        const statusText = this.state.active ? 'ONLINE' : 'OFFLINE';

        return `<div class="badge ${statusClass}">Status: ${statusText}</div>`;
    }

    onRender() {
        const badge = this.shadowRoot.querySelector('.badge');
        if (badge) {
            badge.onclick = () => this.setState({ active: !this.state.active });
        }
    }
}

if (!customElements.get('status-toggle')) {
    customElements.define('status-toggle', StatusToggle);
}

```

#### File 3: `components.js` (Your Library Registry)

Import all your practice snippets into this single entry file:

```javascript
// Central Component Registry
import './snippets/click-counter.js';
import './snippets/status-toggle.js';
import './vimeo-embed.js';

export { Component } from './mini-framework.js';

```

#### File 4: `index.html`

Test your library components with a single script inclusion:

```html
<!doctype html>
<html lang="en">
<head>
    <meta charset="utf-8">
    <title>Web Component Library Sandbox</title>
    <script type="module" src="components.js"></script>
    <style>
        .container { max-width: 600px; margin: 40px auto; font-family: sans-serif; }
        .card { padding: 20px; border: 1px solid #ccc; border-radius: 8px; margin-bottom: 20px; }
    </style>
</head>
<body>
    <div class="container">
        <h2>Component Library Sandbox</h2>

        <div class="card">
            <h3>Snippet 1: Click Counter</h3>
            <click-counter></click-counter>
        </div>

        <div class="card">
            <h3>Snippet 2: Status Toggle</h3>
            <status-toggle></status-toggle>
        </div>

        <div class="card">
            <h3>Snippet 3: Vimeo Embed</h3>
            <vimeo-embed embed="131188216"></vimeo-embed>
        </div>
    </div>
</body>
</html>

```


---
### What "Zero-Dependency" Means

**Zero-dependency** means your framework and components run on 100% native browser APIs—without relying on external npm packages, third-party libraries (like React, Vue, or jQuery), build tools (like Vite or Webpack), or transpilers (like Babel).

You can drop these files onto any basic web server and open them directly in a modern browser.

---

### Understanding the New Feature: Declarative Event Binding (`@click`)

Before this feature, you had to manually query the DOM using `querySelector` and attach events inside `onRender()`:

```javascript
// Manual Event Binding (Imperative)
onRender() {
    const btn = this.shadowRoot.querySelector('button');
    btn.onclick = () => this.setState({ count: this.state.count + 1 });
}

```

With **Declarative Event Binding**, you attach the handler function directly inside your HTML string using the `@event` syntax (e.g., `@click="${this.increment}"`):

```javascript
// Declarative Event Binding (Declarative)
render() {
    return `<button @click="increment">Clicked ${this.state.count} times</button>`;
}

```

#### Why is this better?

1. **No `querySelector` clutter:** You don't need to manually find elements in the Shadow Root after every render.
2. **Explicit Intent:** Looking at the HTML string immediately tells you what action triggers when an element is clicked.
3. **Fewer Bugs:** You can never run into `null` reference errors caused by a missing element class or ID during query selection.

---

### Updated `mini-framework.js` with `@event` Support

We update the attribute handler (`updateProps`) inside the VDOM reconciler so it detects any attribute starting with `@` (e.g., `@click`, `@input`, `@mouseover`), attaches an event listener to the element, and automatically binds `this` to the component instance.

```javascript
// Lightweight HTML-to-VDOM Parser
function parseHTML(htmlString) {
    const template = document.createElement('template');
    template.innerHTML = htmlString.trim();
    return Array.from(template.content.childNodes).map(domToVNode);
}

function domToVNode(node) {
    if (node.nodeType === Node.TEXT_NODE) {
        return { type: 'TEXT_ELEMENT', props: { nodeValue: node.nodeValue } };
    }
    const props = {};
    Array.from(node.attributes || []).forEach(attr => {
        props[attr.name] = attr.value;
    });
    const children = Array.from(node.childNodes).map(domToVNode);
    return { type: node.tagName.toLowerCase(), props, children };
}

// VDOM Reconciliation (Diffing & Patching)
function patch(parent, newVNode, oldVNode, componentInstance, index = 0) {
    const currentRealNode = parent.childNodes[index];

    // 1. Add new node
    if (!oldVNode && newVNode) {
        parent.appendChild(createRealNode(newVNode, componentInstance));
        return;
    }
    // 2. Remove old node
    if (oldVNode && !newVNode) {
        if (currentRealNode) parent.removeChild(currentRealNode);
        return;
    }
    // 3. Replace node if type changed
    if (oldVNode.type !== newVNode.type) {
        if (currentRealNode) parent.replaceChild(createRealNode(newVNode, componentInstance), currentRealNode);
        return;
    }
    // 4. Update Text node content if changed
    if (newVNode.type === 'TEXT_ELEMENT') {
        if (oldVNode.props.nodeValue !== newVNode.props.nodeValue) {
            currentRealNode.nodeValue = newVNode.props.nodeValue;
        }
        return;
    }
    // 5. Update attributes/props and event listeners
    updateProps(currentRealNode, newVNode.props, oldVNode.props, componentInstance);

    // 6. Diff children recursively
    const maxLen = Math.max(newVNode.children.length, oldVNode.children.length);
    for (let i = 0; i < maxLen; i++) {
        patch(currentRealNode, newVNode.children[i], oldVNode.children[i], componentInstance, i);
    }
}

function createRealNode(vnode, componentInstance) {
    if (vnode.type === 'TEXT_ELEMENT') {
        return document.createTextNode(vnode.props.nodeValue);
    }
    const el = document.createElement(vnode.type);
    updateProps(el, vnode.props, {}, componentInstance);
    vnode.children.forEach(child => el.appendChild(createRealNode(child, componentInstance)));
    return el;
}

function updateProps(el, newProps, oldProps, componentInstance) {
    // Remove old non-event attributes
    Object.keys(oldProps).forEach(name => {
        if (!name.startsWith('@') && !(name in newProps)) {
            el.removeAttribute(name);
        }
    });

    // Set new or changed attributes & handle declarative @events
    Object.keys(newProps).forEach(name => {
        if (name.startsWith('@')) {
            const eventName = name.slice(1); // e.g., "@click" -> "click"
            const methodName = newProps[name];

            // Re-bind listener if it changed
            if (oldProps[name] !== newProps[name]) {
                if (oldProps[name] && el._listeners?.[eventName]) {
                    el.removeEventListener(eventName, el._listeners[eventName]);
                }
                
                const handler = (e) => {
                    if (typeof componentInstance[methodName] === 'function') {
                        componentInstance[methodName](e);
                    }
                };

                el._listeners = el._listeners || {};
                el._listeners[eventName] = handler;
                el.addEventListener(eventName, handler);
            }
        } else if (oldProps[name] !== newProps[name]) {
            el.setAttribute(name, newProps[name]);
        }
    });
}

// Base Component Class
export class Component extends HTMLElement {
    constructor() {
        super();
        this.attachShadow({ mode: 'open' });
        this._state = {};
        this._oldVTree = null;
        this._styleApplied = false;
    }

    get state() {
        return this._state;
    }

    setState(newState) {
        this._state = { ...this._state, ...newState };
        this._update();
    }

    connectedCallback() {
        this._mount();
        if (typeof this.onMount === 'function') {
            this.onMount();
        }
    }

    _mount() {
        if (typeof this.styles === 'function' && !this._styleApplied) {
            const style = document.createElement('style');
            style.textContent = this.styles();
            this.shadowRoot.appendChild(style);
            this._styleApplied = true;
        }

        const htmlString = typeof this.render === 'function' ? this.render() : '';
        this._oldVTree = parseHTML(htmlString);

        this._oldVTree.forEach(vnode => {
            this.shadowRoot.appendChild(createRealNode(vnode, this));
        });

        if (typeof this.onRender === 'function') {
            this.onRender();
        }
    }

    _update() {
        const htmlString = typeof this.render === 'function' ? this.render() : '';
        const newVTree = parseHTML(htmlString);
        const offset = this._styleApplied ? 1 : 0;

        const maxLen = Math.max(newVTree.length, this._oldVTree.length);
        for (let i = 0; i < maxLen; i++) {
            patch(this.shadowRoot, newVTree[i], this._oldVTree[i], this, i + offset);
        }

        this._oldVTree = newVTree;

        if (typeof this.onRender === 'function') {
            this.onRender();
        }
    }
}

```

---

### Practical Example: `snippets/click-counter.js`

Here is how clean your components become using declarative events:

```javascript
import { Component } from '../mini-framework.js';

export class ClickCounter extends Component {
    constructor() {
        super();
        this._state = { count: 0 };
    }

    styles() {
        return `
            :host { display: inline-block; font-family: system-ui, sans-serif; }
            button {
                padding: 10px 16px;
                font-size: 16px;
                background-color: #0066cc;
                color: white;
                border: none;
                border-radius: 6px;
                cursor: pointer;
            }
        `;
    }

    // Class method called directly by @click in the render string
    increment() {
        this.setState({ count: this.state.count + 1 });
    }

    render() {
        return `<button @click="increment">Clicked ${this.state.count} times</button>`;
    }
}

if (!customElements.get('click-counter')) {
    customElements.define('click-counter', ClickCounter);
}

```


---
To pass data down to child components and communicate with a backend server, we need to handle two separate architectural concerns:

1. **Parent-to-Child (Props & Attributes):** Passing data down via HTML attributes or JavaScript properties.
2. **Component-to-Server (HTTP Data Transmission):** Sending user input (like a name) to an API backend via `fetch()` using standard formats like JSON.

Here is how both features work and how to implement them into your `mini-framework.js` setup.

---

### Part 1: How Server Communication Works

When a component collects data (like a name input), standard Web Components send data back to a server using asynchronous `fetch()` calls.

#### Does the component need special server code?

No! Web Components run entirely on the client side (browser). When a user submits data:

1. The component intercepts the event (`@submit` or `@click`).
2. It extracts the input value from its internal `state` or form elements.
3. It packages the data into a JSON string via `JSON.stringify({ name })`.
4. It sends an HTTP request (`POST`, `PUT`, etc.) to your backend API route (Node.js, PHP, Python, etc.) using `fetch()`.

```javascript
async submitName() {
    const nameToSend = this.state.username;

    try {
        const response = await fetch('/api/user', {
            method: 'POST',
            headers: {
                'Content-Type': 'application/json'
            },
            body: JSON.stringify({ name: nameToSend })
        });
        const result = await response.json();
        console.log('Server response:', result);
    } catch (error) {
        console.error('Failed to send data:', error);
    }
}

```

---

### Part 2: Upgrading `mini-framework.js` for Child Props & Inputs

We update `mini-framework.js` so that:

1. Attributes declared on child Web Components automatically sync to their internal properties.
2. Form input events (`@input`) update state dynamically.
3. `attributeChangedCallback` triggers a Virtual DOM patch whenever a parent changes a child's attribute.

```javascript
// Lightweight HTML-to-VDOM Parser
function parseHTML(htmlString) {
    const template = document.createElement('template');
    template.innerHTML = htmlString.trim();
    return Array.from(template.content.childNodes).map(domToVNode);
}

function domToVNode(node) {
    if (node.nodeType === Node.TEXT_NODE) {
        return { type: 'TEXT_ELEMENT', props: { nodeValue: node.nodeValue } };
    }
    const props = {};
    Array.from(node.attributes || []).forEach(attr => {
        props[attr.name] = attr.value;
    });
    const children = Array.from(node.childNodes).map(domToVNode);
    return { type: node.tagName.toLowerCase(), props, children };
}

// VDOM Reconciliation
function patch(parent, newVNode, oldVNode, componentInstance, index = 0) {
    const currentRealNode = parent.childNodes[index];

    if (!oldVNode && newVNode) {
        parent.appendChild(createRealNode(newVNode, componentInstance));
        return;
    }
    if (oldVNode && !newVNode) {
        if (currentRealNode) parent.removeChild(currentRealNode);
        return;
    }
    if (oldVNode.type !== newVNode.type) {
        if (currentRealNode) parent.replaceChild(createRealNode(newVNode, componentInstance), currentRealNode);
        return;
    }
    if (newVNode.type === 'TEXT_ELEMENT') {
        if (oldVNode.props.nodeValue !== newVNode.props.nodeValue) {
            currentRealNode.nodeValue = newVNode.props.nodeValue;
        }
        return;
    }

    updateProps(currentRealNode, newVNode.props, oldProps(oldVNode), componentInstance);

    const maxLen = Math.max(newVNode.children.length, oldVNode.children.length);
    for (let i = 0; i < maxLen; i++) {
        patch(currentRealNode, newVNode.children[i], oldVNode.children[i], componentInstance, i);
    }
}

function oldProps(vnode) {
    return vnode ? vnode.props : {};
}

function createRealNode(vnode, componentInstance) {
    if (vnode.type === 'TEXT_ELEMENT') {
        return document.createTextNode(vnode.props.nodeValue);
    }
    const el = document.createElement(vnode.type);
    updateProps(el, vnode.props, {}, componentInstance);
    vnode.children.forEach(child => el.appendChild(createRealNode(child, componentInstance)));
    return el;
}

function updateProps(el, newProps, oldProps, componentInstance) {
    Object.keys(oldProps).forEach(name => {
        if (!name.startsWith('@') && !(name in newProps)) {
            el.removeAttribute(name);
        }
    });

    Object.keys(newProps).forEach(name => {
        if (name.startsWith('@')) {
            const eventName = name.slice(1);
            const methodName = newProps[name];

            if (oldProps[name] !== newProps[name]) {
                if (oldProps[name] && el._listeners?.[eventName]) {
                    el.removeEventListener(eventName, el._listeners[eventName]);
                }
                
                const handler = (e) => {
                    if (typeof componentInstance[methodName] === 'function') {
                        componentInstance[methodName](e);
                    }
                };

                el._listeners = el._listeners || {};
                el._listeners[eventName] = handler;
                el.addEventListener(eventName, handler);
            }
        } else if (oldProps[name] !== newProps[name]) {
            el.setAttribute(name, newProps[name]);
            // Also pass complex JS properties if present on custom elements
            if (name in el) {
                el[name] = newProps[name];
            }
        }
    });
}

// Base Component Class
export class Component extends HTMLElement {
    constructor() {
        super();
        this.attachShadow({ mode: 'open' });
        this._state = {};
        this._oldVTree = null;
        this._styleApplied = false;
    }

    get state() {
        return this._state;
    }

    setState(newState) {
        this._state = { ...this._state, ...newState };
        this._update();
    }

    connectedCallback() {
        this._mount();
        if (typeof this.onMount === 'function') {
            this.onMount();
        }
    }

    attributeChangedCallback(name, oldValue, newValue) {
        if (oldValue !== newValue) {
            this._update();
        }
    }

    _mount() {
        if (typeof this.styles === 'function' && !this._styleApplied) {
            const style = document.createElement('style');
            style.textContent = this.styles();
            this.shadowRoot.appendChild(style);
            this._styleApplied = true;
        }

        const htmlString = typeof this.render === 'function' ? this.render() : '';
        this._oldVTree = parseHTML(htmlString);

        this._oldVTree.forEach(vnode => {
            this.shadowRoot.appendChild(createRealNode(vnode, this));
        });
    }

    _update() {
        const htmlString = typeof this.render === 'function' ? this.render() : '';
        const newVTree = parseHTML(htmlString);
        const offset = this._styleApplied ? 1 : 0;

        const maxLen = Math.max(newVTree.length, this._oldVTree.length);
        for (let i = 0; i < maxLen; i++) {
            patch(this.shadowRoot, newVTree[i], this._oldVTree[i], this, i + offset);
        }

        this._oldVTree = newVTree;
    }
}

```

---

### Step-by-Step Practical Example

Let me show you a complete working example where a **Child Component** receives props from a **Parent Component**, reads user input, and sends it as JSON to a server.

#### 1. Child Component (`snippets/greeting-card.js`)

Receives `username` as an attribute prop from its parent and displays it.

```javascript
import { Component } from '../mini-framework.js';

export class GreetingCard extends Component {
    static get observedAttributes() {
        return ['username'];
    }

    styles() {
        return `
            :host { display: block; margin-top: 15px; }
            .card {
                padding: 15px;
                background-color: #f4f4f9;
                border-left: 4px solid #0066cc;
                border-radius: 4px;
                font-family: sans-serif;
            }
        `;
    }

    render() {
        const username = this.getAttribute('username') || 'Guest';
        return `
            <div class="card">
                Hello, <strong>${username}</strong>! Welcome to the library.
            </div>
        `;
    }
}

if (!customElements.get('greeting-card')) {
    customElements.define('greeting-card', GreetingCard);
}

```

#### 2. Parent Form Component (`snippets/name-form.js`)

Reads input from the user, passes the value down to `<greeting-card username="...">`, and sends a JSON payload to a mock server endpoint on form submit.

```javascript
import { Component } from '../mini-framework.js';

export class NameForm extends Component {
    constructor() {
        super();
        this._state = {
            username: 'Raul',
            serverStatus: ''
        };
    }

    styles() {
        return `
            :host { display: block; font-family: system-ui, sans-serif; }
            .form-box {
                padding: 20px;
                border: 1px solid #ccc;
                border-radius: 8px;
                max-width: 400px;
            }
            input {
                padding: 8px;
                font-size: 14px;
                width: 70%;
                margin-right: 8px;
            }
            button {
                padding: 8px 12px;
                font-size: 14px;
                background: #28a745;
                color: white;
                border: none;
                border-radius: 4px;
                cursor: pointer;
            }
            .status { margin-top: 10px; font-size: 13px; color: #666; }
        `;
    }

    // Handles live text input changes
    onInput(event) {
        this.setState({ username: event.target.value });
    }

    // Sends JSON payload to server when button is clicked
    async sendToServer() {
        this.setState({ serverStatus: 'Sending JSON to server...' });

        const payload = {
            name: this.state.username,
            timestamp: new Date().toISOString()
        };

        try {
            // Simulated server request (Replace URL with your real backend endpoint)
            const response = await fetch('https://jsonplaceholder.typicode.com/posts', {
                method: 'POST',
                headers: { 'Content-Type': 'application/json' },
                body: JSON.stringify(payload)
            });
            const data = await response.json();
            
            this.setState({ 
                serverStatus: `Success! Server assigned ID: ${data.id}` 
            });
        } catch (err) {
            this.setState({ serverStatus: 'Error connecting to server.' });
        }
    }

    render() {
        return `
            <div class="form-box">
                <label>Enter Name:</label><br><br>
                <input type="text" value="${this.state.username}" @input="onInput" />
                <button @click="sendToServer">Save</button>

                <!-- Passing state down as a prop to child component -->
                <greeting-card username="${this.state.username}"></greeting-card>

                <div class="status">${this.state.serverStatus}</div>
            </div>
        `;
    }
}

if (!customElements.get('name-form')) {
    customElements.define('name-form', NameForm);
}

```

#### 3. Update Registry (`components.js`)

```javascript
import './snippets/greeting-card.js';
import './snippets/name-form.js';
import './vimeo-embed.js';

export { Component } from './mini-framework.js';

```

---

### What Was Learned

1. **Child Props:** The parent component passes dynamic string values directly through HTML attributes (`username="${this.state.username}"`). `attributeChangedCallback` signals the child component to re-render.
2. **Server Communications:** Collecting component state into a JavaScript object and calling `fetch()` with `JSON.stringify(payload)` is the standard way Web Components exchange data with any backend server.


---
To complete the data flow in Web Components:

* **Props & Attributes** pass data **down** from parent to child.
* **Custom Events** send data **up** from child to parent.

Here is how Custom Events work, how to add a helper method to `mini-framework.js`, a working parent/child example, and recommended documentation websites to practice expanding your framework.

---

### Step 1: Upgrading `mini-framework.js` with `emit()`

We add an `emit()` helper method to the `Component` base class. This method wraps the browser's native `this.dispatchEvent(new CustomEvent(...))` API so child components can send custom events upward cleanly.

```javascript
// Base Component Class
export class Component extends HTMLElement {
    constructor() {
        super();
        this.attachShadow({ mode: 'open' });
        this._state = {};
        this._oldVTree = null;
        this._styleApplied = false;
    }

    get state() {
        return this._state;
    }

    setState(newState) {
        this._state = { ...this._state, ...newState };
        this._update();
    }

    /**
     * Dispatch a Custom Event upward to parent elements.
     * @param {string} eventName - Name of the custom event (e.g., 'item-selected')
     * @param {any} detail - Payload data to send with the event
     */
    emit(eventName, detail = {}) {
        this.dispatchEvent(new CustomEvent(eventName, {
            detail,
            bubbles: true,      // Allows event to bubble up through DOM tree
            composed: true      // Allows event to cross Shadow DOM boundary
        }));
    }

    connectedCallback() {
        this._mount();
        if (typeof this.onMount === 'function') {
            this.onMount();
        }
    }

    attributeChangedCallback(name, oldValue, newValue) {
        if (oldValue !== newValue) {
            this._update();
        }
    }

    _mount() {
        if (typeof this.styles === 'function' && !this._styleApplied) {
            const style = document.createElement('style');
            style.textContent = this.styles();
            this.shadowRoot.appendChild(style);
            this._styleApplied = true;
        }

        const htmlString = typeof this.render === 'function' ? this.render() : '';
        this._oldVTree = parseHTML(htmlString);

        this._oldVTree.forEach(vnode => {
            this.shadowRoot.appendChild(createRealNode(vnode, this));
        });
    }

    _update() {
        const htmlString = typeof this.render === 'function' ? this.render() : '';
        const newVTree = parseHTML(htmlString);
        const offset = this._styleApplied ? 1 : 0;

        const maxLen = Math.max(newVTree.length, this._oldVTree.length);
        for (let i = 0; i < maxLen; i++) {
            patch(this.shadowRoot, newVTree[i], this._oldVTree[i], this, i + offset);
        }

        this._oldVTree = newVTree;
    }
}

```

---

### Step 2: Practical Example (Child Emits, Parent Listens)

#### 1. Child Component (`snippets/rating-picker.js`)

When a star button is clicked, the child calls `this.emit('rating-change', { rating })` to notify its parent.

```javascript
import { Component } from '../mini-framework.js';

export class RatingPicker extends Component {
    selectRating(event) {
        const rating = parseInt(event.target.getAttribute('data-value'), 10);
        // Send data upward to parent component
        this.emit('rating-change', { rating });
    }

    styles() {
        return `
            :host { display: inline-block; font-family: sans-serif; }
            button {
                background: #fff3cd;
                border: 1px solid #ffebaa;
                padding: 6px 10px;
                cursor: pointer;
                border-radius: 4px;
                margin-right: 4px;
            }
        `;
    }

    render() {
        return `
            <div>
                <button data-value="1" @click="selectRating">⭐ 1</button>
                <button data-value="2" @click="selectRating">⭐ 2</button>
                <button data-value="3" @click="selectRating">⭐ 3</button>
                <button data-value="4" @click="selectRating">⭐ 4</button>
                <button data-value="5" @click="selectRating">⭐ 5</button>
            </div>
        `;
    }
}

if (!customElements.get('rating-picker')) {
    customElements.define('rating-picker', RatingPicker);
}

```

#### 2. Parent Component (`snippets/feedback-card.js`)

Listens to `@rating-change` sent by `<rating-picker>` and updates its state automatically.

```javascript
import { Component } from '../mini-framework.js';

export class FeedbackCard extends Component {
    constructor() {
        super();
        this._state = { currentRating: 0 };
    }

    // Handles custom event received from child
    handleRatingChange(event) {
        const rating = event.detail.rating;
        this.setState({ currentRating: rating });
    }

    styles() {
        return `
            :host { display: block; font-family: system-ui, sans-serif; }
            .box {
                padding: 16px;
                border: 1px solid #ddd;
                border-radius: 8px;
                max-width: 350px;
            }
            .result { margin-top: 12px; font-weight: bold; color: #0066cc; }
        `;
    }

    render() {
        return `
            <div class="box">
                <h4>Rate your experience:</h4>
                
                <!-- Listen to child custom event using @rating-change -->
                <rating-picker @rating-change="handleRatingChange"></rating-picker>

                <div class="result">
                    Selected Rating: ${this.state.currentRating} / 5
                </div>
            </div>
        `;
    }
}

if (!customElements.get('feedback-card')) {
    customElements.define('feedback-card', FeedbackCard);
}

```

---

### Top Recommended Websites to Learn HTML + JS Features for Web Components

These platforms cover native Web Components, Virtual DOM patterns, and modern DOM APIs step by step without external tools:

1. **[MDN Web Docs - Web Components Guide](https://developer.mozilla.org/en-US/docs/Web/API/Web_components)**
* **Best for:** Ground-truth reference for `CustomElementRegistry`, `ShadowRoot`, `<slot>`, and `HTMLTemplateElement`.
* **Key Practice Topic:** Look up `<slot>` elements to learn how to pass nested HTML children into Web Components.


2. **[JavaScript.info - Custom Elements Section](https://javascript.info/web-components)**
* **Best for:** Clear, practical tutorials breaking down Shadow DOM encapsulation, custom events, and lifecycle hooks with interactive examples.
* **Key Practice Topic:** Read the section on *Custom Element Lifecycle* (`connectedCallback`, `disconnectedCallback`, `adoptedCallback`).


3. **[Build Your Own React (Pomb.us / Rodrigo Pombo)](https://pomb.us/build-your-own-react/)**
* **Best for:** Understanding how Virtual DOMs, JSX/HTML parsers, fiber architecture, and state diffing work from scratch in plain JavaScript.
* **Key Practice Topic:** Learn how diffing algorithms handle lists using `key` props.


4. **[Lit.dev Tutorials](https://lit.dev/tutorials/)**
* **Best for:** Studying how professional Web Component architecture is designed (properties, styles, templates, events) to inspire new features for your custom `mini-framework.js`.



---

### Recommended Next Features to Add to Your Mini-Framework

To keep practicing, here are 3 features you can implement next in `mini-framework.js`:

1. **Slots (`<slot>`):** Allow components to accept inner HTML elements (e.g., `<my-card><h1>Title</h1></my-card>`).
2. **`disconnectedCallback` Lifecycle:** Clean up event listeners or timers when a component is removed from the DOM.
3. **Array/List Rendering Keys:** Add support for rendering dynamic lists of items efficiently using `.map()` inside `render()`.

support in mini-framework.js so components can project child HTML content?" query="How do I support  element projection inside mini-framework.js for transclusion?"/>

---

