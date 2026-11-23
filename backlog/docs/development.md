---
id: doc-4
title: "Development and release"
type: guide
---

## Requirements

- PHP 7.4+ (plugin header).
- Node for the build; `@wordpress/*` packages are unpinned (`*`).

## Commands

| Command | Does |
| --- | --- |
| `npm run build` | `build-blocks` (wp-scripts: `build/index.js`, `index.css`) + `build-front` (rollup + terser: `build/front.min.js`, IIFE) |
| `npm run test` | `wp-env start`: local WordPress with the plugin. No automated tests. |
| `npm run zip` | Build, then `core-blocks-enhancer.zip` with the PHP, `build/`, `lib/`, `views/`, README, LICENSE, `composer.json` |

`build/` is committed: installs by Git or Composer need no build step.

## Versioning

- Conventional Commits; release with `npm run release` (`standard-version`, push with tags, then rebuild of the Composer repository). Commit `build/` first.
- `.versionrc` bumps three files: plugin header (`core-blocks-enhancer.php`, via `updater.js`), `composer.json`, `package.json`.
- `CHANGELOG.md` is generated.

## Distribution

- Composer: the static repository `https://corentingautier.dev/composer-repo` (`cgsoft/core-blocks-enhancer`, type `wordpress-plugin`, not on Packagist), which serves the tag archives: `.gitattributes` `export-ignore` keeps the dev files out. Commands: README, "Installation".
- GitHub: Git clone.
- `.gitlab-ci.yml`: on a tag, pushes the package to a Nexus Composer registry (credentials from CI variables), excluding `src`, `docs` and dev files.
- Zip upload from the Plugins screen.
