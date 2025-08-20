---

marp: true
theme: iitm-tds
size: 16:9
paginate: true
math: true
footer: "Page \${page} / \${total} — Product Docs"
--------------------------------------------------

<style>
/* @theme iitm-tds */
@import "https://fonts.googleapis.com/css2?family=Inter:wght@300;400;600;800&display=swap";
:root {
  --bg: #0b1020;
  --fg: #e8f0ff;
  --muted: #9fb3c8;
  --accent: #7c3aed;
}
section {
  font-family: Inter, system-ui, -apple-system, Segoe UI, Roboto, "Helvetica Neue", Arial, "Noto Sans", "Apple Color Emoji", "Segoe UI Emoji";
  color: var(--fg);
  background: radial-gradient(1200px 800px at 80% -10%, rgba(124,58,237,0.25), transparent 60%), var(--bg);
}
section h1, section h2, section h3 { font-weight: 800; letter-spacing: -0.02em; }
section h1 { color: white; }
section a { color: #a78bfa; }
section code { background: rgba(255,255,255,0.06); padding: .15em .35em; border-radius: .35em; }
section pre code { background: transparent; }
section table { width: 100%; border-collapse: collapse; }
section th, section td { border-bottom: 1px solid rgba(255,255,255,0.08); padding: .4rem .5rem; }
section .pill { display:inline-block; padding:.25em .6em; border-radius:999px; background:rgba(124,58,237,.18); color:#e9d5ff; font-weight:600; }

/* Title slide tweak */
section.lead h1 { font-size: 2.6em; }

/* Optional corner page number (kept subtle; main numbering is via footer) */
section::after {
  position: absolute; right: 14px; bottom: 10px; font-size: .7rem; color: var(--muted);
  content: attr(data-marpit-pagination) " / " attr(data-marpit-pagination-total);
}
</style>

<!-- _class: lead -->

# Product Documentation Strategy

**Maintainable · Version-controlled · Multi-format**

Contact: **[24f1002302@ds.study.iitm.ac.in](mailto:24f1002302@ds.study.iitm.ac.in)**

<div class="pill">Marp + Markdown = Docs as Code</div>

---

## Why Marp for Product Docs?

* **Single source**: Write once in Markdown, export to **HTML, PDF, PPTX**.
* **Docs-as-code**: Perfect for Git workflows (branches, PRs, reviews).
* **Theming**: Custom theme with CSS; consistent brand styling.
* **Automation**: CI builds for every commit.

> This deck itself uses a **custom Marp theme**, **page numbers**, and **math**.

---

<!-- A slide with a background image (checked requirement) -->

<!-- _class: lead -->

![bg opacity:0.18](assets/bg-architecture.jpg)

# Architecture Overview

Our documentation build pipeline

* Author in `slides.md`
* CI converts to **HTML/PDF/PPTX**
* Publish to GitHub Pages / docs site

*Tip: Keep images in `assets/` and reference with relative paths to stay VCS-friendly.*

---

## Authoring Conventions

* One topic per slide
* Use headings as slide dividers (`---`)
* Keep code blocks minimal and link to source
* Use **speaker notes** under `---` if presenting live

**Styling via directives**

```md
<!-- _backgroundColor: '#101828' -->
<!-- _color: '#F2F4F7' -->
```

---

## Build & Export (CLI)

```bash
# Install
npm install -D @marp-team/marp-cli

# Export formats
npx marp slides.md            # HTML
npx marp slides.md --pdf      # PDF (wkhtmltopdf/Chromium)
npx marp slides.md --pptx     # PowerPoint

# Watch mode during writing
npx marp -w slides.md
```

> Keep `slides.md` and `assets/` in the repo. Add a simple **GitHub Actions** workflow to export artifacts on every push.

---

## Example GitHub Action

```yaml
name: build-slides
on:
  push:
    branches: [ main ]
jobs:
  export:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with: { node-version: '20' }
      - run: npm i -D @marp-team/marp-cli
      - run: npx marp slides.md --html --pdf --pptx -o dist/
      - uses: actions/upload-artifact@v4
        with:
          name: slides
          path: dist/
```

---

## Algorithmic Complexity (Math demo)

With **KaTeX** enabled via `math: true`, you can write:

* Merge sort average complexity: $T(n) = \Theta(n \log n)$
* Master theorem form: $T(n) = a\,T\!\left(\frac{n}{b}\right) + f(n)$
* If $a=b$ and $f(n)=\Theta(n)$: $T(n) = \Theta(n \log n)$

Use math for performance notes, SLAs, error bounds, etc.

---

## Slide-level Customization

<!-- _backgroundColor: '#0b0f19' -->

<!-- _color: '#e2e8f0' -->

<!-- _padding: 48px -->

* Adjust background and text color with slide directives
* Highlight definitions with `.pill` badges

**Status:** <span class="pill">Beta</span>

---

## Structure of This Repo

```
.
├── slides.md            # This file
├── assets/
│   ├── bg-architecture.jpg
│   └── logos.svg
└── .github/workflows/
    └── build-slides.yml
```

* Add a `README.md` explaining how to build and where artifacts live
* Store exported files under `dist/` (gitignored) if you keep them locally

---

## Credits & License

* Theme: **iitm-tds** (this deck)
* License docs under **CC BY 4.0** or your company’s policy

**Questions?** Email: **[24f1002302@ds.study.iitm.ac.in](mailto:24f1002302@ds.study.iitm.ac.in)**
