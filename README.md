# Jonathan Choi — Personal Portfolio

Live site: https://jonathanchoii.github.io/jonathanchoi_portfolio/

A single-page static portfolio (HTML + CSS, no build step) hosted on GitHub Pages.

## Structure

```
index.html                      # the whole site (headshot embedded)
assets/Jonathan_Choi_Resume.pdf # resume linked from the site
.nojekyll                       # serve files as-is on GitHub Pages
```

## Run locally

Open `index.html` in any browser, or serve the folder:

```bash
python3 -m http.server 8000
# then visit http://localhost:8000
```

## Deploy

1. Push this folder to a public GitHub repo (this one is `jonathanchoi_portfolio`).
2. In the repo, go to **Settings → Pages** and set the source to the `main` branch, root folder.
3. The site goes live at `https://jonathanchoii.github.io/jonathanchoi_portfolio/` within a minute or two.
