# Leftwise website

The public site for [Leftwise](https://cankcl2.github.io/leftwise-site/), a private bill reminder for iPhone and Android.

- `index.html`: the landing page
- `privacy.html`: privacy policy (the link for App Store Connect and Google Play Console)
- `support.html`: FAQ and contact (the support URL for both stores)
- `styles.css`: one stylesheet, the app's own colours, light and dark
- `img/`: icon, favicons, screenshots (webp) and the link preview image `og.png`
- `fonts/`: Inter, under the SIL Open Font License (`fonts/OFL.txt`)

Plain HTML and CSS: no build step. GitHub Pages serves it from the `main` branch root; `.nojekyll` turns off Jekyll processing.

To preview locally:

```bash
python -m http.server 8000
```

Questions about the app go to [Issues](https://github.com/cankcl2/leftwise-site/issues).

The text, screenshots and Leftwise name and logo are © 2026 Leftwise, all rights reserved. Inter is © The Inter Project Authors, licensed under the OFL.
