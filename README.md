# antoinekpb.github.io

Personal academic and policy website of Antoine Kornprobst. It is plain HTML and CSS, with no build step and no Jekyll.

```
index.html     all content (edit this to add papers)
style.css      design (colours and fonts are in :root at the top)
.nojekyll      tells GitHub Pages to serve files as-is
assets/
  cv.pdf       ← add your CV here
  photo.jpg    ← optional square portrait (initials shown if missing)
```

## Publish on GitHub Pages (about 5 minutes)

1. **Create the repository.** On GitHub, click **New repository** and name it exactly
   `antoinekpb.github.io` (your username followed by `.github.io`). Make it **Public**, then click **Create**.
2. **Upload the files.** On the empty repo page, click **uploading an existing file** and drag in
   `index.html`, `style.css`, `README.md` and the `assets` folder. Then click **Commit changes**.
   Note that `.nojekyll` is a hidden file. If your file browser hides it, create it on GitHub instead: **Add file → Create new file**,
   name it `.nojekyll`, leave it empty and commit it.
3. **Turn on Pages.** Go to **Settings → Pages**. Under *Build and deployment*, set Source to **Deploy from a branch**,
   with Branch `main` and folder `/ (root)`, then click **Save**.
4. After a minute or two, the site is live at **https://antoinekpb.github.io**.

### Or with git from the terminal

```bash
cd site            # this folder
git init -b main
git add .
git commit -m "Initial site"
git remote add origin https://github.com/antoinekpb/antoinekpb.github.io.git
git push -u origin main
```
Then do step 3 above.

## Updating

- **Add a paper:** copy an `<article class="item">…</article>` block in `index.html`, edit it and commit.
  The `<details>` abstract and the `.note` line are optional.
- **Update your CV:** replace `assets/cv.pdf`, keeping the same name so the links don't break.
- **Change the accent colour:** edit `--accent` in `style.css`, once for light mode and once for dark mode.
- To preview locally, open `index.html` in a browser, or run `python3 -m http.server` and go to localhost:8000.

## Optional: custom domain

To use a custom domain such as `antoinekornprobst.com`, buy the domain and set these DNS records: four `A` records pointing to
185.199.108.153, 185.199.109.153, 185.199.110.153 and 185.199.111.153, plus a `CNAME` for `www` pointing to `antoinekpb.github.io`.
Then enter the domain in **Settings → Pages → Custom domain** and tick **Enforce HTTPS**.
