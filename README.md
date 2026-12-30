# Kidoweek

Public site for [kidoweek.com](https://kidoweek.com/), served as a static GitHub Pages site.

This repository holds the landing pages, privacy and terms pages, the private metrics panel, and the exported web app. The Expo app source lives in [ariadnasanchez-eb/kidoweek](https://github.com/ariadnasanchez-eb/kidoweek).

## Local preview

```bash
python3 -m http.server 8080
```

Then open `http://127.0.0.1:8080/`.

## GitHub Pages

The site is meant to be published from the repository root with the custom domain `kidoweek.com`. `CNAME` and `.nojekyll` are included so GitHub Pages can serve the custom domain and the `_expo` asset folder.

## Publishing the app

`app/` is generated. Update it only with `scripts/publicar-web.mjs` from [ariadnasanchez-eb/kidoweek](https://github.com/ariadnasanchez-eb/kidoweek), as described in its `docs/despliegue.md`. Do not delete old hashed files from `app/_expo` or `app/assets` by hand: visitors with a cached page still request them and would get a blank screen. The script removes them after 30 days.
