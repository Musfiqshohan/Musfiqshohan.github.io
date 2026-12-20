# musfiqshohan.github.io

Personal academic website of Md Musfiqur Rahman. One static page (`index.html`), no build step. The layout is adapted from the [Minimal Light](https://github.com/yaoyao-liu/minimal-light) theme.

## Put it online (GitHub Pages)

1. On GitHub, create a **public** repository named exactly `Musfiqshohan.github.io`.
2. Upload everything in this folder (`index.html`, `README.md`, `.nojekyll`, `assets/`) and commit to the `main` branch.
3. Go to **Settings > Pages**. Under "Build and deployment", set Source to **Deploy from a branch**, branch **main**, folder **/ (root)**, then save.
4. After a minute or two the site is live at **https://musfiqshohan.github.io**.

Or from a terminal:

```bash
cd musfiqshohan.github.io
git init -b main
git add .
git commit -m "Initial site"
git remote add origin https://github.com/Musfiqshohan/Musfiqshohan.github.io.git
git push -u origin main
```

## Photo

The sidebar photo is `assets/img/avatar.jpg` (square, 400 x 400). Replace that file to change it. If it is missing, the sidebar shows initials.

## Edit content

All content is in `index.html`.

- **About, experience, talks, service, education:** plain HTML near the top of the file.
- **News:** the `NEWS` list in the script at the bottom. Add one line, newest first:

  ```js
  {y:2027, w:"Spring", c:"paper", t:'Paper X accepted at <b>ICML 2027</b>.'},
  ```

  Categories (`c`): `paper`, `talk`, `industry`, `honor`, `milestone`. Filters and counts update automatically. The page shows the latest two years first; older news sits behind "Show older news".

- **Publications:** the `PUBS` list. Each paper sets `theme` (one of `rca`, `dec`, `dcm`, `disc`, `opt`), venue, authors, links and BibTeX fields. To add a topic, add an entry to `THEMES`.
- **Paper figures (optional):** put an image in `assets/img/papers/` and add `img:"assets/img/papers/name.png"` to that paper. It replaces the coloured venue tile.

## Preview locally

```bash
python3 -m http.server 8000
```

Then open http://localhost:8000.
