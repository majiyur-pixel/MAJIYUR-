# QA report

## Checks completed

- JavaScript syntax: passed with `node --check`.
- HTML parsing: passed with BeautifulSoup.
- Duplicate HTML IDs: none found.
- Internal section links: all checked targets exist.
- Local image, script, stylesheet, favicon and CSS `url(...)` references: all checked paths exist.
- Hero identity check: the hero contains the Rx mark and no image/portrait; the literal portrait alt text is not in the hero.
- Required sections: Home, About, Journey, Interests, QA/QC Path, Career Story, Projects, Skills, Goals, Roadmap and Contact are present.
- ZIP archive: verified after packaging.

## Not verified in this environment

A Chromium browser test was attempted, but the environment blocked navigation to both localhost and local-file URLs (`ERR_BLOCKED_BY_ADMINISTRATOR`). Therefore, an actual rendered screenshot, viewport overflow check, and live interaction/browser-console test could not be completed here. Please open the extracted project locally and check desktop and mobile behavior before publishing.

## Important notes

- The header and favicon use a hand-authored SVG MR monogram; the separate generated 3D MR artwork is included as an asset.
- The Rx hero symbol is rendered as styled text with animated scientific orbital elements, not a separate original raster logo asset.
- The portrait is kept only in the About/profile card, not in the hero.
- The portfolio editor stores changes in the current browser; it does not publish content to a hosting service.
