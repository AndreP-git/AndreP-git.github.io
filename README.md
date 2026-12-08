# andrep-git.github.io

Personal website of Andrea Proia. Plain static HTML/CSS/JS, no build step.

## Structure

```
index.html                    the whole site
assets/andrea-proia.webp|jpg  portrait
assets/favicon.png            AP monogram favicon (+ apple-touch-icon.png)
assets/og.png                 social preview image (LinkedIn, Slack, ...)
assets/fig-*.png              paper thumbnails, cropped from the PDFs
assets/Andrea_Proia_CV.pdf    downloadable CV
```

## Deploy to GitHub Pages (free)

1. On GitHub, create a **public** repository named exactly `AndreP-git.github.io`.
2. Upload these files to the repo root (drag and drop in the web UI, or):
   ```bash
   git init && git add . && git commit -m "Initial site"
   git branch -M main
   git remote add origin https://github.com/AndreP-git/AndreP-git.github.io.git
   git push -u origin main
   ```
3. Repo **Settings → Pages → Build and deployment**: Source = *Deploy from a branch*, Branch = `main` / `(root)`. Save.
4. After a minute the site is live at **https://andrep-git.github.io**.

## Updating

- Text: edit `index.html` and push. GitHub redeploys automatically.
- CV: replace `assets/Andrea_Proia_CV.pdf` (keep the same name).
- New paper: copy one `<div class="paper">…</div>` block in Research, add a thumbnail in `assets/`, and add its BibTeX to the `bib` object in the script at the bottom.
- News: add an `<li>` at the top of the News list.
- Update the "Last updated" line in the footer.

## Preview locally

```bash
python3 -m http.server 8000   # then open http://localhost:8000
```
