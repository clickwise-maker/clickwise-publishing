# Clickwise Publishing

Static publisher homepage for **Clickwise Publishing** (founded by Hariom Chetiwar).

**Live site:** https://clickwise-maker.github.io/clickwise-publishing/

**Privacy policy:** https://clickwise-maker.github.io/clickwise-publishing/privacy.html

This is a free GitHub Pages copy of the publisher homepage, published so platforms such as Google Play Books have a public Publisher Website while `formzalo.com/publishing` is not live. Contact remains [team@formzalo.com](mailto:team@formzalo.com). The site is part of [FormZalo](https://www.formzalo.com).

There is no build step. The pages work without JavaScript. Internal links and asset paths are relative (`css/styles.css`, `privacy.html`, `books/…`), so they resolve on this project Pages URL.

## Folder layout

```
index.html          Homepage
privacy.html        Privacy Policy
css/styles.css      All styles
books.json          Book catalogue
books/              Cover thumbnails (600px-wide .webp + .jpg fallback)
assets/logo.svg     Open-book + check-mark logo
assets/favicon.svg  Favicon (plus PNG sizes and apple-touch-icon)
assets/og.jpg       1200×630 share image
assets/fonts/       Self-hosted Inter and Fraunces (SIL OFL)
```

## Local preview

```bash
python3 -m http.server 4173
```

Then open http://127.0.0.1:4173/
