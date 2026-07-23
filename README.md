# Right-of-Way Agent — Field Training (PWA v9.0)

Installable training app. 59 scenarios across 3 decks, Ohio-specific law and practice.

## Deploy to GitHub Pages

Upload **all 8 files** to a repo folder (they must sit together in the same directory):

```
index.html
manifest.json
sw.js
icon-192.png
icon-512.png
icon-maskable-512.png
apple-touch-icon.png
favicon.png
```

Live URL: **https://motbuchanan.github.io/row/**

Enable it under Settings -> Pages -> Source: `main` branch, `/ (root)`.

Install only works over **https** (the Pages URL), never from a downloaded file.

## Installing

- **Android / Chrome** — install banner appears on the home screen, or menu → Install app
- **iPhone / iPad** — must use Safari: Share → Add to Home Screen (iOS never shows an auto prompt)
- **Desktop Chrome / Edge** — install icon in the address bar

## Updating

On every change, bump **both**:

1. The version badge in `index.html` (search `v9.0 · May 26`)
2. `const CACHE` in `sw.js`

If the cache key does not change, installed devices keep serving the old build.

## Home screen shortcuts

Long-press the installed icon for jump-links to each deck and to flashcards.
These use `?deck=intro|adv|deck3` and `?mode=flash` query params.
