# Dao Tuan Dung — About Me

Personal profile site of **Dao Tuan Dung (Dzung)**, Senior Software Engineer — Java backend, microservices and real-time data streaming for banking & payments.

**Live:** https://tuandungdao.github.io/

## Structure

```
.
├── index.html                  # Single-page profile
├── assets/
│   ├── css/style.css           # Styles (light/dark, responsive)
│   ├── js/main.js              # Footer year + active nav highlight
│   ├── docs/                   # Downloadable CV (PDF)
│   └── images/
│       ├── favicon.svg
│       └── certificates/       # Certificate images shown on the page
├── .nojekyll                   # Serve files as-is on GitHub Pages
└── README.md
```

Private source material (CV, LinkedIn export, original photos) lives in `_private/` and is git-ignored.

## Run locally

Open `index.html` in a browser, or serve the folder:

```bash
python -m http.server 8000
```

## Deploy

Hosted with GitHub Pages: **Settings → Pages → Deploy from a branch → `main` / root**. Every push to `main` redeploys.
