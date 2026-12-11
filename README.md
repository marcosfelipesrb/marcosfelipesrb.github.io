# Portfolio

My portfolio site: who I am, four projects with screenshots, and a downloadable CV.

**Live:** https://mch050916.github.io

**Stack:** HTML · CSS (no framework, no build step) · GitHub Pages

![The portfolio home page](docs/screenshot.png)

## What's on it

- **Intro.** Degree, graduation date and location, with links to email, GitHub, LinkedIn and the CV.
- **Projects.** [CloudKitchen Pro](https://github.com/mch050916/cloudkitchen-pro), [NutriTrack](https://github.com/mch050916/NutriTrack), the [DURANT fantasy basketball ranker](https://github.com/mch050916/FantasyBasketballRanking) and the Oracle database projects ([design](https://github.com/mch050916/OracleDatabaseDesign), [SQL and NoSQL](https://github.com/mch050916/DataWrangling_SQLNoSQL)), with screenshots and links to the code.
- **About.** Experience, awards and certifications, plus the languages and tools I work in.
- **CV.** A PDF in `cv/`.

## Run it locally

No build step. Open `index.html` in a browser, or serve the folder:

```bash
python3 -m http.server 8000   # http://localhost:8000
```

Pushing to `main` publishes the site through GitHub Pages.

## Layout

```
index.html    the whole page
tokens.css    colours, type scale, spacing
base.css      reset and element defaults
styles.css    layout and components
img/          project screenshots
cv/           CV (PDF)
```
