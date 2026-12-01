# Right-of-Way Agent: Field Training · ROADMAP

## State
- Version: v12.0 · Dec 1 (2026)
- Live: https://motbuchanan.github.io/row/ (own repo; the personal site links to it, it is not copied in)
- 59 scenarios, 3 decks, Role Guide, 20-term glossary, practice modes, Concepts gallery with 5 diagrams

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
1. Look pass: bring the styling in line with the site, committed look from the subject
2. Reframe the six interview-prep passages for a general visitor
3. A working ROW professional or Ohio real estate attorney has not reviewed the content yet. Re-check dower (ORC 2103.02) each year: repeal bills passed the Ohio House in 2018 and 2019 and died in the Senate
4. About card (what it is, how it works, why, what was learned)
5. Site wiring: Learn folder tile to the live URL, card copy, three screenshots and one short clip
6. Content gaps found against IRWA Course 100/200/800 series and the OSU Extension pipeline fact sheets: what the easement's own clauses mean (width, depth of cover, number of lines, abandonment, restoration); farmland construction (topsoil, drain tile, depth); an oil and gas lease that already grants or blocks pipeline rights; how offers are valued; reading a plat or alignment sheet; the Ohio appropriation steps in order
7. Ideas parked: readiness summary across decks, glossary search, lien stack diagram, water crossing permit diagram, negotiation ladder diagram

## Update rule
Bump together: `<meta name="build">` in index.html, the fallback string beside BUILD in the script, and `const CACHE` in sw.js.
