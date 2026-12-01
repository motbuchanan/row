# Right-of-Way Agent: Field Training

Installable training app. 59 scenarios across 3 decks, five concept diagrams, Ohio law and practice.

Live: https://motbuchanan.github.io/row/

Current version, what shipped and what is queued: see ROADMAP.md.

## Files (all sit together in the repo root)

index.html, sw.js, manifest.json, the five icon PNGs, seven Barlow font files (.woff2), OFL.txt (the font license).

## Updating

Every change bumps three things together: the build line in index.html (`<meta name="build">`), the fallback string beside it in the script, and `const CACHE` in sw.js. Tap the version badge on the home screen to check for a newer build and install it.

## Installing

- Android / Chrome: menu, then Install app
- iPhone / iPad: Safari, Share, Add to Home Screen
- Desktop Chrome / Edge: install icon in the address bar

Install and offline use only work from the https link, not from a downloaded file.
