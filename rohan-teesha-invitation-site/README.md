# Rohan & Teesha – Wedding Invitation

Single-page animated invitation, hosted with GitHub Pages.

- `site/index.html` – the invitation (the only file that gets published; the Ganesh image and song are embedded in it)
- `source-assets/` – original Ganesh image and compressed song, kept for future edits (not published)
- `.github/workflows/pages.yml` – deploys `site/` to GitHub Pages on every push to `main`

## One-time setup
1. Push this folder to a new **public** GitHub repository (branch `main`).
2. In the repository go to **Settings → Pages**, and under **Build and deployment** set **Source** to **GitHub Actions**.
3. Open the **Actions** tab, wait for "Deploy invitation to GitHub Pages" to turn green, then open the site link shown in the run.

To change something, edit `site/index.html`, commit and push to `main`; the site updates automatically.
