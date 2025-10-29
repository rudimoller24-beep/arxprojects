## Purpose

These instructions help AI coding agents (Copilot/assistant) become productive editing this repository. The project currently is a single static HTML page stored in `ARX.txt` that serves as the site source.

## Big picture (what this repo is)
- Single-page static site (HTML/CSS) inside `ARX.txt`.
- Styling is provided via CDN: Tailwind (script), Google Fonts, and Font Awesome. No build step or bundler present.
- Content is organized into semantic sections by id: `#home`, `#services`, `#projects`, `#about`, `#contact`.

## Where to make changes
- Edit `ARX.txt` to change markup, content, or classes.
- Common edits:
  - Add a service: duplicate a `.service-card` block inside the `#services` section.
  - Add a project tile: duplicate a `.relative.group` project card inside `#projects`.
  - Change hero image: update the `background` URL inside `.hero` style or replace the inline image URL.

## Patterns & conventions to preserve
- Uses Tailwind utility classes (e.g., `container mx-auto px-6`, `grid grid-cols-1 md:grid-cols-2`). Keep responsive utility classes consistent.
- Visual accents use the `.section-title` pseudo-element and `.btn-primary` custom classes defined in the page `<style>` — preserve these class names when adding sections.
- Mobile menu: markup includes `.mobile-menu-button` and `.mobile-menu` but there is no bundled JS file; if you add interactivity, keep it unobtrusive and add a small script near the end of the file.

## Testing & previewing
- No build step. To preview locally, open `ARX.txt` in a browser (rename to `.html` if your editor or preview requires it), or use a static file preview / Live Server in your editor.
- Because external assets are loaded from CDNs/Unsplash, offline testing may show missing images — keep that in mind.

## Integration points & external dependencies
- Tailwind: loaded via CDN script tag at top of file (no postcss or config files).
- Images: hosted on Unsplash; Font icons from Font Awesome CDN; fonts from Google Fonts.
- Contact form is static HTML only (no backend). If implementing form handling, add a README describing the chosen integration (Netlify Forms / Formspree / custom backend).

## Examples drawn from the codebase
- Service card (add more by copying):
  - `div` with classes: `service-card bg-white p-8 rounded-lg shadow-md transition duration-300`
- Section title styling lives in the page `<style>` and is applied with class `section-title`.

## Commit & branch hints
- Small focused commits are preferred. Use branch names like `feature/hero-text`, `fix/mobile-menu`, `content/add-service-card`.

## When merging or expanding this repo
- If you introduce a build tool (npm, Tailwind CLI), add a short README with build and test commands and update this instruction file with the exact commands.

If anything here is unclear or you'd like more detail (for example: suggested form-handling integrations, a small build setup, or adding unit/visual tests), tell me which area to expand and I'll update this file.

## Deployment & domain

- The site is intended to be served from the root domain: `arxprojects.co.za`.
- Quick path to publish:
  1. Rename `ARX.txt` to `index.html` in the repo (or add a copy `index.html`) and commit.
  2. Push the repo to a remote (GitHub/GitLab) and pick a host: Netlify, GitHub Pages, Vercel, or simple static hosting.

- DNS / domain notes (concrete):
  - Netlify: connect the repo or drag-and-drop the `index.html` site; set the custom domain `arxprojects.co.za` in the Netlify dashboard and follow Netlify's DNS/CAA instructions (Netlify will provision HTTPS automatically).
  - GitHub Pages: add a `CNAME` file containing `arxprojects.co.za` to the repo root (or set in repository settings). For apex domain, add A records pointing to GitHub Pages IPs; for `www` use a CNAME to `<username>.github.io`.
  - Vercel: connect the repo and add the domain in the Vercel dashboard; follow the DNS verification steps and enable Automatic HTTPS.

- Minimal verification checklist:
  - Page renders as expected when opened locally (rename to `index.html` and open in browser or use Live Server).
  - Commit includes `index.html` and any changed asset URLs.
  - Domain added to host dashboard and DNS records updated (allow propagation up to 24 hours).
  - HTTPS enabled (hosts typically auto-provision Let's Encrypt).

- Optional: keep `ARX.txt` as the editable source (developer convenience) and add `index.html` as the published artifact; document this pattern in a short README if you want to preserve both.
