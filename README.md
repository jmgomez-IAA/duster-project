# duster-project

Static one-page site for the IAA-CSIC participation in DUSTER (Dust Study, Transport, and Electrostatic Removal for Exploration Missions), EU Horizon grant agreement No 101082466.

- `index.html` + `assets/` — plain HTML and CSS: no JavaScript, no external fonts, no build step.
- Sections: Mission · Science · Engineering · Video · Timeline · People · Publications · footer with affiliation, partner/funder logos and acknowledgements.
- Palette taken from the DUSTER logo: navy `#162951`, blue `#2a5ea0`, Earth blue `#2a8abb`, lunar greys `#e0e2e1` / `#d3d2d0`.
- Thales Alenia Space is listed as a partner but its logo is intentionally not shown.
- All images are served from `assets/` (no external requests until a visitor follows a link). Photos credited to IAA-CSIC, ONERA and NASA; ONERA test photos resized and stripped of metadata.

## Deploy

Published with GitHub Pages from `main` (root): https://jmgomez-iaa.github.io/duster-project/

Every push to `main` republishes the site within a minute or two. `.nojekyll` makes Pages serve the files as they are.

## Preview locally

Open `index.html` in a browser.
