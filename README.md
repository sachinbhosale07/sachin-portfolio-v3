# Sachin Bhosale — Portfolio v3

Live portfolio: https://sachinbhosale07.github.io/sachin-portfolio-v3/

An interactive developer portfolio with a personalised talking character, walking and waving, a playful canvas, draggable letters and stickers, five featured projects, 15 professional case studies, skills, experience and contact.

## Local preview

With Node.js 18 or newer, run `node preview.mjs` in this folder, then open http://127.0.0.1:5173/. No dependencies or build step are required.

## Deployment

GitHub Pages serves the `main` branch from the repository root. The `.nojekyll` file keeps this a plain static site. All photos, fonts, illustrations and the résumé are in `assets/` and use relative URLs, so the site works under `/sachin-portfolio-v3/`.

## Editing

- `index.html`: introduction, experience, contact information and metadata.
- `data.json`: 15 professional case studies, 12 capabilities and four early experiments.
- `styles.css` and `app.js`: layout, canvas controls, project deck, filters and case studies.
- `motion.css` and `motion.js`: character, typing bubbles, walking, waving, entrances, scroll reveals, keyboard shortcuts and pause control.
- `assets/`: self-hosted images, fonts, résumé and sharing image.

Case studies have direct links such as `#project/affdigest`. Pause decorative motion from the canvas dock; device reduced-motion preferences are respected. Browser notes stay in that visitor's browser.

The contact form uses the Getform endpoint from the existing portfolios. Actual email delivery should be checked in the Getform account; no test message was sent during development.

## Character artwork

`assets/sachin-mascot-sprite.png` was generated with the built-in image-generation tool using Sachin's existing portrait. The exact prompt is in `MASCOT-PROMPT.txt`.

Content and project statuses were carried over from Sachin's existing public portfolios on 4 December 2026. Visual inspiration: the supplied akshattt.com reference; this implementation uses Sachin's own information and assets.

## Checks

JavaScript syntax and local asset checks passed. The portfolio was checked at phone, tablet and desktop widths, including character interactions, colour controls, dragging, undo/reset, keyboard shortcuts, motion pause/resume, project filters and case-study links.
