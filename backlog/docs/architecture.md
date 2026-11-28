---
id: doc-3
title: "Architecture"
type: specification
---

Three parts: editor script adds attributes and sidebar controls; PHP rewrites the saved block HTML on render; a small front script handles obfuscated links and YouTube.

```mermaid
flowchart LR
  E["Editor (src/core, src/custom)<br/>block attributes"] --> S["Saved block<br/>attrs in comment"]
  S --> R["render_block filter<br/>lib/render.php"]
  R --> H["Front HTML"]
  H --> F["build/front.min.js<br/>obf-link, better-youtube"]
```

## Files

| Path | Role |
| --- | --- |
| `core-blocks-enhancer.php` | Plugin header, singleton `CoreBlockEnhancerPlugin`: enqueues assets, `render_block` and `robots_txt` filters |
| `src/block-modifier.jsx` | `BlockModifier` base class |
| `src/core/` | Button, images, headings modifiers |
| `src/custom/` | Obfuscate toggle, icon settings, lang, utils |
| `src/front/` | `main.js` → `obflink.js`, `better-youtube.js` |
| `lib/render.php` | `CoreBlockEnhancerRenderer`, one static `render_{block}` per block |
| `views/` | PHP templates (`image.php` for raster button icons) |
| `build/` | Built assets, committed |
| `docs/` | Documentation site (GitHub Pages), see [Documentation site](/documentation/5/documentation-site) |

## Editor side

- Each modifier is `new XModifier(namespace, allowedBlocks, attributes)`, a subclass of `BlockModifier`.
- `BlockModifier` adds three filters: `blocks.registerBlockType` (extra attributes), `editor.BlockEdit` (sidebar via `getEditForm`), `editor.BlockListBlock` (editor rendering via `getEditorRender`).
- Only attributes are saved: the block's saved markup stays core's.

## Server side

- `customize_core_blocks` maps `core/media-text` → `render_core_media_text` and calls it if `CoreBlockEnhancerRenderer` has it.
- Renderers edit the HTML with regular expressions, reading `$block['attrs']`.
- Existing: paragraph, table, heading, image, media-text, button, embed.

## Assets

| Hook | File | Where |
| --- | --- | --- |
| `enqueue_block_assets` | `build/index.css` | Front and iframed editor |
| `enqueue_block_editor_assets` | `build/index.js` (deps from `index.asset.php`) | Editor |
| `wp_enqueue_scripts` | `build/front.min.js` | Front |

## Adding an option

1. Attribute and control: a modifier in `src/core/` or `src/custom/`, imported in `src/index.js`.
2. Output: a `render_core_*` method in `lib/render.php`.
3. Front behaviour if any: `src/front/`, imported in `main.js`.
4. Document it in the README and the docs site.
