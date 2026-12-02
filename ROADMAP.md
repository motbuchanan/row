# Right-of-Way Agent: Ohio Pipeline Training · ROADMAP

## State
- Version: v15.2 · Dec 2 (2026)
- Live: https://motbuchanan.github.io/row/ (own repo; the personal site links to it, it is not copied in)
- 71 tracts on 4 alignment sheets (the four decks), the Book (the job, 30 words, 5 drawings), flashcards, review notes

## Shipped in v15.2 (Dec 2 2026): voice pass on Sheets 3 and 4
- Feedback and the closing rule on all 25 tracts of Sheets 3 and 4 rewritten the same way as Sheets 1 and 2, from each tract's own facts, with no new legal claims
- Sheet 3: on 5 tracts (T-302, T-305, T-307, T-311, T-313) one wrong choice now escalates to the wrong person, so the right answer is not the only one that sends it up
- Sheet 3 situation text: missing apostrophes fixed and the recording tract's opening rewritten. Two wrong choices (T-301, T-309) no longer announce a bad motive
- Fixed after a separate copy review: T-313 had come to teach silence in the face of an inducement, which contradicted T-109; several feedback lines that overstated the old text (depth law, stop authority, release) brought back in line

## Shipped in v15.1 (Dec 2 2026): voice pass on Sheets 1 and 2
- Feedback and the closing rule on all 46 tracts of Sheets 1 and 2 rewritten from each tract's own facts: what happens next and who owns it, in place of verdicts and "X, not Y" morals. No legal claims were added
- Sheet 2: on 11 tracts where the right answer is to flag or escalate, one wrong choice now escalates too, to the wrong person or too late, so "the one that says flag it" is no longer a giveaway

## Shipped in v15.0 (Dec 2 2026): rebuilt from a blank page
- Why: the v13 and v14 look was a skin over the old layout and read as machine-made (same stacked boxes on every screen, stock nav icons, a scripted tour)
- The app is now the pipeline route. Home is a land status map: a yellow line through parcels, each parcel a tract holding one decision. Green is cleared, red is open, white is not worked. The four decks are four alignment sheets joined by a match line
- Tap a tract to work it, or be dealt ten at random. A wrong answer leaves the tract open until it is reworked. A finished run is a line list with no score (the old three-axis score could read 100 on a run with five wrong)
- Each tract opens with its own piece of the map. Answer order is shuffled every time (the right answer used to sit in slot B on 54 of 71)
- The phone's back button returns to the Line. A double tap cannot answer the next tract blind. Note drafts are saved as they are typed
- Copy pass: 48 feedback openers that restated the verdict cut; six feedback lines and two tracts (T-104, T-310) corrected after a separate reviewer's pass; every correct answer shortened (it was the longest choice on all 71; now on 28), and about 30 colons that stood in for "because" rewritten
- Three-word nav (Line, Book, About). Practice, Help, the tour, the wizard, dark mode, the install banner and the score chips are gone. Rework replaces missed-card review; reading a sheet in order replaces Study Mode
- Glossary is a searchable dictionary. The job guide is running text
- Progress is stored per tract (store field `cards`); old missed cards carry over as open items. Notes, best scores and the store key are unchanged
- White sheet, ink line, pipeline yellow, survey pink for the current tract. New icons and share image drawn from the map
- Fonts trimmed to four files in use (Barlow 400/500, Barlow Condensed 600/700). The other three woff2 files in the repo are no longer loaded and can be deleted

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

## Open queue
1. Waiting on a working agent's review notes. Fold them in before the app goes on the personal site
2. A working ROW professional or Ohio real estate attorney has not reviewed the content yet. Re-check dower (ORC 2103.02) each year
3. The About text is a draft. The builder rewrites it in his own words
4. All four sheets have had a voice pass on feedback. Situations and rule text were only lightly touched. Use the reviewer's real details to vary them
5. Not verified to primary text: burden wording on the last Sheet 4 tract, valves and test stations, some ANR-31 details
6. Site wiring: tile to the live URL, card copy, three screenshots and one short clip
7. Ideas parked: valuation method and plat reading tracts, lien stack drawing, water crossing permit drawing

## Update rule
Bump together: `<meta name="build">` in index.html, the fallback string beside BUILD in the script, and `const CACHE` in sw.js.
