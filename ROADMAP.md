# Right-of-Way Agent: Field Training · ROADMAP

## State
- Version: v14.1 · Dec 2 (2026)
- Live: https://motbuchanan.github.io/row/ (own repo; the personal site links to it, it is not copied in)
- 71 scenarios, 4 decks, Role Guide, 30-term glossary, practice modes, Concepts gallery with 5 diagrams

## Shipped in v14.1 (Dec 2 2026)
- The review link (?review) now plays the first-run tour before landing on About & Sources, so a reviewer sees what a new user is told first. Replay the tour button added to the review section

## Shipped in v14.0 (Dec 2 2026): ready for a working agent's review
- About & Sources screen: who it is for, how it was made, what it is not, every code section and source it relies on with the date checked
- Review notes: a Note button on every card (off until turned on), five quick tags, a free line, an overall box, and Send, Copy or Email of all notes as plain text. Nothing leaves the device until sent
- Where you stand: best score per deck across all four, and what to run next, on the Practice screen
- Glossary and flashcards cover Deck 04 (temporary workspace, depth of cover, appurtenances, rod, drain tile, double ditching, notice of intent, good faith offer) and now match at 30 terms; flashcards had been missing two older glossary terms
- Copy reframed from one person's interview prep to anyone learning the job
- New app icons and a share image in the field-book look; description and share tags in the page head
- Tappable rows are reachable and pressable from a keyboard
- README rewritten with step-by-step instructions for a reviewer; the link ending in ?review opens straight onto About & Sources with review notes on
- After a separate reviewer's pass: note sheet stays above the phone keyboard, a note typed and cancelled is kept as a draft, long notes sent by email are copied instead of cut off, a warning shows when the browser is not saving, maskable icon redrawn inside the safe zone

## Shipped in v13.1 (Dec 1 2026)
- All five concept diagrams redrawn as flat ink line drawings on the ledger paper: hatched earth, dimension lines, deed sheets with folded corners, a tract map with signed and open parcels, signature lines. No filters, gradients or looping motion. Smallest lettering raised from 8 to 10 units
- Easement section now shows depth of cover and the 50 ft and 25 ft widths used in Deck 04

## Shipped in v13.0 (Dec 1 2026): look and juice pass
- Look taken from the subject: surveyor's field book. Eye-ease green ledger ground with blue rules and a red margin line; pipeline-marker yellow (the utility color code for gas and oil) as the one fill accent; blueline ink borders
- Cover carries a drawing title block (project, state, sheets, rev). Decks are tract cards with a colored deck tab
- Progress is stationing along a dashed centerline with a yellow marker post (STA 3+00)
- Verdict is a recorder's stamp that lands on the page (green ink Right Call, red ink Not Quite, with station and card id)
- Choices are lettered ledger rows with a designed press state; no glows, soft shadows, gradients or blanket fade-ups remain
- Field book (light) is now the default; After Dark keeps the same structure on asphalt gray. The theme switch now reads the current theme
- The look lives in one style block marked "v13 LOOK" at the end of the stylesheet, on top of the older rules

## Shipped in v12.1 (Dec 1 2026)
- Deck 04, Easement & Land: 12 cards on the easement's own clauses (width and temporary workspace, depth of cover, number of lines, appurtenances, abandonment), oil and gas leases, farmland construction (drain tile, topsoil, wet-weather restoration), how an offer is built, and the Ohio taking steps in order. Sources: OSU Extension ANR-29, ANR-31, ANR-33; ORC 163.04, 163.041, 163.051, 163.09, 163.21
- Bottom nav carries four decks

## Shipped in v12.0 (Dec 1 2026)
- Concepts gallery screen (home tile + Help link) with all five diagrams: Easement Cross-Section, Split Estate, Chain of Title, Who Must Sign (Ohio), One Route Many Owners
- The three newer diagrams also appear on their matching scenarios (t1, t4, w1, n3, r1)
- Six of the longest feedback blocks tightened
- Version badge: real date, tap to check for a newer build and install it; quiet check on open
- Service worker: only clears its own old caches (it used to clear every cache on the shared github.io address), never answers a version check from the offline copy
- Fonts ship with the app (Barlow, Barlow Condensed, SIL OFL 1.1); no outside font server, so the "nothing is transmitted" line is true
- Home screen: version badge and theme switch no longer sit under the bottom nav
- All em dashes removed from visible text and the install name
- Content audit, Dec 1 2026, against the published Ohio Revised Code: recording statute corrected to 2933.52(B)(4); the dower card rewritten so the facts match the rule; survey entry on notice (163.03) added where the app had called all entry trespass; divorce and survivorship corrected (5302.20); Virginia Military District wording corrected; the tribal land card moved out of Ohio (Ohio has no federally recognized tribes or trust land); online records and foreclosure timing claims softened; notice of intent and good faith offer (163.04) added

## Locked decisions
- Ohio edition: dower (ORC 2103.02), survivorship deeds (ORC 5302.17), TOD affidavits (ORC 5302.22), recording consent (ORC 2933.52(B)(4)), survey entry on notice (ORC 163.03), notice of intent and good faith offer (ORC 163.04), divorce and survivorship (ORC 5302.20), appropriation (ORC Chapter 163), ORC 1723.01
- Condemnation authority is described as project-specific, never universal
- Offline, no accounts, no tracking, scores stay on the device
- Not added on purpose: logins, multiplayer, streaks, generated scenarios

## Open queue (pass for the personal site)
1. Look follow-ups: older style rules under the v13 block can be pruned; Role Guide, Glossary and Help are still stacked boxes
2. Waiting on a working agent's review notes. Fold them in before the app goes on the personal site
3. A working ROW professional or Ohio real estate attorney has not reviewed the content yet. Re-check dower (ORC 2103.02) each year: repeal bills passed the Ohio House in 2018 and 2019 and died in the Senate
4. Known weakness to fix in a content pass: on most cards the correct answer is the longest choice
5. Site wiring: Learn folder tile to the live URL, card copy, three screenshots and one short clip
6. Closed by Deck 04 except valuation method and plat reading. Original list: content gaps found against IRWA Course 100/200/800 series and the OSU Extension pipeline fact sheets: what the easement's own clauses mean (width, depth of cover, number of lines, abandonment, restoration); farmland construction (topsoil, drain tile, depth); an oil and gas lease that already grants or blocks pipeline rights; how offers are valued; reading a plat or alignment sheet; the Ohio appropriation steps in order
7. Ideas parked: readiness summary across decks, glossary search, lien stack diagram, water crossing permit diagram, negotiation ladder diagram

## Update rule
Bump together: `<meta name="build">` in index.html, the fallback string beside BUILD in the script, and `const CACHE` in sw.js.
