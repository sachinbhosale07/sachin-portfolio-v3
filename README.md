# Sachin Bhosale — Portfolio v3

Live portfolio: https://sachinbhosale07.github.io/sachin-portfolio-v3/

An interactive developer portfolio with a talking, walking and waving character, an opening design-board zoom, a fully editable canvas, five project folders and interactive sketches, 15 professional case studies, skills, experience and a playable Bug Blaster arcade.

## Local preview

With Node.js 18 or newer, run `node preview.mjs` in this folder, then open http://127.0.0.1:5173/. No dependencies or build step are required.

## Deployment

GitHub Pages serves the `main` branch from the repository root. The `.nojekyll` file keeps this a plain static site. All photos, fonts, illustrations and the résumé are in `assets/` and use relative URLs, so the site works under `/sachin-portfolio-v3/`.

## Editing

- `index.html`: introduction, experience, contact information and metadata.
- `data.json`: 15 professional case studies, 12 capabilities and four early experiments.
- `styles.css` and `app.js`: base layout, five project folders, archive filters and case studies.
- `canvas.css` and `canvas.js`: eight themes, six stamp designs, private pinned notes, selection, dragging, snapping, keyboard nudging, deletion, undo/redo and local persistence.
- `motion.css` and `motion.js`: character, typing bubbles, walking, sitting, waving, entrances, scroll reveals and pause control.
- `pages.css` and `pages.js`: Home/About/Projects/Work/Playground/Contact views, intro zoom, photo flip, draggable career path, interactive project sketches, two-step contact form and the arcade.
- `assets/`: self-hosted images, fonts, résumé and sharing image.

GitHub Pages friendly routes include `#about`, `#projects`, `#work`, `#playground` and `#contact`. Case studies have direct links such as `#project/affdigest`. Pause decorative motion from the canvas dock; device reduced-motion preferences are respected. Canvas edits and notes stay in that visitor's browser. Tidy resets the canvas; Undo can restore it during the session.

Canvas shortcuts: R remix, T next colour, S stamp, C note, Shift+A tidy, Ctrl/Command+Z undo, Ctrl/Command+Shift+Z redo, arrows nudge, Delete remove, Escape close/deselect, M pause/resume. The help panel lists these. Project sketches use clearly labelled sample data and do not create accounts, bookings or payments. The arcade runs locally and pauses when you leave it.

The contact form uses the Getform endpoint from the existing portfolios. Actual email delivery should be checked in the Getform account; no test message was sent during development.

## Character artwork

`assets/sachin-mascot-sprite.png` was generated with the built-in image-generation tool using Sachin's existing portrait. The exact prompt is in `MASCOT-PROMPT.txt`.

Content and project statuses were carried over from Sachin's existing public portfolios on 4 December 2026. Visual inspiration: the supplied akshattt.com reference; this implementation uses Sachin's own information and assets.

## Checks

JavaScript syntax and local asset checks passed. Browser checks covered 320, 390, 768 and 1440 pixel layouts; all navigation links remain visible and the canvas dock fits. Tested: themes, stamps, note placement and persistence, selection/nudge/delete, undo/redo/tidy, character walking, help, motion pause, archive filter counts and both views, case-study navigation, all five project sketches, photo flip, contact validation/step navigation, and arcade start/control/pause/restart. The contact form was not submitted during testing.
