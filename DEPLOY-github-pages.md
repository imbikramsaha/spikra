# Publishing this folder on GitHub Pages (project site)

This folder is a complete, self-contained static site. All internal links are **relative**,
so it works when served from a subpath like `https://<you>.github.io/<repo>/`.

## Steps
1. Create a new GitHub repo (any name, e.g. `spikra-web`).
2. Upload **the contents of this folder** to the repo root
   (i.e. `index.html` should be at the top level of the repo, not inside another folder).
   - Web UI: open the repo → **Add file → Upload files** → drag everything in here in.
   - Git CLI:
     ```bash
     git init && git add . && git commit -m "Spikra site"
     git branch -M main
     git remote add origin https://github.com/<you>/<repo>.git
     git push -u origin main
     ```
3. Repo → **Settings → Pages** → Source: **Deploy from a branch** →
   Branch: `main`, Folder: `/ (root)` → **Save**.
4. Wait ~1 min. Your site is at `https://<you>.github.io/<repo>/`.

## What's already handled
- `.nojekyll` — tells Pages to serve the folders as-is (no Jekyll processing).
- Relative paths — CSS, JS, favicon, and all page links resolve under the `/<repo>/` subpath.

## Optional follow-ups (not required to go live)
- **Custom domain:** if you later point `spikra.com` at this repo (Settings → Pages →
  Custom domain), add a file named `CNAME` containing `spikra.com`. The canonical/OG tags
  and `sitemap.xml` already use `https://spikra.com/...`, so they'll match automatically.
- `_redirects` is a Netlify file and is **ignored** by GitHub Pages (the old `/services`,
  `/contact` slugs aren't linked anywhere in the site, so nothing breaks).
- `sitemap.xml`, `robots.txt`, and `<link rel="canonical">`/Open Graph tags reference
  `https://spikra.com/`. On a temporary `*.github.io/<repo>/` URL these still load fine;
  update them only if this `*.github.io` URL is meant to be the permanent home.
