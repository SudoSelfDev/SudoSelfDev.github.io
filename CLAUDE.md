# CLAUDE.md

Context for Claude Code working on this repo. Read this first, then `README.md`.

## What this is

Personal portfolio of El Mehdi (GitHub: SudoSelfDev, X: @ElAzgaou), a career changer from customer service working toward a cloud engineering role through the Learn to Cloud roadmap. Live at https://www.sudoself.dev on GitHub Pages, served straight from `main` (no Actions workflow). `CNAME` holds `www.sudoself.dev`; do not change it.

## How the site works

Static site with a small Python generator.

- `build.py` reads `site.toml` and `content/logs/*.md` and writes the HTML.
- **Edit:** `content/logs/*.md` (posts), `site.toml` (links, optional roadmap/projects/résumé), `build.py` (layout and the home page copy: bio, "What I'm learning"), `style.css`, `script.js`.
- **Generated, never edit by hand:** `index.html`, `blogs/` (all of it, including `feed.xml`), `404.html`, `sitemap.xml`, `robots.txt`.
- Build needs a venv because the owner's Ubuntu/Debian Python is externally managed:
  `python3 -m venv .venv && .venv/bin/pip install -r requirements.txt`, then `.venv/bin/python build.py`.
- Always rebuild after any edit (including CSS/JS) and commit the generated files with the change. The build stamps `style.css?v=<hash>` and `script.js?v=<hash>` from file contents; this is what defeats the CDN's 4-hour cache, so a stale build means visitors get old CSS.
- Removing a post: delete its `.md` and rebuild; `prune_logs()` deletes the orphaned `blogs/<slug>/` folder (only if it holds nothing but `index.html`).
- Post front matter: `title`, `date` (YYYY-MM-DD), `summary` required; `log`, `kind`, `subtitle`, `description`, `page_title` optional. Markdown extras: `## Heading {#id}`, fenced code with `bash title="Terminal"`, `> **Note:**` callouts, `(1) ` at paragraph start for numbered steps.
- Optional `site.toml` blocks (`[[roadmap]]`, `[[projects]]`, `resume`) render nothing until filled. `linkedin` is set.

## Design

- Layout modeled on a reference portfolio the owner supplied: centered portrait hero with "I AM / EL MEHDI" set over the hoodie, then About, What I'm learning, (Projects), System logs, Say hello, three-column footer.
- Dark-first with a light theme. Theme is set before paint by an inline script in `<head>` (saved choice in `localStorage['theme']`, else system preference) as `data-theme` on `<html>`; the toggle flips it. All colors are tokens in `:root` / `[data-theme="light"]` / a `prefers-color-scheme` fallback in `style.css`.
- Portrait swaps by theme through the `--portrait` CSS variable: `assets/portrait-dark.webp` (cut out from the owner's black-background photo) and `assets/portrait.webp` (cut out from the white-background photo). The original photos are not in the repo.
- Fonts are self-hosted in `assets/fonts/` (Jost display, Crimson Pro body, JetBrains Mono for labels/code), OFL licenses alongside. No requests to Google Fonts; keep it that way.
- Accent blue `#a2c9ff` dark / `#0060aa` light, carried over from the original site.
- Motion: hero load sequence, `.reveal` fade-up on scroll (IntersectionObserver, home only), pulsing status dot, mobile menu slide, cross-document view transitions between pages. All disabled under `prefers-reduced-motion`. The owner asked whether more animation was wise; the agreed position is that this is enough.
- Mobile (<=640px): burger menu; links hidden only when JS runs (`html.js`), so no-JS visitors still see them.
- `assets/og.png` (1200x630 social card) was rendered once with Playwright from an HTML mockup using the dark portrait and site fonts. Regenerate it the same way if the name, tagline or portrait changes.

## History

1. Original site (dark terminal style, hand-written HTML) archived on branch `archive/v1`. A `v1-archive` tag was planned but tag pushes were blocked from the cloud session; the owner can add it locally.
2. Redesign with photo hero, light/dark themes, restyled logs and guide, 404 page, favicon shrunk.
3. Black-background portrait for dark mode (fixed white fringe).
4. Burger menu on mobile; email line under contact buttons removed.
5. Animations and page transitions.
6. Markdown build, social card, Atom feed, sitemap/robots, JSON-LD, syntax highlighting, reading time, heading anchors, self-hosted fonts, skip link, scroll-spy nav, optional roadmap/projects sections. The Obsidian guide was converted to `content/logs/obsidian-git-sync.md`; its rendered text was verified identical to the original.
7. venv build instructions; stale-page pruning.
8. Owner added LinkedIn (PR #2) and rewrote history to remove Claude co-author trailers.

## Working agreements

- **Guide, don't do.** The owner is learning and wants to make every change themselves. Explain each step (what to edit or run, why, what to expect), let them do it, then help read the result. Only edit files, build, commit or push yourself when explicitly asked. The points below about branches and pushing describe the workflow the owner follows, with your guidance.
- Do not add `Co-Authored-By: Claude` or session trailers to commits; the owner removed them from history.
- For visible design changes, push a branch and let the owner review (they often merge via PR). Small, explicitly requested edits can go straight to `main`.
- Never invent content (projects, roadmap progress, credentials). Ask the owner.
- Keep the README public as is (owner decided). Source files like `build.py`, `site.toml`, `README.md` and this file are reachable on the live site; that was accepted.
- After pushing to `main`, confirm the live site serves the new build (check the `?v=` hash in the live HTML; Pages takes a minute or two).

## Open items

- Fill `[[projects]]` and `[[roadmap]]` in `site.toml` once the owner provides real projects and Learn to Cloud progress; add a résumé PDF under `assets/` and set `resume` if wanted.
- Optional `v1-archive` tag on the archived commit.
- Owner mentioned further modifications to come.
