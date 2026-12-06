# MR — Majibur Rahaman Pharmacy Portfolio

A responsive, dark cinematic portfolio for a B.Pharm student exploring pharmaceutical science, QA/QC, programming, and responsible healthcare technology. The visual system uses a purple MR monogram, a scientific Rx hero, molecular atmosphere, and a career-development roadmap.

## Run locally

This is a static website; no package installation or build step is required. Keep the folder structure intact and open `index.html` in a modern browser. For a more realistic local preview, run `python -m http.server 8000` from this folder and visit `http://localhost:8000`.

## Project files

- `index.html` — portfolio content, navigation, sections, dialogs, and interactions.
- `styles.css` — responsive design system, purple brand palette, orbital Rx hero, cards, animations, and reduced-motion support.
- `script.js` — mobile navigation, scroll progress, lightweight molecular canvas, reveal effects, skill explorer, project dialog, and browser-local content editor.
- `assets/mr-logo.svg` — transparent scalable MR header/footer logo.
- `assets/favicon.svg` — compact MR favicon.
- `assets/mr-logo-3d.png` — generated 3D purple MR artwork for use in branding/hero artwork.
- `assets/science-backdrop.svg` — local scientific backdrop artwork.
- `assets/profile-formal.jpg` — existing supplied photo used only in the About/profile card, never in the hero.

## Interactions

- Responsive navigation and section anchors.
- Animated molecular canvas and orbital Rx hero.
- Skill category explorer and project detail dialog.
- Expandable career-story stages.
- Browser-local content editor with JSON export/import support. Edits are stored only in the current browser; they do not publish to a hosting provider.
- Reduced-motion preference support and keyboard focus styles.

## Editing content

Edit text in `index.html`, then update `styles.css` for visual changes. The editor is useful for local content experiments and backups, but saved changes are browser-specific. Replace the files in `assets/` only with assets you own or have permission to use.

## Honest project notes

Project examples labelled planned, concept, or in progress should retain those labels until the work is genuinely completed. Learning indicators are illustrative and not verified proficiency scores. Do not add certificates, laboratory results, work experience, or achievements unless verified.

## QA status

Static source checks are run before packaging, including JavaScript syntax, HTML parsing, unique IDs, internal section links, and local asset references. A Chromium screenshot/browser check is attempted where the local environment supports it. The report accompanying the ZIP states which checks passed and which visual/interactivity checks could not be verified.
