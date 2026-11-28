---
id: doc-5
title: "Documentation site"
type: guide
---

The site in `docs/` is published by GitHub Pages at https://corentingautier.dev/core-blocks-enhancer/. It is one hand-written page, `docs/index.html`, with `sitemap.xml` and the screenshots in `docs/assets/`. No build.

## Styling

- Built on the shared design system: `https://corentingautier.dev/design-system/ds.css` (tokens, grid, header, type, chips, rows, lists, prose, footer) and `lines.js` (the hero waves, the rule before Install, the `wordpress` sign by the Features title).
- The page's own CSS is the inline `<style>` after `ds.css`: only the hero layout, the block index, the Ko-fi band, the feature rows (screenshot under the title, text on the column 7 axis), the "Automatic" chip, the install step numbers and the note.
- Dark only (`color-scheme: dark`, `theme-color` #111110), system fonts only.
- Layout and rules of the system: see the design system doc in the portfolio repo (`corentin-gautier.github.io`, `backlog/docs/design-system.md`).

## Content

- Each feature is a `.rows` item with an `id` the block index links to; keep the index, the JSON-LD `featureList` and the README in step when adding an option.
