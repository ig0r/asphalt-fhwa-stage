# asphalt-fhwa-stage

Staging build of the **FHWA asphalt pavement guides** wiki: concept pages synthesized from 35 FHWA
guides and manuals. Built with llm-wiki-ui (run `guides_manulas_fhwa`).

Live: https://ig0r.github.io/asphalt-fhwa-stage/

| What | Where |
|---|---|
| Concept hierarchy (107 concept pages under "FHWA Asphalt Pavement Guides") | `index.html` |
| Formula cards (rendered formula, symbols, source check) | on 7 pages |
| Calculators for those formulas | `_apps/` (6) |
| Sources | 35 FHWA guides and manuals, listed in each page's References with a link to the online PDF |
| Sources lines | Under each paragraph: the guide pages it draws on, linking to the PDF at that page (104 of 107 pages) |

## How this repo is produced

Generated; do not hand-edit the HTML. It is a copy of step 13 (html) of the llm-wiki-ui run
`guides_manulas_fhwa`, `22-concept-hierarchy-reorg-visual-tabular-fig-ada-formulas-feedback-html`, without the
`.complete` marker. `.nojekyll` keeps GitHub Pages from dropping `_apps/`. Step 13 ran with the caption
source FHWA / https://highways.dot.gov / "asphalt pavement guides" and the top page title
"FHWA Asphalt Pavement Guides" (llm-wiki-tools issue #249), with source links under paragraphs on and the
document URLs from the collection's `guides_manuals.csv` (step 1.1's links CSV).

## Changes on 2026-12-22

- Six pages were rewritten to improved outlines, using only the 35 guides: Pavement Friction Data Collection, LTPP
  Relational Database and SQL, Nondestructive Structural Evaluation, SMA Mix Design and Performance, PCMS Visibility and
  Phase Management, and Fault Measurement Techniques.
- Repeated statements were removed on 98 pages. Each rule or value now stands mainly in one section, and other sections
  link to it.

The previous version is commit `1c19d96`.

## Sources

The guide extractions behind these pages are **not republished here**; the pages carry figures and
tables from the guides where they apply.

Draft status: nothing here substitutes for the FHWA guides themselves.
