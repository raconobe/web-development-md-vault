Yes, compiling SASS on the fly using Node.js and Express is entirely possible. It is often used in dynamic middleware setups, development servers, or custom asset pipelines.

Below is the complete implementation and an explanation of the official resources for building this setup.

---

## Official Documentation References

* **`sass` (Dart Sass on npm):** The official JavaScript implementation of Sass uses `sass.compile` (for files) or `sass.compileString` (for code strings). Reference: [Sass JavaScript API Docs](https://sass-lang.com/documentation/js-api/).
* **Express Middleware Pattern:** Standard Express middleware pattern intercepts `req.path`, processes the asset if the request ends with `.css`, and returns the compiled CSS buffer with `res.type('text/css')`. Reference: [Express Routing & Middleware Guide](https://expressjs.com/en/guide/using-middleware.html).

---

## Complete Implementation Example

### Prerequisites & Installation

Initialize your project and install the required official dependencies:

```bash
mkdir sass-express-demo
cd sass-express-demo
npm init -y
npm install express sass

```

### Directory Structure

```text
sass-express-demo/
├── package.json
├── server.js
└── styles/
    └── main.scss

```

### 1. Create a Sample SASS File (`styles/main.scss`)

```scss
$primary-color: #3498db;
$font-stack: Helvetica, sans-serif;

body {
  font-family: $font-stack;
  background-color: #f4f4f4;

  h1 {
    color: $primary-color;
  }
}

```

### 2. Complete Server Implementation (`server.js`)

```javascript
const express = require('express');
const sass = require('sass');
const path = require('path');
const fs = require('fs');

const app = express();
const PORT = process.env.PORT || 3000;

// Directory containing source .scss files
const SASS_DIR = path.join(__dirname, 'styles');

/**
 * Custom middleware to compile SASS on the fly
 */
app.use((req, res, next) => {
  // Only intercept requests for .css files
  if (req.path.endsWith('.css')) {
    const filename = path.basename(req.path, '.css');
    const scssPath = path.join(SASS_DIR, `${filename}.scss`);

    // Check if matching .scss file exists
    if (fs.existsSync(scssPath)) {
      try {
        // Compile SASS file using Dart Sass synchronous API
        const result = sass.compile(scssPath, {
          style: 'expanded',
          sourceMap: false
        });

        // Send compiled CSS output directly
        res.type('text/css');
        return res.send(result.css);
      } catch (err) {
        console.error(`SASS Compilation Error in ${scssPath}:`, err.message);
        return res.status(500).send(`/* SASS Compilation Error:\n${err.message} */`);
      }
    }
  }

  next();
});

// Serve root HTML test page
app.get('/', (req, res) => {
  res.send(`
    <!DOCTYPE html>
    <html lang="en">
    <head>
      <meta charset="UTF-8">
      <title>On-The-Fly SASS Test</title>
      <link rel="stylesheet" href="/main.css">
    </head>
    <body>
      <h1>On-The-Fly SASS Compilation Working!</h1>
    </body>
    </html>
  `);
});

app.listen(PORT, () => {
  console.log(`Server running at http://localhost:${PORT}`);
});

```

---

## Step-by-Step Testing & Verification

1. **Start the server:**
```bash
node server.js

```


2. **Verify via Browser or Curl:**
* Open `http://localhost:3000/` to see styled HTML.
* Direct CSS Request: Fetch `http://localhost:3000/main.css` via terminal:
```bash
curl -i http://localhost:3000/main.css

```


* **Expected Output:**
```http
HTTP/1.1 200 OK
Content-Type: text/css; charset=utf-8

body {
  font-family: Helvetica, sans-serif;
  background-color: #f4f4f4;
}
body h1 {
  color: #3498db;
}

```





---

## Performance Considerations & Caching

Compiling SASS synchronously on every HTTP request can introduce latency under high traffic. For production environments:

1. **In-Memory Caching:** Cache compiled CSS output alongside file modification timestamps (`fs.statSync(scssPath).mtimeMs`) so files are recompiled only when modified.
2. **Pre-compilation:** Pre-compile assets during your build phase using `sass --watch styles:dist/css` or standard bundlers (Vite, esbuild, Webpack) for static serving.



---
Here is the updated project structure and complete code separated into explicit files, including a dedicated `index.html`.

---

## Official Documentation References

* **Express Static & File Serving:** Express uses `res.sendFile` to serve HTML files directly from disk. Reference: [Express Response Methods Guide](https://www.google.com/search?q=https://expressjs.com/en/api.html%23res.sendFile).
* **`sass` API:** `sass.compile` synchronously transpiles the `.scss` file into CSS string output. Reference: [Sass JavaScript API Docs](https://sass-lang.com/documentation/js-api/).

---

## Directory Structure

```text
sass-express-demo/
├── package.json
├── server.js
├── public/
│   └── index.html
└── styles/
    └── main.scss

```

---

## Complete Implementation

### 1. `styles/main.scss`

```scss
$primary-color: #2563eb;
$bg-color: #f8fafc;
$card-bg: #ffffff;
$text-color: #0f172a;
$border-radius: 8px;

body {
  font-family: system-ui, -apple-system, sans-serif;
  background-color: $bg-color;
  color: $text-color;
  margin: 0;
  padding: 2rem;
  display: flex;
  justify-content: center;

  .card {
    background-color: $card-bg;
    border-radius: $border-radius;
    padding: 2rem;
    box-shadow: 0 4px 6px -1px rgba(0, 0, 0, 0.1);
    max-width: 500px;
    width: 100%;

    h1 {
      color: $primary-color;
      margin-top: 0;
    }

    p {
      line-height: 1.5;
    }

    .badge {
      display: inline-block;
      background-color: lighten($primary-color, 40%);
      color: $primary-color;
      padding: 0.25rem 0.75rem;
      border-radius: 9999px;
      font-size: 0.875rem;
      font-weight: 600;
    }
  }
}

```

### 2. `public/index.html`

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>SASS On-The-Fly Demo</title>
  <link rel="stylesheet" href="/main.css">
</head>
<body>
  <div class="card">
    <h1>Express + SASS</h1>
    <p>This page is linked to <code>/main.css</code>. When the browser requests the CSS file, Express compiles <code>styles/main.scss</code> on the fly and returns compiled CSS.</p>
    <span class="badge">Compiled dynamically</span>
  </div>
</body>
</html>

```

### 3. `server.js`

```javascript
const express = require('express');
const sass = require('sass');
const path = require('path');
const fs = require('fs');

const app = express();
const PORT = process.env.PORT || 3000;

const SASS_DIR = path.join(__dirname, 'styles');
const PUBLIC_DIR = path.join(__dirname, 'public');

/**
 * On-the-fly SASS Compilation Middleware
 */
app.use((req, res, next) => {
  if (req.path.endsWith('.css')) {
    const filename = path.basename(req.path, '.css');
    const scssPath = path.join(SASS_DIR, `${filename}.scss`);

    if (fs.existsSync(scssPath)) {
      try {
        const result = sass.compile(scssPath, {
          style: 'expanded',
          sourceMap: false
        });

        res.type('text/css');
        return res.send(result.css);
      } catch (err) {
        console.error(`SASS Compilation Error in ${scssPath}:`, err.message);
        return res.status(500).send(`/* SASS Compilation Error:\n${err.message} */`);
      }
    }
  }
  next();
});

// Serve static HTML files from public directory
app.use(express.static(PUBLIC_DIR));

app.listen(PORT, () => {
  console.log(`Server running at http://localhost:${PORT}`);
});

```

---

## Step-by-Step Testing & Verification

1. **Run the server:**
```bash
node server.js

```


2. **Test in browser:**
Open `http://localhost:3000` in your web browser.
3. **Verify dynamic updates:**
* Keep `node server.js` running.
* Open `styles/main.scss` and change `$primary-color: #2563eb;` to `$primary-color: #dc2626;`.
* Refresh your browser tab. The styles update immediately without restarting the server or running a build step.



Would you like to add hot-reloading using WebSockets (or EventSource) so the page auto-refreshes in the browser whenever you modify the `.scss` file?

---
The error `MODULE_NOT_FOUND` occurs because `server.js` does not exist in your current working directory (`/home/rco/Desktop/SASS/`).

---

## Technical Reasoning & Root Cause

Node.js attempts to resolve the exact path passed to `node <filename>`. When executed as `node server.js`, Node looks for `/home/rco/Desktop/SASS/server.js`. The `MODULE_NOT_FOUND` exception indicates the file has not yet been created in that directory or is named differently.

---

## Step-by-Step Fix

### 1. Verify Directory Contents

Run `ls -la` to list all files in your folder:

```bash
ls -la

```

### 2. Create `server.js`

Create the `server.js` file directly from your terminal using `cat` or your code editor:

```bash
cat << 'EOF' > server.js
const express = require('express');
const sass = require('sass');
const path = require('path');
const fs = require('fs');

const app = express();
const PORT = process.env.PORT || 3000;

const SASS_DIR = path.join(__dirname, 'styles');
const PUBLIC_DIR = path.join(__dirname, 'public');

/**
 * On-the-fly SASS Compilation Middleware
 */
app.use((req, res, next) => {
  if (req.path.endsWith('.css')) {
    const filename = path.basename(req.path, '.css');
    const scssPath = path.join(SASS_DIR, `${filename}.scss`);

    if (fs.existsSync(scssPath)) {
      try {
        const result = sass.compile(scssPath, {
          style: 'expanded',
          sourceMap: false
        });

        res.type('text/css');
        return res.send(result.css);
      } catch (err) {
        console.error(`SASS Compilation Error in ${scssPath}:`, err.message);
        return res.status(500).send(`/* SASS Compilation Error:\n${err.message} */`);
      }
    }
  }
  next();
});

// Serve static HTML files from public directory
app.use(express.static(PUBLIC_DIR));

app.listen(PORT, () => {
  console.log(`Server running at http://localhost:${PORT}`);
});
EOF

```

### 3. Create Supporting Folders and Files

Set up the required `styles/` and `public/` directories alongside their respective source files:

```bash
mkdir -p styles public

```

Create `styles/main.scss`:

```bash
cat << 'EOF' > styles/main.scss
$primary-color: #2563eb;
$bg-color: #f8fafc;
$card-bg: #ffffff;
$text-color: #0f172a;
$border-radius: 8px;

body {
  font-family: system-ui, -apple-system, sans-serif;
  background-color: $bg-color;
  color: $text-color;
  margin: 0;
  padding: 2rem;
  display: flex;
  justify-content: center;

  .card {
    background-color: $card-bg;
    border-radius: $border-radius;
    padding: 2rem;
    box-shadow: 0 4px 6px -1px rgba(0, 0, 0, 0.1);
    max-width: 500px;
    width: 100%;

    h1 {
      color: $primary-color;
      margin-top: 0;
    }

    p {
      line-height: 1.5;
    }

    .badge {
      display: inline-block;
      background-color: #dbeafe;
      color: $primary-color;
      padding: 0.25rem 0.75rem;
      border-radius: 9999px;
      font-size: 0.875rem;
      font-weight: 600;
    }
  }
}
EOF

```

Create `public/index.html`:

```bash
cat << 'EOF' > public/index.html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>SASS On-The-Fly Demo</title>
  <link rel="stylesheet" href="/main.css">
</head>
<body>
  <div class="card">
    <h1>Express + SASS</h1>
    <p>This page is linked to <code>/main.css</code>. Express compiles <code>styles/main.scss</code> on the fly.</p>
    <span class="badge">Compiled dynamically</span>
  </div>
</body>
</html>
EOF

```

### 4. Execute the Server

Run the server entry point:

```bash
node server.js

```

**Verification:** Open `http://localhost:3000` in your web browser or test via `curl`:

```bash
curl -i http://localhost:3000/main.css

```

---

No, adding `app.set('view engine', 'pug');` alone is not enough to make Pug work.

While that line configures Express to use Pug as your template rendering engine, you need two additional things: the `pug` npm package installed, and a views directory containing your `.pug` template files.

---

## Official Documentation References

* **Express View Engines:** Express uses `app.set('views', path)` to locate templates and `res.render('view-name')` to process template engines registered via `app.set('view engine', 'name')`. Reference: [Express Using Template Engines Guide](https://expressjs.com/en/guide/using-template-engines.html).
* **Pug Template Syntax:** Official syntax specifications for variables, layouts, and compilation. Reference: [Pug Language Reference](https://pugjs.org/).

---

## Complete Implementation with Pug & SASS

Here is the updated project structure and full code incorporating Pug templates, SASS compilation, and Express static file serving.

### Directory Structure

```text
sass-express-demo/
├── package.json
├── server.js
├── styles/
│   └── main.scss
└── views/
    └── index.pug

```

### 1. Install Dependency

Install `pug` alongside `express` and `sass`:

```bash
npm install pug

```

### 2. Create the Pug Template (`views/index.pug`)

```pug
doctype html
html(lang="en")
  head
    meta(charset="UTF-8")
    meta(name="viewport", content="width=device-width, initial-scale=1.0")
    title= title
    link(rel="stylesheet", href="/main.css")
  body
    .card
      h1= heading
      p= message
      span.badge Compiled dynamically with Pug & SASS

```

### 3. Complete Server Implementation (`server.js`)

```javascript
const express = require('express');
const sass = require('sass');
const path = require('path');
const fs = require('fs');

const app = express();
const PORT = process.env.PORT || 3000;

const SASS_DIR = path.join(__dirname, 'styles');

// Configure Pug View Engine
app.set('view engine', 'pug');
app.set('views', path.join(__dirname, 'views'));

/**
 * On-the-fly SASS Compilation Middleware
 */
app.use((req, res, next) => {
  if (req.path.endsWith('.css')) {
    const filename = path.basename(req.path, '.css');
    const scssPath = path.join(SASS_DIR, `${filename}.scss`);

    if (fs.existsSync(scssPath)) {
      try {
        const result = sass.compile(scssPath, {
          style: 'expanded',
          sourceMap: false
        });

        res.type('text/css');
        return res.send(result.css);
      } catch (err) {
        console.error(`SASS Compilation Error in ${scssPath}:`, err.message);
        return res.status(500).send(`/* SASS Compilation Error:\n${err.message} */`);
      }
    }
  }
  next();
});

// Serve rendered Pug view at root
app.get('/', (req, res) => {
  res.render('index', {
    title: 'Express + Pug + SASS Demo',
    heading: 'Pug & SASS Integration',
    message: 'Express is rendering this view via Pug while serving dynamically compiled SASS stylesheets.'
  });
});

app.listen(PORT, () => {
  console.log(`Server running at http://localhost:${PORT}`);
});

```

---

## Testing & Verification

1. **Start the server:**
```bash
node server.js

```


2. **Verify in browser:**
Navigate to `http://localhost:3000`. Express renders `views/index.pug` into HTML and fetches `/main.css`, which triggers your SASS middleware on the fly.

---

---


To build a maintainable view architecture in Express using Pug, you can use **template inheritance** (`extends` and `block`) alongside **mixins** (reusable block-level functions).

Here is the complete multi-file setup integrated with your on-the-fly SASS middleware.

---

## Official Documentation References

* **Pug Inheritance (`extends` / `block`):** Standard template inheritance pattern allowing child templates to override named regions. Reference: [Pug Template Inheritance](https://pugjs.org/language/inheritance.html).
* **Pug Mixins:** Reusable blocks of code that act like components/functions within Pug files. Reference: [Pug Mixin Documentation](https://pugjs.org/language/mixins.html).

---

## Updated Directory Structure

```text
sass-express-demo/
├── package.json
├── server.js
├── styles/
│   └── main.scss
└── views/
    ├── layouts/
    │   └── main-layout.pug
    ├── includes/
    │   └── mixins.pug
    └── index.pug

```

---

## Complete Implementation

### 1. Reusable Mixins (`views/includes/mixins.pug`)

```pug
//- Reusable Card Component
mixin card(title, description, badgeText)
  .card
    if badgeText
      span.badge= badgeText
    h2.card-title= title
    p.card-description= description
    if block
      .card-body
        block

//- Reusable Button Component
mixin button(label, href='#', variant='primary')
  a.btn(href=href, class=`btn-${variant}`)= label

```

### 2. Master Layout Template (`views/layouts/main-layout.pug`)

```pug
include ../includes/mixins

doctype html
html(lang="en")
  head
    meta(charset="UTF-8")
    meta(name="viewport", content="width=device-width, initial-scale=1.0")
    title= pageTitle || 'Default Title'
    link(rel="stylesheet", href="/main.css")
    block styles
  body
    header.site-header
      nav.nav-container
        a.brand(href="/") Express App
        ul.nav-links
          li: a(href="/") Home
          li: a(href="/about") About

    main.main-content
      block content

    footer.site-footer
      p &copy; #{new Date().getFullYear()} Express + Pug + SASS Project. All rights reserved.
    
    block scripts

```

### 3. Page Template (`views/index.pug`)

```pug
extends layouts/main-layout

block content
  h1 Welcome to the Dashboard

  p Here is a demonstration of master layouts and mixins running together:

  .grid-container
    +card('Pug Master Layouts', 'Inheriting structure from main-layout.pug keeps page templates clean and modular.', 'Architecture')
      +button('Learn Inheritance', 'https://pugjs.org', 'primary')

    +card('Reusable Mixins', 'Mixins behave like components, accepting arguments and nested content blocks.', 'UI Component')
      +button('View Documentation', '#', 'secondary')

```

### 4. Updated SASS Styles (`styles/main.scss`)

```scss
$primary-color: #2563eb;
$secondary-color: #475569;
$bg-color: #f8fafc;
$card-bg: #ffffff;
$text-color: #0f172a;
$border-radius: 8px;

body {
  font-family: system-ui, -apple-system, sans-serif;
  background-color: $bg-color;
  color: $text-color;
  margin: 0;
  display: flex;
  flex-direction: column;
  min-height: 100vh;

  .site-header {
    background-color: #ffffff;
    border-bottom: 1px solid #e2e8f0;
    padding: 1rem 2rem;

    .nav-container {
      display: flex;
      justify-content: space-between;
      align-items: center;
      max-width: 1000px;
      margin: 0 auto;

      .brand {
        font-weight: bold;
        font-size: 1.25rem;
        color: $primary-color;
        text-decoration: none;
      }

      .nav-links {
        list-style: none;
        display: flex;
        gap: 1rem;
        margin: 0;
        padding: 0;

        a {
          color: $secondary-color;
          text-decoration: none;
          &:hover { color: $primary-color; }
        }
      }
    }
  }

  .main-content {
    flex: 1;
    max-width: 1000px;
    width: 100%;
    margin: 2rem auto;
    padding: 0 1rem;
    box-sizing: border-box;

    .grid-container {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
      gap: 1.5rem;
      margin-top: 1.5rem;
    }

    .card {
      background-color: $card-bg;
      border-radius: $border-radius;
      padding: 1.5rem;
      box-shadow: 0 1px 3px rgba(0, 0, 0, 0.1);
      display: flex;
      flex-direction: column;

      .badge {
        align-self: flex-start;
        background-color: #dbeafe;
        color: $primary-color;
        padding: 0.25rem 0.5rem;
        border-radius: 4px;
        font-size: 0.75rem;
        font-weight: 600;
        text-transform: uppercase;
      }

      .card-title {
        margin: 0.5rem 0;
        font-size: 1.25rem;
      }

      .card-description {
        color: $secondary-color;
        line-height: 1.5;
        flex: 1;
      }

      .card-body {
        margin-top: 1rem;
      }
    }

    .btn {
      display: inline-block;
      padding: 0.5rem 1rem;
      border-radius: 6px;
      text-decoration: none;
      font-weight: 500;

      &-primary {
        background-color: $primary-color;
        color: #ffffff;
      }

      &-secondary {
        background-color: #e2e8f0;
        color: $text-color;
      }
    }
  }

  .site-footer {
    text-align: center;
    padding: 1rem;
    border-top: 1px solid #e2e8f0;
    color: $secondary-color;
    font-size: 0.875rem;
  }
}

```

### 5. Express Route Server (`server.js`)

```javascript
const express = require('express');
const sass = require('sass');
const path = require('path');
const fs = require('fs');

const app = express();
const PORT = process.env.PORT || 3000;

const SASS_DIR = path.join(__dirname, 'styles');

app.set('view engine', 'pug');
app.set('views', path.join(__dirname, 'views'));

// On-the-fly SASS Compilation Middleware
app.use((req, res, next) => {
  if (req.path.endsWith('.css')) {
    const filename = path.basename(req.path, '.css');
    const scssPath = path.join(SASS_DIR, `${filename}.scss`);

    if (fs.existsSync(scssPath)) {
      try {
        const result = sass.compile(scssPath, {
          style: 'expanded',
          sourceMap: false
        });

        res.type('text/css');
        return res.send(result.css);
      } catch (err) {
        console.error(`SASS Compilation Error in ${scssPath}:`, err.message);
        return res.status(500).send(`/* SASS Compilation Error:\n${err.message} */`);
      }
    }
  }
  next();
});

// Render Index Page
app.get('/', (req, res) => {
  res.render('index', {
    pageTitle: 'Home | Express Pug SASS Architecture'
  });
});

app.listen(PORT, () => {
  console.log(`Server running at http://localhost:${PORT}`);
});

```

---

## Testing & Verification

1. **Create the directories:**
```bash
mkdir -p views/layouts views/includes styles

```


2. **Start the server:**
```bash
node server.js

```


3. **Inspect output:** Open `http://localhost:3000` to view the layout, mixins, and dynamically compiled SASS styling working together.


---
To render multiple card mixins in a loop, pass an array of objects from your Express route in `server.js` directly to your Pug view context. In Pug, iterate over the array using the `each ... in ...` syntax and pass each object's properties as parameters to your mixin.

---

## Official Documentation References

* **Pug Iteration Syntax:** Pug supports `each val, index in array` loops directly inside templates. Reference: [Pug Iteration Documentation](https://pugjs.org/language/iteration.html).
* **Express Context Data (`res.render`):** Passing a local object to `res.render(view, locals)` exposes properties as variables inside the target Pug template. Reference: [Express `res.render` Guide](https://www.google.com/search?q=https://expressjs.com/en/api.html%23res.render).

---

## Complete Multi-File Example

### 1. Update `server.js` (Route Handler)

Pass an array of card objects inside the locals object when rendering `index`:

```javascript
const express = require('express');
const sass = require('sass');
const path = require('path');
const fs = require('fs');

const app = express();
const PORT = process.env.PORT || 3000;

const SASS_DIR = path.join(__dirname, 'styles');

app.set('view engine', 'pug');
app.set('views', path.join(__dirname, 'views'));

// On-the-fly SASS Compilation Middleware
app.use((req, res, next) => {
  if (req.path.endsWith('.css')) {
    const filename = path.basename(req.path, '.css');
    const scssPath = path.join(SASS_DIR, `${filename}.scss`);

    if (fs.existsSync(scssPath)) {
      try {
        const result = sass.compile(scssPath, {
          style: 'expanded',
          sourceMap: false
        });

        res.type('text/css');
        return res.send(result.css);
      } catch (err) {
        console.error(`SASS Compilation Error in ${scssPath}:`, err.message);
        return res.status(500).send(`/* SASS Compilation Error:\n${err.message} */`);
      }
    }
  }
  next();
});

// Dynamic Data Array Passed to Pug
app.get('/', (req, res) => {
  const features = [
    {
      title: 'Dynamic Routing',
      description: 'Routes pass array data directly into Pug templates via res.render context.',
      badge: 'Express',
      link: 'https://expressjs.com',
      buttonText: 'Express Docs',
      buttonVariant: 'primary'
    },
    {
      title: 'Pug Iteration',
      description: 'Iterate over lists using each item in items syntax without breaking template structure.',
      badge: 'Pug Engine',
      link: 'https://pugjs.org',
      buttonText: 'Pug Docs',
      buttonVariant: 'secondary'
    },
    {
      title: 'On-the-Fly SASS',
      description: 'Styles are dynamically compiled from SCSS files on request during development.',
      badge: 'Dart Sass',
      link: 'https://sass-lang.com',
      buttonText: 'Sass Docs',
      buttonVariant: 'primary'
    }
  ];

  res.render('index', {
    pageTitle: 'Dynamic Cards Loop | Express + Pug',
    cardsData: features
  });
});

app.listen(PORT, () => {
  console.log(`Server running at http://localhost:${PORT}`);
});

```

---

### 2. Update `views/index.pug` (Looping & Conditional Rendering)

Use `each item in cardsData` to loop through the array. An optional `else` block handles fallback rendering if the array is empty.

```pug
extends layouts/main-layout

block content
  h1 Dynamic Feature Cards

  p The cards below are generated dynamically by looping over an array passed from Express:

  .grid-container
    each card in cardsData
      +card(card.title, card.description, card.badge)
        +button(card.buttonText, card.link, card.buttonVariant)
    else
      p.no-data No cards available to display at this time.

```

---

## Step-by-Step Testing & Verification

1. **Restart your server:**
```bash
node server.js

```


2. **Verify in browser:**
Open `http://localhost:3000`. You will see 3 distinct cards styled inside your grid container.
3. **Verify empty state handling:**
Temporarily pass `cardsData: []` in `server.js` and refresh to verify that the `else` fallback paragraph renders correctly.


---
To reorganize your SASS into modular files using Dart Sass's `@use` system, you break down the stylesheets into dedicated partials—prefixed with an underscore (`_`) so Dart Sass does not output them as standalone files—and import them explicitly into a main entry point.

---

## Official Documentation References

* **Dart Sass `@use` Module System:** The modern Sass module system loads mixins, functions, and variables from other Sass stylesheets, namespace-isolating them to prevent variable name collisions. Reference: [Sass `@use` Documentation](https://sass-lang.com/documentation/at-rules/use/).
* **Sass Partials Convention:** Files named with a leading underscore (e.g., `_variables.scss`) indicate partial files meant for compilation through a root entry point. Reference: [Sass Partials Guide](https://www.google.com/search?q=https://sass-lang.com/documentation/at-rules/use/%23partials).

---

## Directory Structure

```text
sass-express-demo/
├── package.json
├── server.js
├── styles/
│   ├── abstract/_variables.scss
│   ├── components/_card.scss
│   ├── components/_button.scss
│   ├── layout/_header.scss
│   ├── layout/_footer.scss
│   ├── base/_globals.scss
│   └── main.scss
└── views/
    └── ...

```

---

## Complete Implementation

### 1. Variables Partial (`styles/abstract/_variables.scss`)

```scss
$primary-color: #2563eb;
$secondary-color: #475569;
$bg-color: #f8fafc;
$card-bg: #ffffff;
$text-color: #0f172a;
$border-color: #e2e8f0;
$border-radius: 8px;

```

### 2. Base & Global Styles (`styles/base/_globals.scss`)

```scss
@use '../abstract/variables' as vars;

body {
  font-family: system-ui, -apple-system, sans-serif;
  background-color: vars.$bg-color;
  color: vars.$text-color;
  margin: 0;
  display: flex;
  flex-direction: column;
  min-height: 100vh;
}

.main-content {
  flex: 1;
  max-width: 1000px;
  width: 100%;
  margin: 2rem auto;
  padding: 0 1rem;
  box-sizing: border-box;

  .grid-container {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
    gap: 1.5rem;
    margin-top: 1.5rem;
  }
}

```

### 3. Header Layout (`styles/layout/_header.scss`)

```scss
@use '../abstract/variables' as vars;

.site-header {
  background-color: #ffffff;
  border-bottom: 1px solid vars.$border-color;
  padding: 1rem 2rem;

  .nav-container {
    display: flex;
    justify-content: space-between;
    align-items: center;
    max-width: 1000px;
    margin: 0 auto;

    .brand {
      font-weight: bold;
      font-size: 1.25rem;
      color: vars.$primary-color;
      text-decoration: none;
    }

    .nav-links {
      list-style: none;
      display: flex;
      gap: 1rem;
      margin: 0;
      padding: 0;

      a {
        color: vars.$secondary-color;
        text-decoration: none;

        &:hover {
          color: vars.$primary-color;
        }
      }
    }
  }
}

```

### 4. Footer Layout (`styles/layout/_footer.scss`)

```scss
@use '../abstract/variables' as vars;

.site-footer {
  text-align: center;
  padding: 1rem;
  border-top: 1px solid vars.$border-color;
  color: vars.$secondary-color;
  font-size: 0.875rem;
}

```

### 5. Card Component (`styles/components/_card.scss`)

```scss
@use '../abstract/variables' as vars;

.card {
  background-color: vars.$card-bg;
  border-radius: vars.$border-radius;
  padding: 1.5rem;
  box-shadow: 0 1px 3px rgba(0, 0, 0, 0.1);
  display: flex;
  flex-direction: column;

  .badge {
    align-self: flex-start;
    background-color: #dbeafe;
    color: vars.$primary-color;
    padding: 0.25rem 0.5rem;
    border-radius: 4px;
    font-size: 0.75rem;
    font-weight: 600;
    text-transform: uppercase;
  }

  .card-title {
    margin: 0.5rem 0;
    font-size: 1.25rem;
  }

  .card-description {
    color: vars.$secondary-color;
    line-height: 1.5;
    flex: 1;
  }

  .card-body {
    margin-top: 1rem;
  }
}

```

### 6. Button Component (`styles/components/_button.scss`)

```scss
@use '../abstract/variables' as vars;

.btn {
  display: inline-block;
  padding: 0.5rem 1rem;
  border-radius: 6px;
  text-decoration: none;
  font-weight: 500;

  &-primary {
    background-color: vars.$primary-color;
    color: #ffffff;
  }

  &-secondary {
    background-color: vars.$border-color;
    color: vars.$text-color;
  }
}

```

### 7. Root Entry Point (`styles/main.scss`)

Import all partials in order using `@use`. The SASS middleware compiles `styles/main.scss` into `/main.css` without requiring any changes to `server.js`.

```scss
// Abstract & Foundation
@use 'abstract/variables';

// Base Styles
@use 'base/globals';

// Layout Structural Elements
@use 'layout/header';
@use 'layout/footer';

// UI Components
@use 'components/card';
@use 'components/button';

```

---

## Creating Files Command-Line Script

Run this command block inside your project folder to generate the directory structure and partial files instantly:

```bash
mkdir -p styles/abstract styles/base styles/layout styles/components

```

---

## Step-by-Step Testing & Verification

1. **Start the server:**
```bash
node server.js

```


2. **Verify CSS output:**
Request the main stylesheet using `curl` or open `http://localhost:3000/main.css`:
```bash
curl -i http://localhost:3000/main.css

```


**Expected Output:** Dart Sass resolves all `@use` dependencies synchronously, resolves namespaced variables (e.g., `vars.$primary-color`), and sends back a single consolidated CSS response.


---
To simplify your SASS imports and eliminate relative paths like `@use '../abstract/variables'`, you can pass the `loadPaths` option to `sass.compile()` inside `server.js`.

By configuring `loadPaths`, Dart Sass will automatically look in your specified directories (e.g., `styles/`) whenever an import cannot be resolved locally.

---

## Official Documentation References

* **Dart Sass `loadPaths` Option:** Specifies paths that Sass should search when loading files via `@use` or `@import`. Reference: [Sass JavaScript API `loadPaths` Documentation](https://www.google.com/search?q=https://sass-lang.com/documentation/js-api/interfaces/options/%23loadPaths).

---

## Step-by-Step Configuration

### 1. Update `server.js` Middleware

Pass `loadPaths: [SASS_DIR]` into the `sass.compile()` options object:

```javascript
const express = require('express');
const sass = require('sass');
const path = require('path');
const fs = require('fs');

const app = express();
const PORT = process.env.PORT || 3000;

const SASS_DIR = path.join(__dirname, 'styles');

app.set('view engine', 'pug');
app.set('views', path.join(__dirname, 'views'));

/**
 * On-the-fly SASS Compilation Middleware with loadPaths
 */
app.use((req, res, next) => {
  if (req.path.endsWith('.css')) {
    const filename = path.basename(req.path, '.css');
    const scssPath = path.join(SASS_DIR, `${filename}.scss`);

    if (fs.existsSync(scssPath)) {
      try {
        const result = sass.compile(scssPath, {
          style: 'expanded',
          sourceMap: false,
          // Add loadPaths to resolve imports directly from the styles/ directory
          loadPaths: [SASS_DIR]
        });

        res.type('text/css');
        return res.send(result.css);
      } catch (err) {
        console.error(`SASS Compilation Error in ${scssPath}:`, err.message);
        return res.status(500).send(`/* SASS Compilation Error:\n${err.message} */`);
      }
    }
  }
  next();
});

app.get('/', (req, res) => {
  res.render('index', { pageTitle: 'Express + SASS LoadPaths' });
});

app.listen(PORT, () => {
  console.log(`Server running at http://localhost:${PORT}`);
});

```

---

### 2. Simplify `@use` Statements in SCSS Files

With `loadPaths: [SASS_DIR]` active, you can now write `@use` paths relative to your `styles/` folder root regardless of how deeply nested the file is located.

#### `styles/components/_card.scss`

Before:

```scss
@use '../abstract/variables' as vars;

```

After:

```scss
@use 'abstract/variables' as vars;

```

#### `styles/layout/_header.scss`

Before:

```scss
@use '../abstract/variables' as vars;

```

After:

```scss
@use 'abstract/variables' as vars;

```

---

## Step-by-Step Testing & Verification

1. **Start the server:**
```bash
node server.js

```


2. **Verify stylesheet compilation:**
Request the main stylesheet via terminal or browser:
```bash
curl -i http://localhost:3000/main.css

```


**Expected Output:** Dart Sass resolves `@use 'abstract/variables'` against `loadPaths` and returns compiled CSS with an `HTTP/1.1 200 OK` status.


---
To implement in-memory caching for your SASS middleware, you can store compiled CSS strings in a JavaScript Map alongside the source file's last modified timestamp (`fs.statSync(scssPath).mtimeMs`).

When a CSS request arrives, the middleware checks if the file has been edited since it was cached. If the timestamp hasn't changed, it serves the cached output immediately without invoking `sass.compile()`.

---

## Official Documentation References

* **Node.js File System (`fs.statSync`):** Provides metadata about a file, including `mtimeMs` (modification time in milliseconds since Unix epoch). Reference: [Node.js `fs.stat` Documentation](https://www.google.com/search?q=https://nodejs.org/api/fs.html%23statsmtimems).
* **JavaScript `Map` Object:** High-performance key-value store ideal for in-memory caching. Reference: [MDN `Map` Reference](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Map).

---

## Updated `server.js` Implementation

Here is the complete `server.js` file with the timestamp-based in-memory cache added directly to the middleware:

```javascript
const express = require('express');
const sass = require('sass');
const path = require('path');
const fs = require('fs');

const app = express();
const PORT = process.env.PORT || 3000;

const SASS_DIR = path.join(__dirname, 'styles');

app.set('view engine', 'pug');
app.set('views', path.join(__dirname, 'views'));

/**
 * In-Memory SASS Cache
 * Structure: Map<filePath, { mtimeMs: number, css: string }>
 */
const sassCache = new Map();

/**
 * On-the-Fly SASS Compilation Middleware with mtime Caching
 */
app.use((req, res, next) => {
  if (req.path.endsWith('.css')) {
    const filename = path.basename(req.path, '.css');
    const scssPath = path.join(SASS_DIR, `${filename}.scss`);

    if (fs.existsSync(scssPath)) {
      try {
        // Get the current file stats and last modified timestamp
        const stats = fs.statSync(scssPath);
        const currentMtime = stats.mtimeMs;

        // Check if cached version exists and is up to date
        const cached = sassCache.get(scssPath);
        if (cached && cached.mtimeMs === currentMtime) {
          res.type('text/css');
          res.setHeader('X-Cache', 'HIT'); // Header indicating cache hit
          return res.send(cached.css);
        }

        // Compile SASS if cache is missing or stale
        const result = sass.compile(scssPath, {
          style: 'expanded',
          sourceMap: false,
          loadPaths: [SASS_DIR]
        });

        // Store compiled CSS and mtime in memory
        sassCache.set(scssPath, {
          mtimeMs: currentMtime,
          css: result.css
        });

        res.type('text/css');
        res.setHeader('X-Cache', 'MISS'); // Header indicating fresh compilation
        return res.send(result.css);

      } catch (err) {
        console.error(`SASS Compilation Error in ${scssPath}:`, err.message);
        return res.status(500).send(`/* SASS Compilation Error:\n${err.message} */`);
      }
    }
  }
  next();
});

// Sample Route
app.get('/', (req, res) => {
  res.render('index', { pageTitle: 'Cached SASS Middleware Demo' });
});

app.listen(PORT, () => {
  console.log(`Server running at http://localhost:${PORT}`);
});

```

---

## Step-by-Step Testing & Verification

1. **Start the server:**
```bash
node server.js

```


2. **Test First Request (Cache MISS):**
Execute `curl` to fetch `/main.css` and observe the custom `X-Cache` header:
```bash
curl -i http://localhost:3000/main.css

```


**Response Header:**
```http
HTTP/1.1 200 OK
Content-Type: text/css; charset=utf-8
X-Cache: MISS

```


3. **Test Second Request (Cache HIT):**
Request the same URL again without editing any `.scss` files:
```bash
curl -i http://localhost:3000/main.css

```


**Response Header:**
```http
HTTP/1.1 200 OK
Content-Type: text/css; charset=utf-8
X-Cache: HIT

```


4. **Test File Invalidation:**
Edit and save `styles/main.scss` (or `touch styles/main.scss` in terminal). Re-run `curl`:
```bash
curl -i http://localhost:3000/main.css

```


The header switches back to `X-Cache: MISS`, indicating the middleware detected the updated timestamp and recompiled the file.

---


To enable client-side browser caching, you can set the standard **`ETag`** and **`Cache-Control`** HTTP response headers alongside your server-side `mtimeMs` cache.

When a browser makes subsequent requests with an `If-None-Match` header containing the cached `ETag`, Express can instantly return an empty **`304 Not Modified`** response, saving bandwidth and processing time.

---

## Official Documentation References

* **MDN HTTP Caching & ETags:** Explains conditional requests using `ETag` and `If-None-Match` headers. Reference: [MDN HTTP Caching Guide](https://developer.mozilla.org/en-US/docs/Web/HTTP/Caching).
* **Node.js `crypto` Module:** Built-in module used to generate lightweight hash strings (like MD5 or SHA-256) for ETag creation. Reference: [Node.js Crypto API](https://nodejs.org/api/crypto.html).

---

## Complete `server.js` Implementation

Here is the updated `server.js` featuring both **server-side `mtimeMs` caching** and **client-side HTTP conditional caching (ETag / 304 Not Modified)**:

```javascript
const express = require('express');
const sass = require('sass');
const path = require('path');
const fs = require('fs');
const crypto = require('crypto');

const app = express();
const PORT = process.env.PORT || 3000;

const SASS_DIR = path.join(__dirname, 'styles');

app.set('view engine', 'pug');
app.set('views', path.join(__dirname, 'views'));

/**
 * In-Memory SASS Cache
 * Structure: Map<filePath, { mtimeMs: number, css: string, etag: string }>
 */
const sassCache = new Map();

/**
 * Helper to generate a strong ETag based on CSS content hash
 */
function generateETag(content) {
  const hash = crypto.createHash('md5').update(content).digest('hex');
  return `"${hash}"`;
}

/**
 * SASS Middleware with Server-Side & Client-Side Caching (ETag / Cache-Control)
 */
app.use((req, res, next) => {
  if (req.path.endsWith('.css')) {
    const filename = path.basename(req.path, '.css');
    const scssPath = path.join(SASS_DIR, `${filename}.scss`);

    if (fs.existsSync(scssPath)) {
      try {
        const stats = fs.statSync(scssPath);
        const currentMtime = stats.mtimeMs;

        let cached = sassCache.get(scssPath);

        // Recompile if missing or if source file changed
        if (!cached || cached.mtimeMs !== currentMtime) {
          const result = sass.compile(scssPath, {
            style: 'expanded',
            sourceMap: false,
            loadPaths: [SASS_DIR]
          });

          const etag = generateETag(result.css);

          cached = {
            mtimeMs: currentMtime,
            css: result.css,
            etag: etag
          };

          sassCache.set(scssPath, cached);
        }

        // Set Standard HTTP Caching Headers
        res.setHeader('Cache-Control', 'public, max-age=0, must-revalidate');
        res.setHeader('ETag', cached.etag);
        res.type('text/css');

        // Check Client Conditional Request (If-None-Match)
        const clientETag = req.headers['if-none-match'];
        if (clientETag && clientETag === cached.etag) {
          // Client has the latest version -> return 304 Not Modified
          return res.status(304).end();
        }

        // Send full response if cache missed or browser had old ETag
        return res.send(cached.css);

      } catch (err) {
        console.error(`SASS Compilation Error in ${scssPath}:`, err.message);
        return res.status(500).send(`/* SASS Compilation Error:\n${err.message} */`);
      }
    }
  }
  next();
});

app.get('/', (req, res) => {
  res.render('index', { pageTitle: 'Browser Caching Demo' });
});

app.listen(PORT, () => {
  console.log(`Server running at http://localhost:${PORT}`);
});

```

---

## Step-by-Step Testing & Verification

1. **Start the server:**
```bash
node server.js

```


2. **First Request (Fetch full CSS & get ETag):**
```bash
curl -i http://localhost:3000/main.css

```


**Expected Response Headers:**
```http
HTTP/1.1 200 OK
Cache-Control: public, max-age=0, must-revalidate
ETag: "9a5e8f4b1c2d3e4f5a6b7c8d9e0f1a2b"
Content-Type: text/css; charset=utf-8

```


3. **Second Conditional Request (Send ETag via `If-None-Match`):**
Copy the `ETag` string returned in step 2 and pass it in the next request:
```bash
curl -i -H 'If-None-Match: "9a5e8f4b1c2d3e4f5a6b7c8d9e0f1a2b"' http://localhost:3000/main.css

```


**Expected Response:**
```http
HTTP/1.1 304 Not Modified
Cache-Control: public, max-age=0, must-revalidate
ETag: "9a5e8f4b1c2d3e4f5a6b7c8d9e0f1a2b"

```


*(Notice that no body content is sent, saving network transfer time).*
4. **Invalidation Test:**
Modify `styles/main.scss`. Re-run the command from step 3. Because the compiled CSS content hash changes, the ETag changes, and the server responds with a full `200 OK` and the newly updated CSS.

---


To invalidate `main.css` whenever an imported partial file (like `_variables.scss` or `_card.scss`) changes, you can use Dart Sass's `loadedUrls` property returned by `sass.compile()`.

`loadedUrls` gives you an array of absolute file URLs for **every partial imported during compilation**. By recording the maximum `mtimeMs` across all loaded files, the cache will automatically invalidate whenever any dependency changes.

---

## Official Documentation References

* **Dart Sass `CompileResult.loadedUrls`:** An array of canonical URLs for all SASS files loaded and executed during compilation. Reference: [Sass JavaScript API `CompileResult` Docs](https://www.google.com/search?q=https://sass-lang.com/documentation/js-api/interfaces/compileresult/%23loadedUrls).
* **Node.js `fileURLToPath` (`node:url`):** Converts file URLs (e.g., `file:///path/to/_variables.scss`) returned by `loadedUrls` into standard file system paths usable by `fs.statSync`. Reference: [Node.js URL API Docs](https://www.google.com/search?q=https://nodejs.org/api/url.html%23urlfileurltopathurl).

---

## Complete `server.js` Implementation

Here is the updated `server.js` file featuring dependency-aware cache invalidation:

```javascript
const express = require('express');
const sass = require('sass');
const path = require('path');
const fs = require('fs');
const crypto = require('crypto');
const { fileURLToPath } = require('url');

const app = express();
const PORT = process.env.PORT || 3000;

const SASS_DIR = path.join(__dirname, 'styles');

app.set('view engine', 'pug');
app.set('views', path.join(__dirname, 'views'));

/**
 * In-Memory SASS Cache
 * Structure: Map<filePath, { maxMtimeMs: number, dependencies: string[], css: string, etag: string }>
 */
const sassCache = new Map();

function generateETag(content) {
  const hash = crypto.createHash('md5').update(content).digest('hex');
  return `"${hash}"`;
}

/**
 * Calculates the latest modification timestamp among the entry file and all its imported partials.
 * @param {string[]} dependencies Array of absolute file paths for all imported SASS files
 * @returns {number} The highest mtimeMs value found
 */
function getMaxMtime(dependencies) {
  let maxMtime = 0;
  for (const filePath of dependencies) {
    if (fs.existsSync(filePath)) {
      const stats = fs.statSync(filePath);
      if (stats.mtimeMs > maxMtime) {
        maxMtime = stats.mtimeMs;
      }
    }
  }
  return maxMtime;
}

/**
 * SASS Middleware with Dependency Tracking & Cache Invalidation
 */
app.use((req, res, next) => {
  if (req.path.endsWith('.css')) {
    const filename = path.basename(req.path, '.css');
    const scssPath = path.join(SASS_DIR, `${filename}.scss`);

    if (fs.existsSync(scssPath)) {
      try {
        let cached = sassCache.get(scssPath);
        let isStale = true;

        if (cached) {
          // Check if any tracked dependency (or the root file) was modified
          const currentMaxMtime = getMaxMtime(cached.dependencies);
          if (currentMaxMtime <= cached.maxMtimeMs) {
            isStale = false;
          }
        }

        // Recompile if cache is missing or any dependency changed
        if (isStale) {
          const result = sass.compile(scssPath, {
            style: 'expanded',
            sourceMap: false,
            loadPaths: [SASS_DIR]
          });

          // Convert loadedUrls (URL objects) into absolute file paths
          const dependencies = result.loadedUrls.map(url => fileURLToPath(url));

          // Find the maximum modification timestamp across all imported files
          const maxMtimeMs = getMaxMtime(dependencies);
          const etag = generateETag(result.css);

          cached = {
            maxMtimeMs,
            dependencies,
            css: result.css,
            etag
          };

          sassCache.set(scssPath, cached);
        }

        // Serve Standard Caching & ETag Headers
        res.setHeader('Cache-Control', 'public, max-age=0, must-revalidate');
        res.setHeader('ETag', cached.etag);
        res.type('text/css');

        // Check Client Conditional Request
        const clientETag = req.headers['if-none-match'];
        if (clientETag && clientETag === cached.etag) {
          return res.status(304).end();
        }

        return res.send(cached.css);

      } catch (err) {
        console.error(`SASS Compilation Error in ${scssPath}:`, err.message);
        return res.status(500).send(`/* SASS Compilation Error:\n${err.message} */`);
      }
    }
  }
  next();
});

app.get('/', (req, res) => {
  res.render('index', { pageTitle: 'Dependency-Aware SASS Caching' });
});

app.listen(PORT, () => {
  console.log(`Server running at http://localhost:${PORT}`);
});

```

---

## Step-by-Step Testing & Verification

1. **Start the server:**
```bash
node server.js

```


2. **Make initial request:**
```bash
curl -i http://localhost:3000/main.css

```


*The server compiles `main.scss`, tracks all imported partials (e.g., `_variables.scss`, `_card.scss`), caches the CSS, and returns an `ETag`.*
3. **Modify an imported partial:**
Open `styles/abstract/_variables.scss` and change a color variable, or run:
```bash
touch styles/abstract/_variables.scss

```


4. **Re-request the main CSS file:**
```bash
curl -i http://localhost:3000/main.css

```


* `getMaxMtime()` detects that `_variables.scss` has a higher `mtimeMs` than the cached `maxMtimeMs`.
* The cache is invalidated, `sass.compile()` runs automatically, and the updated CSS with a new `ETag` is returned.

---
To read variable values from JSON files—both from a global JSON config and from page/file-specific JSON files—you can create a helper utility in Express and pass the merged data into your Pug templates via `res.locals` or directly inside your routes.

Below is the complete implementation showing how to set up global variables, per-file variables, and how they merge together so specific pages can override global defaults.

---

## Official Documentation References

* **Node.js File System (`fs.readFileSync` / `JSON.parse`):** Used to read and parse JSON configuration files synchronously during request processing or initialization. Reference: [Node.js File System API](https://nodejs.org/api/fs.html).
* **Express `res.locals`:** An object that contains response local variables scoped to the request, which are made available to templates rendered during that request. Reference: [Express `res.locals` Guide](https://www.google.com/search?q=https://expressjs.com/en/api.html%23res.locals).

---

## Directory Structure

```text
sass-express-demo/
├── package.json
├── server.js
├── data/
│   ├── global.json
│   ├── index.json
│   └── about.json
├── styles/
│   └── main.scss
└── views/
    ├── layouts/
    │   └── main-layout.pug
    └── index.pug

```

---

## Complete Implementation

### 1. Global JSON Config (`data/global.json`)

```json
{
  "siteName": "Express SASS App",
  "author": "Raul",
  "footerText": "All rights reserved.",
  "themeColor": "#2563eb",
  "navLinks": [
    { "label": "Home", "url": "/" },
    { "label": "About", "url": "/about" }
  ]
}

```

### 2. Page-Specific JSON Config (`data/index.json`)

```json
{
  "pageTitle": "Home Dashboard",
  "welcomeHeading": "Welcome to the App",
  "description": "This text comes from index.json, overriding or adding to global.json.",
  "cards": [
    {
      "title": "Global Variables",
      "description": "Shared site-wide configuration read from data/global.json."
    },
    {
      "title": "File Variables",
      "description": "Page-specific data loaded dynamically from data/index.json."
    }
  ]
}

```

### 3. Data Loader Utility in `server.js`

Here is the complete `server.js` incorporating global JSON loading, dynamic per-file JSON loading, deep merging, and your dependency-aware SASS middleware:

```javascript
const express = require('express');
const sass = require('sass');
const path = require('path');
const fs = require('fs');
const crypto = require('crypto');
const { fileURLToPath } = require('url');

const app = express();
const PORT = process.env.PORT || 3000;

const SASS_DIR = path.join(__dirname, 'styles');
const DATA_DIR = path.join(__dirname, 'data');

app.set('view engine', 'pug');
app.set('views', path.join(__dirname, 'views'));

// In-Memory SASS Cache
const sassCache = new Map();

function generateETag(content) {
  return `"${crypto.createHash('md5').update(content).digest('hex')}"`;
}

function getMaxMtime(dependencies) {
  let maxMtime = 0;
  for (const filePath of dependencies) {
    if (fs.existsSync(filePath)) {
      const stats = fs.statSync(filePath);
      if (stats.mtimeMs > maxMtime) maxMtime = stats.mtimeMs;
    }
  }
  return maxMtime;
}

/**
 * Helper: Safely reads and parses a JSON file if it exists.
 * @param {string} filePath Absolute path to JSON file
 * @returns {object} Parsed JSON or empty object
 */
function readJsonFile(filePath) {
  if (fs.existsSync(filePath)) {
    try {
      const rawData = fs.readFileSync(filePath, 'utf8');
      return JSON.parse(rawData);
    } catch (err) {
      console.error(`Error reading JSON file at ${filePath}:`, err.message);
    }
  }
  return {};
}

/**
 * Helper: Merges global variables with page-specific variables.
 * Page-specific values overwrite global values if keys conflict.
 * @param {string} pageName Filename of the page (without extension)
 * @returns {object} Merged variables
 */
function getPageVariables(pageName) {
  const globalData = readJsonFile(path.join(DATA_DIR, 'global.json'));
  const pageData = readJsonFile(path.join(DATA_DIR, `${pageName}.json`));

  return {
    ...globalData,
    ...pageData
  };
}

// Global Express Middleware: Expose global data to all templates
app.use((req, res, next) => {
  res.locals.global = readJsonFile(path.join(DATA_DIR, 'global.json'));
  next();
});

// On-the-Fly SASS Compilation Middleware
app.use((req, res, next) => {
  if (req.path.endsWith('.css')) {
    const filename = path.basename(req.path, '.css');
    const scssPath = path.join(SASS_DIR, `${filename}.scss`);

    if (fs.existsSync(scssPath)) {
      try {
        let cached = sassCache.get(scssPath);
        let isStale = true;

        if (cached) {
          const currentMaxMtime = getMaxMtime(cached.dependencies);
          if (currentMaxMtime <= cached.maxMtimeMs) {
            isStale = false;
          }
        }

        if (isStale) {
          const result = sass.compile(scssPath, {
            style: 'expanded',
            sourceMap: false,
            loadPaths: [SASS_DIR]
          });

          const dependencies = result.loadedUrls.map(url => fileURLToPath(url));
          const maxMtimeMs = getMaxMtime(dependencies);
          const etag = generateETag(result.css);

          cached = { maxMtimeMs, dependencies, css: result.css, etag };
          sassCache.set(scssPath, cached);
        }

        res.setHeader('Cache-Control', 'public, max-age=0, must-revalidate');
        res.setHeader('ETag', cached.etag);
        res.type('text/css');

        const clientETag = req.headers['if-none-match'];
        if (clientETag && clientETag === cached.etag) {
          return res.status(304).end();
        }

        return res.send(cached.css);
      } catch (err) {
        console.error(`SASS Compilation Error in ${scssPath}:`, err.message);
        return res.status(500).send(`/* SASS Compilation Error:\n${err.message} */`);
      }
    }
  }
  next();
});

// Dynamic Page Routing Helper
app.get('/', (req, res) => {
  const pageVars = getPageVariables('index');
  res.render('index', pageVars);
});

// Generic Route Handler for standard pages (e.g., /about -> views/about.pug + data/about.json)
app.get('/:page', (req, res, next) => {
  const pageName = req.params.page;
  const viewPath = path.join(__dirname, 'views', `${pageName}.pug`);

  if (fs.existsSync(viewPath)) {
    const pageVars = getPageVariables(pageName);
    return res.render(pageName, pageVars);
  }
  next();
});

app.listen(PORT, () => {
  console.log(`Server running at http://localhost:${PORT}`);
});

```

---

### 4. Master Layout (`views/layouts/main-layout.pug`)

Reads global parameters like `siteName`, `navLinks`, and `footerText` directly:

```pug
doctype html
html(lang="en")
  head
    meta(charset="UTF-8")
    meta(name="viewport", content="width=device-width, initial-scale=1.0")
    title= pageTitle ? `${pageTitle} | ${siteName}` : siteName
    link(rel="stylesheet", href="/main.css")
  body
    header.site-header
      nav.nav-container
        a.brand(href="/")= siteName
        if navLinks
          ul.nav-links
            each link in navLinks
              li: a(href=link.url)= link.label

    main.main-content
      block content

    footer.site-footer
      p &copy; #{new Date().getFullYear()} #{author}. #{footerText}

```

---

### 5. Page Template (`views/index.pug`)

Uses page-specific values merged with the global context:

```pug
extends layouts/main-layout

block content
  h1= welcomeHeading
  p= description

  if cards
    .grid-container
      each item in cards
        .card
          h2.card-title= item.title
          p.card-description= item.description

```

---

## Step-by-Step Testing & Verification

1. **Create directories:**
```bash
mkdir -p data views/layouts styles

```


2. **Start the server:**
```bash
node server.js

```


3. **Test in browser:**
Open `http://localhost:3000/`.
* Title tag will render: `"Home Dashboard | Express SASS App"`.
* The header and footer display values loaded from `global.json`.
* The main content area renders headings and cards loaded from `index.json`.


---
To inject JSON variables directly into your SASS compilation, you can use Dart Sass's `compileString()` API along with the `additionalData` pattern.

By dynamically generating a string of SCSS variable declarations (e.g., `$theme-color: #2563eb;`) from `data/global.json` and prepending it to your source `.scss` file content before compiling, all your SASS files will automatically have access to your JSON configuration.

---

## Official Documentation References

* **Dart Sass `compileString` API:** Compiles a string of SASS code directly into CSS. Reference: [Sass JavaScript API `compileString` Docs](https://sass-lang.com/documentation/js-api/functions/compileString/).
* **Sass Variable Syntax:** Explains variable definitions and namespacing in SASS. Reference: [Sass Variables Guide](https://sass-lang.com/documentation/variables/).

---

## Complete `server.js` Implementation

Here is the updated `server.js` file featuring JSON-to-SASS variable injection along with dependency-aware caching:

```javascript
const express = require('express');
const sass = require('sass');
const path = require('path');
const fs = require('fs');
const crypto = require('crypto');
const { fileURLToPath } = require('url');

const app = express();
const PORT = process.env.PORT || 3000;

const SASS_DIR = path.join(__dirname, 'styles');
const DATA_DIR = path.join(__dirname, 'data');

app.set('view engine', 'pug');
app.set('views', path.join(__dirname, 'views'));

// In-Memory SASS Cache
const sassCache = new Map();

function generateETag(content) {
  return `"${crypto.createHash('md5').update(content).digest('hex')}"`;
}

/**
 * Safely reads and parses a JSON file
 */
function readJsonFile(filePath) {
  if (fs.existsSync(filePath)) {
    try {
      return JSON.parse(fs.readFileSync(filePath, 'utf8'));
    } catch (err) {
      console.error(`Error reading JSON file at ${filePath}:`, err.message);
    }
  }
  return {};
}

/**
 * Converts JS/JSON key-value pairs into SCSS variable declarations.
 * Example: { themeColor: '#2563eb' } -> "$themeColor: #2563eb;\n"
 */
function convertJsonToScssVariables(jsonObj) {
  let scssVars = '/* Dynamically Injected JSON Variables */\n';
  
  for (const [key, value] of Object.entries(jsonObj)) {
    // Convert camelCase or standard keys into valid SCSS variable names
    const scssVarName = `$${key.replace(/([A-Z])/g, '-$1').toLowerCase()}`;
    
    if (typeof value === 'string') {
      scssVars += `${scssVarName}: ${value};\n`;
    } else if (typeof value === 'number') {
      scssVars += `${scssVarName}: ${value};\n`;
    }
  }
  
  return scssVars + '\n';
}

function getMaxMtime(dependencies, jsonFilePath) {
  let maxMtime = 0;
  
  // Check JSON file mtime
  if (fs.existsSync(jsonFilePath)) {
    maxMtime = fs.statSync(jsonFilePath).mtimeMs;
  }

  // Check SASS dependencies mtime
  for (const filePath of dependencies) {
    if (fs.existsSync(filePath)) {
      const stats = fs.statSync(filePath);
      if (stats.mtimeMs > maxMtime) maxMtime = stats.mtimeMs;
    }
  }
  return maxMtime;
}

/**
 * SASS Middleware with Dynamic JSON Variable Injection
 */
app.use((req, res, next) => {
  if (req.path.endsWith('.css')) {
    const filename = path.basename(req.path, '.css');
    const scssPath = path.join(SASS_DIR, `${filename}.scss`);
    const globalJsonPath = path.join(DATA_DIR, 'global.json');

    if (fs.existsSync(scssPath)) {
      try {
        let cached = sassCache.get(scssPath);
        let isStale = true;

        if (cached) {
          const currentMaxMtime = getMaxMtime(cached.dependencies, globalJsonPath);
          if (currentMaxMtime <= cached.maxMtimeMs) {
            isStale = false;
          }
        }

        if (isStale) {
          // 1. Read source .scss file
          const scssContent = fs.readFileSync(scssPath, 'utf8');

          // 2. Read global JSON and convert to SCSS variables
          const globalData = readJsonFile(globalJsonPath);
          const injectedScssVars = convertJsonToScssVariables(globalData);

          // 3. Prepend JSON variables to the SCSS file content
          const combinedScss = injectedScssVars + scssContent;

          // 4. Compile using sass.compileString
          const result = sass.compileString(combinedScss, {
            style: 'expanded',
            sourceMap: false,
            loadPaths: [SASS_DIR],
            url: path.toNamespacedPath(scssPath)
          });

          const dependencies = result.loadedUrls.map(url => fileURLToPath(url));
          const maxMtimeMs = getMaxMtime(dependencies, globalJsonPath);
          const etag = generateETag(result.css);

          cached = { maxMtimeMs, dependencies, css: result.css, etag };
          sassCache.set(scssPath, cached);
        }

        res.setHeader('Cache-Control', 'public, max-age=0, must-revalidate');
        res.setHeader('ETag', cached.etag);
        res.type('text/css');

        const clientETag = req.headers['if-none-match'];
        if (clientETag && clientETag === cached.etag) {
          return res.status(304).end();
        }

        return res.send(cached.css);
      } catch (err) {
        console.error(`SASS Compilation Error in ${scssPath}:`, err.message);
        return res.status(500).send(`/* SASS Compilation Error:\n${err.message} */`);
      }
    }
  }
  next();
});

app.get('/', (req, res) => {
  const globalData = readJsonFile(path.join(DATA_DIR, 'global.json'));
  res.render('index', globalData);
});

app.listen(PORT, () => {
  console.log(`Server running at http://localhost:${PORT}`);
});

```

---

## Example Usage in SCSS Files

### 1. `data/global.json`

```json
{
  "themeColor": "#2563eb",
  "fontSizeBase": "16px",
  "borderRadius": "8px"
}

```

### 2. `styles/main.scss`

You can now reference variables directly using SCSS hyphenated variable syntax (e.g., `$theme-color`) without declaring them in SASS:

```scss
body {
  font-size: $font-size-base;
  
  .card {
    border-radius: $border-radius;
    border-top: 4px solid $theme-color;

    h1 {
      color: $theme-color;
    }
  }
}

```

---

## Testing & Verification

1. **Start the server:**
```bash
node server.js

```


2. **Inspect compiled CSS output:**
```bash
curl -i http://localhost:3000/main.css

```


**Expected Output:**
```css
body {
  font-size: 16px;
}
body .card {
  border-radius: 8px;
  border-top: 4px solid #2563eb;
}
body .card h1 {
  color: #2563eb;
}

```


3. **Verify invalidation on JSON updates:**
Edit `"themeColor": "#dc2626"` inside `data/global.json` and refresh `http://localhost:3000/main.css`. The middleware automatically detects the timestamp change in `global.json`, invalidates the cache, and outputs the updated color `#dc2626`.


----
To convert nested JSON structures into native SASS maps (e.g., `$theme: (primary: #2563eb, font: (family: sans-serif))`), you can implement a recursive function that converts JS primitives to SCSS values and nested objects into SASS map syntax `(key: val, key: val)`.

---

## Official Documentation References

* **Dart Sass Maps:** SASS maps hold key-value pairs and are declared using parentheses `(key: value)`. Reference: [Sass Maps Documentation](https://sass-lang.com/documentation/values/maps/).
* **JavaScript Recursion:** Used to traverse arbitrary depths of nested JSON objects. Reference: [MDN JavaScript Functions & Recursion](https://www.google.com/search?q=https://developer.mozilla.org/en-US/docs/Web/JavaScript/Guide/Functions%23recursion).

---

## Recursive `convertJsonToScssVariables` Implementation

Replace your existing `convertJsonToScssVariables` function in `server.js` with the following recursive implementation:

```javascript
/**
 * Recursively converts a JS value into a valid SASS value representation.
 * Supports strings, numbers, booleans, arrays, and nested objects (as SASS maps).
 */
function toScssValue(val, indentLevel = 0) {
  const indent = '  '.repeat(indentLevel);
  const nextIndent = '  '.repeat(indentLevel + 1);

  if (val === null || val === undefined) {
    return 'null';
  }

  if (typeof val === 'string') {
    // If string already looks like a unit/hex/quoted string, output as-is, else quote strings with spaces
    return val.match(/^#|^[0-9]+[a-z%]+$/i) ? val : `"${val}"`;
  }

  if (typeof val === 'number' || typeof val === 'boolean') {
    return String(val);
  }

  if (Array.isArray(val)) {
    const listItems = val.map(item => toScssValue(item, indentLevel + 1)).join(', ');
    return `(${listItems})`;
  }

  if (typeof val === 'object') {
    const entries = Object.entries(val).map(([k, v]) => {
      const formattedKey = k.replace(/([A-Z])/g, '-$1').toLowerCase();
      return `${nextIndent}"${formattedKey}": ${toScssValue(v, indentLevel + 1)}`;
    });

    return `(\n${entries.join(',\n')}\n${indent})`;
  }

  return 'null';
}

/**
 * Converts top-level JSON properties into SCSS variables, converting nested objects to SASS maps.
 */
function convertJsonToScssVariables(jsonObj) {
  let scssVars = '/* Dynamically Injected JSON Variables & Maps */\n';

  for (const [key, value] of Object.entries(jsonObj)) {
    const scssVarName = `$${key.replace(/([A-Z])/g, '-$1').toLowerCase()}`;
    scssVars += `${scssVarName}: ${toScssValue(value, 0)};\n`;
  }

  return scssVars + '\n';
}

```

---

## Example Usage & SASS Access

### 1. Nested JSON (`data/global.json`)

```json
{
  "theme": {
    "colors": {
      "primary": "#2563eb",
      "secondary": "#475569"
    },
    "typography": {
      "fontSize": "16px",
      "fontFamily": "system-ui, sans-serif"
    }
  },
  "borderRadius": "8px"
}

```

### 2. Generated SCSS (Internal Output)

The function converts the nested object into this valid SASS map:

```scss
$theme: (
  "colors": (
    "primary": #2563eb,
    "secondary": #475569
  ),
  "typography": (
    "font-size": 16px,
    "font-family": "system-ui, sans-serif"
  )
);
$border-radius: 8px;

```

### 3. Reading Maps in SCSS (`styles/main.scss`)

Use standard SASS `map.get()` (or `map-get()`) to access nested properties:

```scss
@use 'sass:map';

body {
  font-family: map.get($theme, "typography", "font-family");
  font-size: map.get($theme, "typography", "font-size");

  .card {
    border-radius: $border-radius;
    background-color: map.get($theme, "colors", "primary");
  }
}

```

---

## Step-by-Step Testing & Verification

1. **Restart your server:**
```bash
node server.js

```


2. **Verify generated CSS output:**
```bash
curl -i http://localhost:3000/main.css

```


**Expected Output:**
```css
body {
  font-family: "system-ui, sans-serif";
  font-size: 16px;
}
body .card {
  border-radius: 8px;
  background-color: #2563eb;
}

```


---

To query nested SASS maps using dot-notation string paths like `theme('colors.primary')`, you can write a custom SASS function that splits the dot-delimited path into keys and recursively traverses the `$theme` map using `map.get()`.

Below is the complete implementation, including string-splitting logic in pure SASS and integration into your Express setup.

---

## Official Documentation References

* **Dart Sass `sass:map` Module:** Standard functions for querying map keys (`map.get`, `map.has-key`). Reference: [Sass `sass:map` Documentation](https://sass-lang.com/documentation/modules/map/).
* **Dart Sass `sass:string` Module:** Standard functions for string inspection and manipulation (`string.slice`, `string.index`). Reference: [Sass `sass:string` Documentation](https://sass-lang.com/documentation/modules/string/).

---

## 1. Pure SASS Path Query Implementation

Add this helper function to your SASS files (or an abstract partial file):

```scss
@use 'sass:map';
@use 'sass:string';
@use 'sass:meta';

/// Splits a string by a delimiter into a list of keys
@function -str-split($string, $delimiter: '.') {
  $result: ();
  $running: $string;
  $index: string.index($running, $delimiter);

  @while $index != null {
    $item: string.slice($running, 1, $index - 1);
    $result: append($result, $item);
    $running: string.slice($running, $index + string.length($delimiter));
    $index: string.index($running, $delimiter);
  }

  $result: append($result, $running);
  @return $result;
}

/// Helper function to query nested maps using dot notation e.g. theme('colors.primary')
/// @param {String} $path - Dot-separated key path
/// @param {Map} $source-map - Target map (defaults to global $theme map)
@function theme($path, $source-map: $theme) {
  $keys: -str-split($path, '.');
  $current: $source-map;

  @each $key in $keys {
    @if meta.type-of($current) == 'map' and map.has-key($current, $key) {
      $current: map.get($current, $key);
    } @else {
      @warn "Key '#{$key}' not found in theme path '#{$path}'.";
      @return null;
    }
  }

  @return $current;
}

```

---

## 2. Updated Example SASS Usage (`styles/main.scss`)

With the `theme()` function defined and `$theme` injected from your `global.json`, you can retrieve nested map values cleanly:

```scss
// Supposing $theme is injected from data/global.json:
// {
//   "theme": {
//     "colors": { "primary": "#2563eb", "secondary": "#475569" },
//     "typography": { "fontSize": "16px" }
//   }
// }

body {
  font-size: theme('typography.font-size');
  background-color: #f8fafc;

  .card {
    border-top: 4px solid theme('colors.primary');

    h1 {
      color: theme('colors.primary');
    }

    p {
      color: theme('colors.secondary');
    }
  }
}

```

---

## Step-by-Step Testing & Verification

1. **Start your Express server:**
```bash
node server.js

```


2. **Fetch compiled CSS:**
```bash
curl -i http://localhost:3000/main.css

```


**Expected Output:**
```css
body {
  font-size: 16px;
  background-color: #f8fafc;
}
body .card {
  border-top: 4px solid #2563eb;
}
body .card h1 {
  color: #2563eb;
}
body .card p {
  color: #475569;
}

```


---
To automatically prepend the `theme()` helper function alongside your JSON variables in `server.js`, you can define the SASS function code as a static string and include it during string concatenation in your SASS middleware.

---

## Official Documentation References

* **Dart Sass `compileString` API:** Evaluates a single string of combined SASS code containing functions, variables, and imported modules. Reference: [Sass JavaScript API `compileString` Docs](https://sass-lang.com/documentation/js-api/functions/compileString/).

---

## Complete `server.js` Implementation

Here is the updated `server.js` file featuring automatic injection of `sass:map`, `sass:string`, `sass:meta`, the `theme()` helper function, and your `global.json` variables:

```javascript
const express = require('express');
const sass = require('sass');
const path = require('path');
const fs = require('fs');
const crypto = require('crypto');
const { fileURLToPath } = require('url');

const app = express();
const PORT = process.env.PORT || 3000;

const SASS_DIR = path.join(__dirname, 'styles');
const DATA_DIR = path.join(__dirname, 'data');

app.set('view engine', 'pug');
app.set('views', path.join(__dirname, 'views'));

// In-Memory SASS Cache
const sassCache = new Map();

function generateETag(content) {
  return `"${crypto.createHash('md5').update(content).digest('hex')}"`;
}

function readJsonFile(filePath) {
  if (fs.existsSync(filePath)) {
    try {
      return JSON.parse(fs.readFileSync(filePath, 'utf8'));
    } catch (err) {
      console.error(`Error reading JSON file at ${filePath}:`, err.message);
    }
  }
  return {};
}

/**
 * Static SASS Helper Utilities String
 * Uses built-in modules and defines the theme() dot-notation lookup function
 */
const SASS_THEME_HELPER = `
@use 'sass:map';
@use 'sass:string';
@use 'sass:meta';

@function -str-split($string, $delimiter: '.') {
  $result: ();
  $running: $string;
  $index: string.index($running, $delimiter);

  @while $index != null {
    $item: string.slice($running, 1, $index - 1);
    $result: append($result, $item);
    $running: string.slice($running, $index + string.length($delimiter));
    $index: string.index($running, $delimiter);
  }

  $result: append($result, $running);
  @return $result;
}

@function theme($path, $fallback: null, $source-map: $theme) {
  $keys: -str-split($path, '.');
  $current: $source-map;

  @each $key in $keys {
    @if meta.type-of($current) == 'map' and map.has-key($current, $key) {
      $current: map.get($current, $key);
    } @else {
      @return $fallback;
    }
  }

  @return $current;
}
`;

/**
 * Converts JS primitives and objects into SCSS values/maps recursively
 */
function toScssValue(val, indentLevel = 0) {
  const indent = '  '.repeat(indentLevel);
  const nextIndent = '  '.repeat(indentLevel + 1);

  if (val === null || val === undefined) return 'null';

  if (typeof val === 'string') {
    return val.match(/^#|^[0-9]+[a-z%]+$/i) ? val : `"${val}"`;
  }

  if (typeof val === 'number' || typeof val === 'boolean') {
    return String(val);
  }

  if (Array.isArray(val)) {
    const listItems = val.map(item => toScssValue(item, indentLevel + 1)).join(', ');
    return `(${listItems})`;
  }

  if (typeof val === 'object') {
    const entries = Object.entries(val).map(([k, v]) => {
      const formattedKey = k.replace(/([A-Z])/g, '-$1').toLowerCase();
      return `${nextIndent}"${formattedKey}": ${toScssValue(v, indentLevel + 1)}`;
    });
    return `(\n${entries.join(',\n')}\n${indent})`;
  }

  return 'null';
}

function convertJsonToScssVariables(jsonObj) {
  let scssVars = '/* Dynamically Injected JSON Variables */\n';
  for (const [key, value] of Object.entries(jsonObj)) {
    const scssVarName = `$${key.replace(/([A-Z])/g, '-$1').toLowerCase()}`;
    scssVars += `${scssVarName}: ${toScssValue(value, 0)};\n`;
  }
  return scssVars + '\n';
}

function getMaxMtime(dependencies, jsonFilePath) {
  let maxMtime = 0;
  if (fs.existsSync(jsonFilePath)) {
    maxMtime = fs.statSync(jsonFilePath).mtimeMs;
  }
  for (const filePath of dependencies) {
    if (fs.existsSync(filePath)) {
      const stats = fs.statSync(filePath);
      if (stats.mtimeMs > maxMtime) maxMtime = stats.mtimeMs;
    }
  }
  return maxMtime;
}

/**
 * SASS Middleware with Auto-Injected Theme Helper & JSON Variables
 */
app.use((req, res, next) => {
  if (req.path.endsWith('.css')) {
    const filename = path.basename(req.path, '.css');
    const scssPath = path.join(SASS_DIR, `${filename}.scss`);
    const globalJsonPath = path.join(DATA_DIR, 'global.json');

    if (fs.existsSync(scssPath)) {
      try {
        let cached = sassCache.get(scssPath);
        let isStale = true;

        if (cached) {
          const currentMaxMtime = getMaxMtime(cached.dependencies, globalJsonPath);
          if (currentMaxMtime <= cached.maxMtimeMs) {
            isStale = false;
          }
        }

        if (isStale) {
          const scssContent = fs.readFileSync(scssPath, 'utf8');
          const globalData = readJsonFile(globalJsonPath);
          const injectedScssVars = convertJsonToScssVariables(globalData);

          // Combine: Helper Functions + Injected Variables + User SCSS File Content
          const combinedScss = SASS_THEME_HELPER + '\n' + injectedScssVars + '\n' + scssContent;

          const result = sass.compileString(combinedScss, {
            style: 'expanded',
            sourceMap: false,
            loadPaths: [SASS_DIR],
            url: path.toNamespacedPath(scssPath)
          });

          const dependencies = result.loadedUrls.map(url => fileURLToPath(url));
          const maxMtimeMs = getMaxMtime(dependencies, globalJsonPath);
          const etag = generateETag(result.css);

          cached = { maxMtimeMs, dependencies, css: result.css, etag };
          sassCache.set(scssPath, cached);
        }

        res.setHeader('Cache-Control', 'public, max-age=0, must-revalidate');
        res.setHeader('ETag', cached.etag);
        res.type('text/css');

        const clientETag = req.headers['if-none-match'];
        if (clientETag && clientETag === cached.etag) {
          return res.status(304).end();
        }

        return res.send(cached.css);
      } catch (err) {
        console.error(`SASS Compilation Error in ${scssPath}:`, err.message);
        return res.status(500).send(`/* SASS Compilation Error:\n${err.message} */`);
      }
    }
  }
  next();
});

app.get('/', (req, res) => {
  const globalData = readJsonFile(path.join(DATA_DIR, 'global.json'));
  res.render('index', globalData);
});

app.listen(PORT, () => {
  console.log(`Server running at http://localhost:${PORT}`);
});

```

---

## Clean Usage in `.scss` Files

Now every `.scss` file in your project can call `theme('path.to.key')` or `theme('path.to.key', fallbackValue)` directly without writing any `@use` or declaring helper functions:

```scss
body {
  font-family: theme('theme.typography.font-family', sans-serif);
  background-color: theme('theme.colors.bg', #f8fafc);

  .card {
    border-radius: theme('border-radius', 4px);
    color: theme('theme.colors.primary', #000000);
  }
}

```

---

## Verification

1. **Run the server:**
```bash
node server.js

```


2. **Fetch compiled CSS:**
```bash
curl -i http://localhost:3000/main.css

```


**Expected Result:** The `theme()` function resolves the paths against your `$theme` variable map without throwing undefined function errors.


---
To automatically prepend the `theme()` helper function alongside your JSON variables in `server.js`, you can define the SASS function code as a static string and include it during string concatenation in your SASS middleware.

---

## Official Documentation References

* **Dart Sass `compileString` API:** Evaluates a single string of combined SASS code containing functions, variables, and imported modules. Reference: [Sass JavaScript API `compileString` Docs](https://sass-lang.com/documentation/js-api/functions/compileString/).

---

## Complete `server.js` Implementation

Here is the updated `server.js` file featuring automatic injection of `sass:map`, `sass:string`, `sass:meta`, the `theme()` helper function, and your `global.json` variables:

```javascript
const express = require('express');
const sass = require('sass');
const path = require('path');
const fs = require('fs');
const crypto = require('crypto');
const { fileURLToPath } = require('url');

const app = express();
const PORT = process.env.PORT || 3000;

const SASS_DIR = path.join(__dirname, 'styles');
const DATA_DIR = path.join(__dirname, 'data');

app.set('view engine', 'pug');
app.set('views', path.join(__dirname, 'views'));

// In-Memory SASS Cache
const sassCache = new Map();

function generateETag(content) {
  return `"${crypto.createHash('md5').update(content).digest('hex')}"`;
}

function readJsonFile(filePath) {
  if (fs.existsSync(filePath)) {
    try {
      return JSON.parse(fs.readFileSync(filePath, 'utf8'));
    } catch (err) {
      console.error(`Error reading JSON file at ${filePath}:`, err.message);
    }
  }
  return {};
}

/**
 * Static SASS Helper Utilities String
 * Uses built-in modules and defines the theme() dot-notation lookup function
 */
const SASS_THEME_HELPER = `
@use 'sass:map';
@use 'sass:string';
@use 'sass:meta';

@function -str-split($string, $delimiter: '.') {
  $result: ();
  $running: $string;
  $index: string.index($running, $delimiter);

  @while $index != null {
    $item: string.slice($running, 1, $index - 1);
    $result: append($result, $item);
    $running: string.slice($running, $index + string.length($delimiter));
    $index: string.index($running, $delimiter);
  }

  $result: append($result, $running);
  @return $result;
}

@function theme($path, $fallback: null, $source-map: $theme) {
  $keys: -str-split($path, '.');
  $current: $source-map;

  @each $key in $keys {
    @if meta.type-of($current) == 'map' and map.has-key($current, $key) {
      $current: map.get($current, $key);
    } @else {
      @return $fallback;
    }
  }

  @return $current;
}
`;

/**
 * Converts JS primitives and objects into SCSS values/maps recursively
 */
function toScssValue(val, indentLevel = 0) {
  const indent = '  '.repeat(indentLevel);
  const nextIndent = '  '.repeat(indentLevel + 1);

  if (val === null || val === undefined) return 'null';

  if (typeof val === 'string') {
    return val.match(/^#|^[0-9]+[a-z%]+$/i) ? val : `"${val}"`;
  }

  if (typeof val === 'number' || typeof val === 'boolean') {
    return String(val);
  }

  if (Array.isArray(val)) {
    const listItems = val.map(item => toScssValue(item, indentLevel + 1)).join(', ');
    return `(${listItems})`;
  }

  if (typeof val === 'object') {
    const entries = Object.entries(val).map(([k, v]) => {
      const formattedKey = k.replace(/([A-Z])/g, '-$1').toLowerCase();
      return `${nextIndent}"${formattedKey}": ${toScssValue(v, indentLevel + 1)}`;
    });
    return `(\n${entries.join(',\n')}\n${indent})`;
  }

  return 'null';
}

function convertJsonToScssVariables(jsonObj) {
  let scssVars = '/* Dynamically Injected JSON Variables */\n';
  for (const [key, value] of Object.entries(jsonObj)) {
    const scssVarName = `$${key.replace(/([A-Z])/g, '-$1').toLowerCase()}`;
    scssVars += `${scssVarName}: ${toScssValue(value, 0)};\n`;
  }
  return scssVars + '\n';
}

function getMaxMtime(dependencies, jsonFilePath) {
  let maxMtime = 0;
  if (fs.existsSync(jsonFilePath)) {
    maxMtime = fs.statSync(jsonFilePath).mtimeMs;
  }
  for (const filePath of dependencies) {
    if (fs.existsSync(filePath)) {
      const stats = fs.statSync(filePath);
      if (stats.mtimeMs > maxMtime) maxMtime = stats.mtimeMs;
    }
  }
  return maxMtime;
}

/**
 * SASS Middleware with Auto-Injected Theme Helper & JSON Variables
 */
app.use((req, res, next) => {
  if (req.path.endsWith('.css')) {
    const filename = path.basename(req.path, '.css');
    const scssPath = path.join(SASS_DIR, `${filename}.scss`);
    const globalJsonPath = path.join(DATA_DIR, 'global.json');

    if (fs.existsSync(scssPath)) {
      try {
        let cached = sassCache.get(scssPath);
        let isStale = true;

        if (cached) {
          const currentMaxMtime = getMaxMtime(cached.dependencies, globalJsonPath);
          if (currentMaxMtime <= cached.maxMtimeMs) {
            isStale = false;
          }
        }

        if (isStale) {
          const scssContent = fs.readFileSync(scssPath, 'utf8');
          const globalData = readJsonFile(globalJsonPath);
          const injectedScssVars = convertJsonToScssVariables(globalData);

          // Combine: Helper Functions + Injected Variables + User SCSS File Content
          const combinedScss = SASS_THEME_HELPER + '\n' + injectedScssVars + '\n' + scssContent;

          const result = sass.compileString(combinedScss, {
            style: 'expanded',
            sourceMap: false,
            loadPaths: [SASS_DIR],
            url: path.toNamespacedPath(scssPath)
          });

          const dependencies = result.loadedUrls.map(url => fileURLToPath(url));
          const maxMtimeMs = getMaxMtime(dependencies, globalJsonPath);
          const etag = generateETag(result.css);

          cached = { maxMtimeMs, dependencies, css: result.css, etag };
          sassCache.set(scssPath, cached);
        }

        res.setHeader('Cache-Control', 'public, max-age=0, must-revalidate');
        res.setHeader('ETag', cached.etag);
        res.type('text/css');

        const clientETag = req.headers['if-none-match'];
        if (clientETag && clientETag === cached.etag) {
          return res.status(304).end();
        }

        return res.send(cached.css);
      } catch (err) {
        console.error(`SASS Compilation Error in ${scssPath}:`, err.message);
        return res.status(500).send(`/* SASS Compilation Error:\n${err.message} */`);
      }
    }
  }
  next();
});

app.get('/', (req, res) => {
  const globalData = readJsonFile(path.join(DATA_DIR, 'global.json'));
  res.render('index', globalData);
});

app.listen(PORT, () => {
  console.log(`Server running at http://localhost:${PORT}`);
});

```

---

## Clean Usage in `.scss` Files

Now every `.scss` file in your project can call `theme('path.to.key')` or `theme('path.to.key', fallbackValue)` directly without writing any `@use` or declaring helper functions:

```scss
body {
  font-family: theme('theme.typography.font-family', sans-serif);
  background-color: theme('theme.colors.bg', #f8fafc);

  .card {
    border-radius: theme('border-radius', 4px);
    color: theme('theme.colors.primary', #000000);
  }
}

```

---

## Verification

1. **Run the server:**
```bash
node server.js

```


2. **Fetch compiled CSS:**
```bash
curl -i http://localhost:3000/main.css

```


**Expected Result:** The `theme()` function resolves the paths against your `$theme` variable map without throwing undefined function errors.


---



To set up automatic browser reloads when changing JSON or SCSS files, you can integrate the `ws` library with Express to run a WebSocket server, use Node's `fs.watch` to monitor your project folders, and inject a tiny client script into your HTML/Pug templates.

---

## Official Documentation References

* **`ws` (Node.js WebSocket Library):** Standard library for implementing WebSocket servers and clients in Node.js. Reference: [ws GitHub Repository & API Docs](https://github.com/websockets/ws).
* **Node.js `fs.watch`:** Watches for changes in directories or files recursively. Reference: [Node.js File System `fs.watch` API](https://www.google.com/search?q=https://nodejs.org/api/fs.html%23fswatchfilename-options-listener).

---

## Architecture Overview

```text
  [data/*.json] or [styles/*.scss] edited
                     │
                     ▼
          fs.watch() triggers in server.js
                     │
                     ▼
      WebSocket server broadcasts "reload"
                     │
                     ▼
  Client browser receives message -> window.location.reload()

```

---

## Complete Implementation

### 1. Install `ws` Dependency

```bash
npm install ws

```

### 2. Complete Server with WebSocket & Watchers (`server.js`)

```javascript
const express = require('express');
const sass = require('sass');
const path = require('path');
const fs = require('fs');
const crypto = require('crypto');
const http = require('http');
const { WebSocketServer } = require('ws');
const { fileURLToPath } = require('url');

const app = express();
const PORT = process.env.PORT || 3000;

const SASS_DIR = path.join(__dirname, 'styles');
const DATA_DIR = path.join(__dirname, 'data');

app.set('view engine', 'pug');
app.set('views', path.join(__dirname, 'views'));

// Create HTTP Server & Attach Express + WebSocket Server
const server = http.createServer(app);
const wss = new WebSocketServer({ server });

/**
 * Broadcast reload signal to all connected browser clients
 */
function broadcastReload() {
  console.log('[LiveReload] File change detected. Triggering browser reload...');
  wss.clients.forEach(client => {
    if (client.readyState === 1) { // 1 = OPEN
      client.send('reload');
    }
  });
}

/**
 * File Watchers for Live Reloading (debounce to prevent duplicate triggers)
 */
let watchTimer = null;
function triggerDebouncedReload() {
  clearTimeout(watchTimer);
  watchTimer = setTimeout(() => {
    // Clear SASS compilation cache on file change
    sassCache.clear();
    broadcastReload();
  }, 100);
}

// Watch data/ and styles/ directories recursively
if (fs.existsSync(DATA_DIR)) {
  fs.watch(DATA_DIR, { recursive: true }, triggerDebouncedReload);
}
if (fs.existsSync(SASS_DIR)) {
  fs.watch(SASS_DIR, { recursive: true }, triggerDebouncedReload);
}

// In-Memory SASS Cache
const sassCache = new Map();

function generateETag(content) {
  return `"${crypto.createHash('md5').update(content).digest('hex')}"`;
}

function readJsonFile(filePath) {
  if (fs.existsSync(filePath)) {
    try {
      return JSON.parse(fs.readFileSync(filePath, 'utf8'));
    } catch (err) {
      console.error(`Error reading JSON file at ${filePath}:`, err.message);
    }
  }
  return {};
}

const SASS_THEME_HELPER = `
@use 'sass:map';
@use 'sass:string';
@use 'sass:meta';

@function -str-split($string, $delimiter: '.') {
  $result: ();
  $running: $string;
  $index: string.index($running, $delimiter);

  @while $index != null {
    $item: string.slice($running, 1, $index - 1);
    $result: append($result, $item);
    $running: string.slice($running, $index + string.length($delimiter));
    $index: string.index($running, $delimiter);
  }

  $result: append($result, $running);
  @return $result;
}

@function theme($path, $fallback: null, $source-map: $theme) {
  $keys: -str-split($path, '.');
  $current: $source-map;

  @each $key in $keys {
    @if meta.type-of($current) == 'map' and map.has-key($current, $key) {
      $current: map.get($current, $key);
    } @else {
      @return $fallback;
    }
  }

  @return $current;
}
`;

function toScssValue(val, indentLevel = 0) {
  const indent = '  '.repeat(indentLevel);
  const nextIndent = '  '.repeat(indentLevel + 1);

  if (val === null || val === undefined) return 'null';

  if (typeof val === 'string') {
    return val.match(/^#|^[0-9]+[a-z%]+$/i) ? val : `"${val}"`;
  }

  if (typeof val === 'number' || typeof val === 'boolean') {
    return String(val);
  }

  if (Array.isArray(val)) {
    const listItems = val.map(item => toScssValue(item, indentLevel + 1)).join(', ');
    return `(${listItems})`;
  }

  if (typeof val === 'object') {
    const entries = Object.entries(val).map(([k, v]) => {
      const formattedKey = k.replace(/([A-Z])/g, '-$1').toLowerCase();
      return `${nextIndent}"${formattedKey}": ${toScssValue(v, indentLevel + 1)}`;
    });
    return `(\n${entries.join(',\n')}\n${indent})`;
  }

  return 'null';
}

function convertJsonToScssVariables(jsonObj) {
  let scssVars = '/* Dynamically Injected JSON Variables */\n';
  for (const [key, value] of Object.entries(jsonObj)) {
    const scssVarName = `$${key.replace(/([A-Z])/g, '-$1').toLowerCase()}`;
    scssVars += `${scssVarName}: ${toScssValue(value, 0)};\n`;
  }
  return scssVars + '\n';
}

function getMaxMtime(dependencies, jsonFilePath) {
  let maxMtime = 0;
  if (fs.existsSync(jsonFilePath)) {
    maxMtime = fs.statSync(jsonFilePath).mtimeMs;
  }
  for (const filePath of dependencies) {
    if (fs.existsSync(filePath)) {
      const stats = fs.statSync(filePath);
      if (stats.mtimeMs > maxMtime) maxMtime = stats.mtimeMs;
    }
  }
  return maxMtime;
}

// SASS Compilation Middleware
app.use((req, res, next) => {
  if (req.path.endsWith('.css')) {
    const filename = path.basename(req.path, '.css');
    const scssPath = path.join(SASS_DIR, `${filename}.scss`);
    const globalJsonPath = path.join(DATA_DIR, 'global.json');

    if (fs.existsSync(scssPath)) {
      try {
        let cached = sassCache.get(scssPath);
        let isStale = true;

        if (cached) {
          const currentMaxMtime = getMaxMtime(cached.dependencies, globalJsonPath);
          if (currentMaxMtime <= cached.maxMtimeMs) {
            isStale = false;
          }
        }

        if (isStale) {
          const scssContent = fs.readFileSync(scssPath, 'utf8');
          const globalData = readJsonFile(globalJsonPath);
          const injectedScssVars = convertJsonToScssVariables(globalData);

          const combinedScss = SASS_THEME_HELPER + '\n' + injectedScssVars + '\n' + scssContent;

          const result = sass.compileString(combinedScss, {
            style: 'expanded',
            sourceMap: false,
            loadPaths: [SASS_DIR],
            url: path.toNamespacedPath(scssPath)
          });

          const dependencies = result.loadedUrls.map(url => fileURLToPath(url));
          const maxMtimeMs = getMaxMtime(dependencies, globalJsonPath);
          const etag = generateETag(result.css);

          cached = { maxMtimeMs, dependencies, css: result.css, etag };
          sassCache.set(scssPath, cached);
        }

        res.setHeader('Cache-Control', 'no-cache'); // Disable browser caching during active hot-reload testing
        res.setHeader('ETag', cached.etag);
        res.type('text/css');

        return res.send(cached.css);
      } catch (err) {
        console.error(`SASS Compilation Error in ${scssPath}:`, err.message);
        return res.status(500).send(`/* SASS Compilation Error:\n${err.message} */`);
      }
    }
  }
  next();
});

// Middleware to inject `isDev` flag into Pug locals
app.use((req, res, next) => {
  res.locals.isDev = process.env.NODE_ENV !== 'production';
  next();
});

app.get('/', (req, res) => {
  const globalData = readJsonFile(path.join(DATA_DIR, 'global.json'));
  res.render('index', globalData);
});

// Listen on HTTP server (combines Express & WebSockets)
server.listen(PORT, () => {
  console.log(`Server running at http://localhost:${PORT}`);
});

```

---

### 3. Client Auto-Reload Script (`views/layouts/main-layout.pug`)

Add the WebSocket client script right before the closing `body` tag in your Pug master layout:

```pug
doctype html
html(lang="en")
  head
    meta(charset="UTF-8")
    meta(name="viewport", content="width=device-width, initial-scale=1.0")
    title= pageTitle || 'Express App'
    link(rel="stylesheet", href="/main.css")
  body
    block content

    if isDev
      script.
        (function() {
          const protocol = window.location.protocol === 'https:' ? 'wss:' : 'ws:';
          const wsUrl = `${protocol}//${window.location.host}`;
          let socket = new WebSocket(wsUrl);

          socket.onopen = () => console.log('[LiveReload] Connected');
          socket.onmessage = (event) => {
            if (event.data === 'reload') {
              console.log('[LiveReload] Reloading page...');
              window.location.reload();
            }
          };

          socket.onclose = () => {
            console.log('[LiveReload] Disconnected. Retrying in 2s...');
            setTimeout(() => window.location.reload(), 2000);
          };
        })();

```

---

## Step-by-Step Testing & Verification

1. **Start your server:**
```bash
node server.js

```


2. **Open your browser:**
Navigate to `http://localhost:3000` and open the Browser Developer Console (`F12`). You should see:
```text
[LiveReload] Connected

```


3. **Test JSON change:**
Open `data/global.json` and change `"themeColor": "#2563eb"` to `"themeColor": "#16a34a"`. Save the file.
* Node terminal outputs: `[LiveReload] File change detected. Triggering browser reload...`
* The browser instantly reloads and applies the new theme color without manual refreshing.


4. **Test SASS change:**
Edit `styles/main.scss` or any imported SCSS partial. Save the file. The browser automatically reloads with updated styles.


---

To perform CSS hot-swapping without a full page reload, the server sends a targeted message (e.g., `'reload-css'`) over the WebSocket connection when an `.scss` file changes. On receiving this message, the client script appends or updates a cache-busting timestamp parameter (`?v=timestamp`) on all `<link rel="stylesheet">` elements.

This forces the browser to fetch the updated SASS-compiled CSS while preserving the DOM state, scroll position, and JavaScript context.

---

## Official Documentation References

* **DOM `HTMLLinkElement` API:** Updating the `href` attribute on an active stylesheet element triggers an immediate asynchronous fetch and style recalculation. Reference: [MDN HTMLLinkElement API](https://developer.mozilla.org/en-US/docs/Web/API/HTMLLinkElement).
* **WebSocket Message Types:** Differentiating event types (e.g., CSS updates vs. full page reloads) via JSON payloads or structured event strings. Reference: [MDN WebSocket API](https://developer.mozilla.org/en-US/docs/Web/API/WebSocket/send).

---

## Complete Implementation

### 1. Updated Server (`server.js`)

The server distinguishes between changes in `styles/` (which trigger a CSS-only swap) and changes in `data/` or `views/` (which trigger a full page reload).

```javascript
const express = require('express');
const sass = require('sass');
const path = require('path');
const fs = require('fs');
const crypto = require('crypto');
const http = require('http');
const { WebSocketServer } = require('ws');
const { fileURLToPath } = require('url');

const app = express();
const PORT = process.env.PORT || 3000;

const SASS_DIR = path.join(__dirname, 'styles');
const DATA_DIR = path.join(__dirname, 'data');

app.set('view engine', 'pug');
app.set('views', path.join(__dirname, 'views'));

const server = http.createServer(app);
const wss = new WebSocketServer({ server });

/**
 * Broadcast message to all connected clients
 * @param {string} type 'reload-css' or 'reload-page'
 */
function broadcast(type) {
  wss.clients.forEach(client => {
    if (client.readyState === 1) { // 1 = OPEN
      client.send(JSON.stringify({ type }));
    }
  });
}

// In-Memory SASS Cache
const sassCache = new Map();

/**
 * Debounced File Watchers
 */
let cssTimer = null;
let pageTimer = null;

// Watch SASS files -> Trigger CSS Hot-Swap
if (fs.existsSync(SASS_DIR)) {
  fs.watch(SASS_DIR, { recursive: true }, () => {
    clearTimeout(cssTimer);
    cssTimer = setTimeout(() => {
      console.log('[HotReload] SASS changed. Triggering CSS hot-swap...');
      sassCache.clear();
      broadcast('reload-css');
    }, 100);
  });
}

// Watch JSON Data -> Trigger Full Page Reload
if (fs.existsSync(DATA_DIR)) {
  fs.watch(DATA_DIR, { recursive: true }, () => {
    clearTimeout(pageTimer);
    pageTimer = setTimeout(() => {
      console.log('[LiveReload] JSON data changed. Triggering page reload...');
      sassCache.clear();
      broadcast('reload-page');
    }, 100);
  });
}

function generateETag(content) {
  return `"${crypto.createHash('md5').update(content).digest('hex')}"`;
}

function readJsonFile(filePath) {
  if (fs.existsSync(filePath)) {
    try {
      return JSON.parse(fs.readFileSync(filePath, 'utf8'));
    } catch (err) {
      console.error(`Error reading JSON file at ${filePath}:`, err.message);
    }
  }
  return {};
}

const SASS_THEME_HELPER = `
@use 'sass:map';
@use 'sass:string';
@use 'sass:meta';

@function -str-split($string, $delimiter: '.') {
  $result: ();
  $running: $string;
  $index: string.index($running, $delimiter);

  @while $index != null {
    $item: string.slice($running, 1, $index - 1);
    $result: append($result, $item);
    $running: string.slice($running, $index + string.length($delimiter));
    $index: string.index($running, $delimiter);
  }

  $result: append($result, $running);
  @return $result;
}

@function theme($path, $fallback: null, $source-map: $theme) {
  $keys: -str-split($path, '.');
  $current: $source-map;

  @each $key in $keys {
    @if meta.type-of($current) == 'map' and map.has-key($current, $key) {
      $current: map.get($current, $key);
    } @else {
      @return $fallback;
    }
  }

  @return $current;
}
`;

function toScssValue(val, indentLevel = 0) {
  const indent = '  '.repeat(indentLevel);
  const nextIndent = '  '.repeat(indentLevel + 1);

  if (val === null || val === undefined) return 'null';
  if (typeof val === 'string') {
    return val.match(/^#|^[0-9]+[a-z%]+$/i) ? val : `"${val}"`;
  }
  if (typeof val === 'number' || typeof val === 'boolean') return String(val);

  if (Array.isArray(val)) {
    const listItems = val.map(item => toScssValue(item, indentLevel + 1)).join(', ');
    return `(${listItems})`;
  }

  if (typeof val === 'object') {
    const entries = Object.entries(val).map(([k, v]) => {
      const formattedKey = k.replace(/([A-Z])/g, '-$1').toLowerCase();
      return `${nextIndent}"${formattedKey}": ${toScssValue(v, indentLevel + 1)}`;
    });
    return `(\n${entries.join(',\n')}\n${indent})`;
  }

  return 'null';
}

function convertJsonToScssVariables(jsonObj) {
  let scssVars = '/* Dynamically Injected JSON Variables */\n';
  for (const [key, value] of Object.entries(jsonObj)) {
    const scssVarName = `$${key.replace(/([A-Z])/g, '-$1').toLowerCase()}`;
    scssVars += `${scssVarName}: ${toScssValue(value, 0)};\n`;
  }
  return scssVars + '\n';
}

function getMaxMtime(dependencies, jsonFilePath) {
  let maxMtime = 0;
  if (fs.existsSync(jsonFilePath)) {
    maxMtime = fs.statSync(jsonFilePath).mtimeMs;
  }
  for (const filePath of dependencies) {
    if (fs.existsSync(filePath)) {
      const stats = fs.statSync(filePath);
      if (stats.mtimeMs > maxMtime) maxMtime = stats.mtimeMs;
    }
  }
  return maxMtime;
}

// SASS Middleware
app.use((req, res, next) => {
  if (req.path.endsWith('.css')) {
    const filename = path.basename(req.path, '.css');
    const scssPath = path.join(SASS_DIR, `${filename}.scss`);
    const globalJsonPath = path.join(DATA_DIR, 'global.json');

    if (fs.existsSync(scssPath)) {
      try {
        let cached = sassCache.get(scssPath);
        let isStale = true;

        if (cached) {
          const currentMaxMtime = getMaxMtime(cached.dependencies, globalJsonPath);
          if (currentMaxMtime <= cached.maxMtimeMs) {
            isStale = false;
          }
        }

        if (isStale) {
          const scssContent = fs.readFileSync(scssPath, 'utf8');
          const globalData = readJsonFile(globalJsonPath);
          const injectedScssVars = convertJsonToScssVariables(globalData);

          const combinedScss = SASS_THEME_HELPER + '\n' + injectedScssVars + '\n' + scssContent;

          const result = sass.compileString(combinedScss, {
            style: 'expanded',
            sourceMap: false,
            loadPaths: [SASS_DIR],
            url: path.toNamespacedPath(scssPath)
          });

          const dependencies = result.loadedUrls.map(url => fileURLToPath(url));
          const maxMtimeMs = getMaxMtime(dependencies, globalJsonPath);
          const etag = generateETag(result.css);

          cached = { maxMtimeMs, dependencies, css: result.css, etag };
          sassCache.set(scssPath, cached);
        }

        res.setHeader('Cache-Control', 'no-cache');
        res.setHeader('ETag', cached.etag);
        res.type('text/css');

        return res.send(cached.css);
      } catch (err) {
        console.error(`SASS Compilation Error in ${scssPath}:`, err.message);
        return res.status(500).send(`/* SASS Compilation Error:\n${err.message} */`);
      }
    }
  }
  next();
});

app.use((req, res, next) => {
  res.locals.isDev = process.env.NODE_ENV !== 'production';
  next();
});

app.get('/', (req, res) => {
  const globalData = readJsonFile(path.join(DATA_DIR, 'global.json'));
  res.render('index', globalData);
});

server.listen(PORT, () => {
  console.log(`Server running at http://localhost:${PORT}`);
});

```

---

### 2. Client-Side CSS Hot-Swap Script (`views/layouts/main-layout.pug`)

This script handles incoming WebSocket messages. When receiving `{ type: 'reload-css' }`, it loops through `<link rel="stylesheet">` elements, appends a fresh timestamp parameter to their `href`, and triggers an in-place CSS swap.

```pug
doctype html
html(lang="en")
  head
    meta(charset="UTF-8")
    meta(name="viewport", content="width=device-width, initial-scale=1.0")
    title= pageTitle || 'Express App'
    link(rel="stylesheet", href="/main.css")
  body
    block content

    if isDev
      script.
        (function() {
          const protocol = window.location.protocol === 'https:' ? 'wss:' : 'ws:';
          const wsUrl = `${protocol}//${window.location.host}`;
          let socket = new WebSocket(wsUrl);

          socket.onopen = () => console.log('[HotReload] WebSocket connected');

          socket.onmessage = (event) => {
            try {
              const data = JSON.parse(event.data);

              if (data.type === 'reload-css') {
                console.log('[HotReload] Hot-swapping CSS...');
                const links = document.querySelectorAll('link[rel="stylesheet"]');
                
                links.forEach(link => {
                  const url = new URL(link.href, window.location.href);
                  url.searchParams.set('v', Date.now());
                  link.href = url.toString();
                });
              } else if (data.type === 'reload-page') {
                console.log('[LiveReload] Reloading entire page...');
                window.location.reload();
              }
            } catch (err) {
              console.error('[HotReload] Error processing WebSocket message:', err);
            }
          };

          socket.onclose = () => {
            console.log('[HotReload] Disconnected. Attempting reconnect in 2s...');
            setTimeout(() => window.location.reload(), 2000);
          };
        })();

```

---

## Step-by-Step Testing & Verification

1. **Start the server:**
```bash
node server.js

```


2. **Open the application:**
Navigate to `http://localhost:3000` and open DevTools Console (`F12`).
3. **Verify CSS Hot-Swapping:**
* Modify any property inside `styles/main.scss` or an imported partial.
* Save the file.
* **Result:** The browser console logs `[HotReload] Hot-swapping CSS...`, the styles update on screen immediately, and the page **does not reload** (form inputs, scroll position, and state are preserved).


4. **Verify Page Reload on Data Changes:**
* Modify `data/global.json`.
* Save the file.
* **Result:** The browser console logs `[LiveReload] Reloading entire page...`, and the browser performs a full page reload to render the updated HTML template structure.


