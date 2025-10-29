# ARX — Single-page static site

This repository contains a single-page static site for ARX Construction. The canonical editable source is `ARX.txt`. For publishing, an `index.html` copy is provided.

Quick notes
- Source: `ARX.txt` (editable). Published artifact: `index.html`.
- No build tool is required — the page uses CDN-hosted Tailwind, Font Awesome, and Google Fonts.

Preview locally
1. Open `index.html` in your browser, or from VS Code use the Live Server extension to preview.

Rename workflow (optional)
If you prefer to convert the source and remove `ARX.txt`:

```powershell
# copy ARX.txt to index.html (idempotent)
Copy-Item -Path .\ARX.txt -Destination .\index.html -Force
# commit
git add index.html
git commit -m "chore: add index.html for publishing"
git push
```

Deployment options

- Netlify (recommended for quick static deploy):
  1. Create a Netlify site and connect this repository, or drag-and-drop the `index.html` file in the Netlify UI.
  2. Set custom domain `arxprojects.co.za` in the Site settings → Domain management.
  3. Follow Netlify DNS/CNAME suggestions — Netlify will provision HTTPS automatically.

- GitHub Pages:
  1. Add `index.html` to the repo root and commit.
  2. Add a `CNAME` file containing `arxprojects.co.za` to the repository root and commit it.
  3. In repository Settings → Pages, select the `main` branch and `/ (root)` folder.
  4. DNS records (example):
     - For apex domain (arxprojects.co.za): add A records pointing to GitHub Pages IPs (185.199.108.153, 185.199.109.153, 185.199.110.153, 185.199.111.153).
     - For www: add a CNAME record pointing to `<username>.github.io`.

- Vercel:
  1. Import the repository into Vercel and deploy.
  2. Add `arxprojects.co.za` as a domain in Vercel dashboard and follow DNS verification.

Minimal verification checklist
- Page renders as expected locally (open `index.html`).
- Commit includes `index.html` and (optionally) `CNAME` for GitHub Pages.
- Domain is added in chosen host dashboard and DNS records updated.

If you want, I can:
- Add a small deploy `Makefile` or GitHub Action to automatically publish to GitHub Pages or Netlify on push.
- Wire a simple form backend (Formspree / Netlify Forms) for the contact form.