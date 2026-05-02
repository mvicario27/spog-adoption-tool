# SPOG Adoption Tool — Prototype

Single-page HTML prototype of the SPOG Adoption Tool. Designed for executive demo and peer recruitment.

## Deploy to GitHub Pages

There are two paths. Pick whichever you're more comfortable with.

### Option A — GitHub web UI (no terminal)

1. Go to [github.com/new](https://github.com/new) and create a new **public** repository named `spog-adoption-tool` (Pages requires public on free tier; if you have a paid plan, private works too).
2. On the new repo's page, click **uploading an existing file**.
3. Drag this entire folder's contents (`index.html`, `README.md`, `.nojekyll`) into the upload area.
4. Commit directly to `main`.
5. Click **Settings → Pages**.
6. Under **Source**, pick **Deploy from a branch** → branch `main` → folder `/ (root)` → Save.
7. Wait ~1 minute. Refresh the Pages screen — your URL will appear at the top: `https://<your-github-username>.github.io/spog-adoption-tool/`

### Option B — terminal (faster if you've used `git` before)

From this folder:

```bash
git init
git add .
git commit -m "SPOG Adoption Tool prototype"
git branch -M main
# Replace YOUR-USERNAME with your GitHub username:
git remote add origin https://github.com/YOUR-USERNAME/spog-adoption-tool.git
git push -u origin main
```

If the repo doesn't exist yet, create it first at github.com/new (public, no README/license/gitignore — empty), then run the commands above.

After pushing, go to repo **Settings → Pages**, set the source to `main` / `/ (root)`, save. URL appears in ~1 minute.

## Updating the prototype

When you (or I) iterate on the HTML, just replace `index.html` and push:

```bash
git add index.html
git commit -m "Update prototype"
git push
```

GitHub Pages re-deploys automatically in ~1 minute. The URL stays the same.

## Notes

- The HTML is fully self-contained — the Anytime Fitness logo is embedded as a base64 data URI, so the file works offline and from any host.
- If you want a custom domain later (e.g., `spog-prototype.purpose.com`), drop a `CNAME` file with the domain name in this folder and configure DNS.
- Don't reformat the HTML by hand — let me edit it. The file is ~200kb but most of that is the inline logo.
