# Right-of-Way Agent: Ohio Pipeline Training

A free trainer for the right-of-way agent job on Ohio pipeline projects. The app is a pipeline route: 71 tracts on four alignment sheets, one decision at each. It also has a 30-word glossary and five drawings.

Open it here: https://motbuchanan.github.io/row/

## If you do this work for a living

Your read is what this needs most. The scenarios were written with AI help and checked against the Ohio Revised Code and Ohio State University Extension fact sheets. No working agent has reviewed them yet.

1. Open this link on your phone: https://motbuchanan.github.io/row/?review
   It opens the same first screen a new user sees, with review notes already on.
2. Tap any tract on the map. With review notes on, a tract opens for reading: the answer is marked when you tap a choice, nothing is scored, and Next tract walks the sheet in order.
3. Where the answer is wrong, the law is off, or it is not how the work gets done, tap Note at the top and say why in a line.
4. At the end of a sheet, the Next button starts the following sheet. There are four.
5. Tap Line at the top left, then About at the bottom, then Send notes. Text or email them to whoever sent you the link.

Nothing you type leaves your phone until you send it.

## What it is not

This is a training aid. It is not legal advice, it does not replace an employer's training or a project attorney, and it has no tie to any pipeline company, IRWA or Ohio State University.

## For the builder

Current version, what shipped and what is queued: see ROADMAP.md. All files sit together in the repo root. Every change bumps the build line in index.html (`<meta name="build">`), the fallback string beside BUILD in the script, and `const CACHE` in sw.js. Fonts are Barlow and Barlow Condensed under the SIL Open Font License (OFL.txt).
