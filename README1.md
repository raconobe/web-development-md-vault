# Web Development Markdown Vault

Welcome to the vault.

Your folder layout and live screenshots reveal two exact problems causing the messy menu and the duplicate title:

1. **You do NOT need to touch the YAML on every `.md` file to fix the top menu.** The `minima` theme puts any page that has a `title:` in its YAML front matter into the top header bar unless you restrict `header_pages` in `_config.yml`.
2. **Your `old/` folder and `README.md` are still sitting in the published root.** Jekyll treats any non-hidden folder (like `old/`) as part of the site and processes any `.md` files inside it that have YAML front matter—which is why extra titles are leaking into the menu. Also, on the home page (`index.md`), `layout: home` automatically prints the YAML `title:` at the top, so having `# Web Development Markdown Vault` right below it prints the title twice.

Here is how to clean up the menu and home page without rewriting YAML across all your notes.

### Step 1: Exclude `old/` and `README.md` in `_config.yml`

Update `~/Desktop/web-development-md-vault/_config.yml` so Jekyll ignores `old/` and `README.md` and only puts your chosen pages in the top navigation bar:

```yaml
title: Web Development Markdown Vault
description: Notes, guides, and reference material for web development
theme: minima
markdown: kramdown

kramdown:
  input: GFM
  hard_wrap: false

exclude:
  - old
  - README.md

header_pages:
  - index.md
  - frontend/css/index-css.md
```

*Verification:* Run `cat ~/Desktop/web-development-md-vault/_config.yml` and confirm `exclude:` and `header_pages:` are saved cleanly without tabs.

---

### Step 2: Remove the Duplicate Heading in `index.md`

Because `layout: home` already renders `title: Web Development Markdown Vault` from YAML front matter, remove the duplicate `# Web Development Markdown Vault` line from `~/Desktop/web-development-md-vault/index.md` and link directly to your CSS hub page (`frontend/css/index-css.md`):

```markdown
---
layout: home
title: Web Development Markdown Vault
---

Welcome to the vault.

* [CSS Core Styling and Architecture](frontend/css/index-css.html)
```

*Verification:* Run `cat ~/Desktop/web-development-md-vault/index.md` and confirm there is only one `"Web Development Markdown Vault"` heading (from YAML) and a link to `frontend/css/index-css.html`.

---

### Step 3: Commit, Push, and Hard-Refresh

Push both changes to `main` and bypass cached pages in your browser:

```bash
cd ~/Desktop/web-development-md-vault
git add _config.yml index.md
git commit -m "Exclude old folder and README, fix home title and header menu"
git push origin main
```

*Verification:* Wait ~60 seconds for the GitHub Pages build to finish, then open `[https://raconobe.github.io/web-development-md-vault/](https://raconobe.github.io/web-development-md-vault/)` and press `Ctrl + Shift + R` to confirm the duplicate heading is gone and the top menu only shows clean links.

For reference on Jekyll front matter and `minima` navigation behavior, see the [Jekyll Front Matter documentation](https://jekyllrb.com/docs/front-matter/) and [GitHub Pages Jekyll documentation](https://docs.github.com/en/pages/setting-up-a-github-pages-site-with-jekyll).







----



In `frontend/css/02-flexbox-vs-css-grid.md`, code blocks flatten into plain paragraphs when YAML front matter is missing a blank line after the closing `---`, when fenced code blocks (` ```css `) lack blank lines around them or have unclosed/mismatched backticks, or when Liquid/Jekyll tags inside code snippets collide with template parsing.

Follow these steps in Debian terminal inside `~/Desktop/web-development-md-vault`.

### Step 1: Inspect the File Contents and Hidden Characters

Print the full file with line numbers and show non-printing line endings (`\r` or trailing spaces) so you can spot broken front matter or flattened fences:

Bash

```
cd ~/Desktop/web-development-md-vault
nl -ba frontend/css/02-flexbox-vs-css-grid.md
grep -n '```\|---' frontend/css/02-flexbox-vs-css-grid.md
```

*Verification:* Check the output of `nl -ba`: line 1 starts with `---`, the closing `---` is followed by a blank line, and every opening ` ``` ` has a matching closing ` ``` ` on its own line.

### Step 2: Fix YAML Front Matter and Fenced Code Blocks

Write a clean, valid version of `frontend/css/02-flexbox-vs-css-grid.md` with proper YAML front matter (`layout: page` and `title: Flexbox vs. CSS Grid`), blank lines around blocks, and explicit ` ```css ` fences (and use `{% raw %}...{% endraw %}` if a snippet ever contains `{{` or `{%` characters):

Bash

````
cat <<'EOF' > frontend/css/02-flexbox-vs-css-grid.md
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

EOF

````
*Verification:* Run `grep -n '```' frontend/css/02-flexbox-vs-css-grid.md` and confirm there is an even count of ` ``` ` lines (an opening and closing fence for each code block).

### Step 3: Commit, Push, and Check Rendered HTML
Push the corrected file to `main` and refresh the live page:

```bash
git add frontend/css/02-flexbox-vs-css-grid.md
git commit -m "Fix YAML front matter and code fences in 02-flexbox-vs-css-grid.md"
git push origin main
````

*Verification:* Wait ~60 seconds for the GitHub Pages build to finish, open `https://raconobe.github.io/web-development-md-vault/frontend/css/02-flexbox-vs-css-grid.html`, press `Ctrl + Shift + R`, and confirm both CSS blocks render inside `<pre><code>` blocks instead of a single paragraph.