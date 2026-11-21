---
id: doc-2
title: "Features"
type: specification
---

Nothing changes on a block until its option is on, except tables and YouTube embeds (automatic).

## Options per block

| Block | Panel | Option | Output |
| --- | --- | --- | --- |
| Image, Media & Text | SEO & Performance | Use for ranking | `aria-hidden="true"` on the `<img>`: alt text written for search engines, not read aloud |
| Image | SEO & Performance | Lazy load | `loading="lazy"` (replaces any existing value), `fetchpriority` removed |
| Button, Paragraph | SEO Options | Obfuscate | Every `href` replaced by a base64 `encoded-url` on `<a is="obf-link">` |
| Button | Button icon | Icon, placement, size, colour | See below |
| Button | Accessibility | Label | `aria-label` on the link |
| Heading | Accessibility Options | Level | `role="heading"` + `aria-level`; "None" → `role="presentation"` |
| Table | (automatic) | | `scope="col"` on every `<th>` |
| YouTube embed | (automatic) | | Iframe replaced by a click-to-load link |

## Link obfuscation

- Goal: links absent from the markup robots read.
- Front script `obflink.js` opens the URL on click or Enter; Ctrl/Cmd + click opens a new tab. Links keep `role="link"` and `tabindex="0"`.
- On a paragraph, applies to all its links.
- The plugin appends `Disallow: /wp-content/plugins/core-blocks-enhancer/build/front.min.js` to `robots.txt`. Installed elsewhere (e.g. Bedrock `app/plugins`): the site adds its own rule.

## Button icon

- Any media library image, left or right of the text. The text is always wrapped in `span.wp-block-button__text`.
- SVG: used as a CSS mask (`--icon`, `--icon-size`, `--icon-border`, `--icon-gradient` on the link), so it takes a palette colour or gradient. "Don't replace colors" keeps the file's colours.
- Other images: `views/image.php` crops a 1x and 2x copy at the icon size (saved next to the original on first render) and outputs a `<picture>` with `srcset`, lazy loaded.
- Size: 16, 24 (default), 32 px or custom. Gap: `--button-gap` (8px default).
- Wrapper classes: `with-icon`, `with-icon--left|right`, `with-icon--svg-xml`, `with-icon--native-colors`, `with-icon--gradient`.

## YouTube placeholder

- Server swaps the iframe for `<a is="better-youtube">` pointing at the video URL; `better-youtube.js` shows the thumbnail and loads the player on click.
- URL forms: `youtu.be/ID`, `watch?v=ID`, `/embed/ID`, `/shorts/ID`, `/live/ID`.
- Slower than 4G (when reported): low-res thumbnail, opens YouTube in a new tab.
- Ctrl/Cmd + click always opens YouTube.
- Hook: `window.onYoutubePlaceholderClick(event)` returns a promise; resolve loads the player, reject does nothing (consent).

## Text language

Replaced by core's "Language" format since 1.9.0. `src/custom/lang.jsx` only keeps existing `<span lang="…">` attributes when edited.
