# Personal site — agent guide

Canonical, always-on instructions for **Cursor**, **OpenCode**, and **Claude Code**. Keep this file short; do not add skills or a large rule tree unless asked.

Live site: [https://www.arshadnejad.com/](https://www.arshadnejad.com/)  
Repo: GitHub Pages (`AmirArshad/amirarshad.github.io`). Custom domain via `CNAME` → `www.arshadnejad.com`.

## How each tool loads this file

| Tool | Always-on |
|------|-----------|
| Cursor | this file |
| Claude Code | root `CLAUDE.md` (imports this file via `@AGENTS.md`) |
| OpenCode | this file (add to `instructions` if you introduce `opencode.json`) |

Root `CLAUDE.md` is `.cursorignore`d so Cursor does not double-load this file.

## What this is

A **static, single-page** personal landing page. No framework, no bundler, no package.json, no CI.

| File | Role |
|------|------|
| `index.html` | Entire page: markup, CSS, and JS (D3 background animation + About toggle) |
| `favicon.png` | Favicon |
| `og-image.png` | 1200×630 Open Graph / social share image |
| `CNAME` | GitHub Pages custom domain (`www.arshadnejad.com`) |
| `robots.txt` | Crawl allow-list for search bots |
| `llms.txt` | Canonical short bio for AI crawlers / tools |

Deploy = push to `master`. GitHub Pages serves the root as-is.

## Local preview

No install. From the repo root:

```bash
python3 -m http.server 8000
# open http://localhost:8000
```

Or open `index.html` directly in a browser (D3 loads from CDN either way).

## Content & design invariants

- Keep it a **lightweight personal card**: name, role, social links, short About — not a blog, portfolio grid, or multi-page site unless explicitly requested.
- Stay **vanilla HTML/CSS/JS**. Do not introduce React, Next, Tailwind, Vite, or npm unless asked.
- CSS and script live **inline in `index.html`** today; prefer that over splitting unless the file becomes hard to edit.
- Background animation: D3 v7 from CDN — mouse trail on desktop, touch ripples on mobile (`max-width: 768px`). Preserve both paths when touching animation code.
- Glass-card UI on a purple/blue gradient; keep accessibility attributes on links and the About toggle (`aria-expanded`, `aria-controls`, labels).
- Bio / title / social URLs in the page are source of truth for what’s shown publicly — update OG/Twitter meta tags if the headline or description changes.
- Prefer `https://www.arshadnejad.com/` in public-facing URLs; the GitHub Pages host (`amirarshad.github.io`) still works via redirect/CNAME.

## Working defaults

- Prefer small, focused edits to `index.html` over refactors or new tooling.
- Do not add `.agents/skills`, heavy `.cursor/rules`, or docs trees unless asked — this repo should stay tiny.
- Ask before changing personal bio, job title, or social links if the request is ambiguous.
- After visual changes, sanity-check desktop and mobile widths (especially ≤768px and ≤480px).
