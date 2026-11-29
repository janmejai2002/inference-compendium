# Editorial theme exploration — preview 01

This branch is an isolated visual study for INFERENCE. It does not alter the live web reader, print stylesheet, PDF generation, GitHub Pages workflow, content, sources, authoring process, or current release.

## Direction

Use the Janmejai/wAIbi-sabi homepage as the visual reference:
- warm paper `#F6F4EF`, paper-2 `#EFEBE3`, stone `#E8E3D9`
- ink `#1A2639`, fine border `#DCD4C7`
- muted earth accents: mizu, hanko, moss, ochre, plum, indigo
- charcoal dark theme `#15181D` with warm light ink
- restrained cards, hairline borders, readable editorial typography

Keep INFERENCE's information architecture and learning affordances:
- placement-track colour labels remain distinct and always text-labelled
- chapter margin notes, skim/highlight layer and print-first layouts remain
- PDF remains true A4 print composition, not a web screenshot

## Preview

Open `design/preview.html` in a browser. It imports the current INFERENCE token and web styles, then applies the isolated overrides in `design/janmejai-theme-preview.css`. The preview includes light/dark toggle, track chips, three cards and a representative chapter spread.

## Review before adoption

1. Check light and dark on desktop and mobile.
2. Compare contrast and colour distinction for all eight tracks.
3. Check the real chapter components, figures, tables, equations and margin notes.
4. Generate the PDF and inspect page breaks, running heads, footnotes, QR codes and black-and-white proof.
5. Only after approval, port selected tokens to production CSS and separately validate print.

## Non-goals / safeguards

- No changes to `design/tokens.css`, `design/web.css`, `design/print.css`, `scripts/`, `content/`, `book.yml`, existing editions or deployment workflow.
- No GitHub Pages deployment from this branch.
- No commercial or licensing changes.
- No merging without owner review.
