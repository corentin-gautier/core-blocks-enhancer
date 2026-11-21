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

- Conventional Commits; release with `npx standard-version`.
- `.versionrc` bumps three files: plugin header (`core-blocks-enhancer.php`, via `updater.js`), `composer.json`, `package.json`.
- `CHANGELOG.md` is generated.

## Distribution

- GitHub: Git clone or Composer VCS repository (`cgsoft/core-blocks-enhancer`, type `wordpress-plugin`, not on Packagist). Commands: README, "Installation".
- `.gitlab-ci.yml`: on a tag, pushes the package to a Nexus Composer registry (credentials from CI variables), excluding `src`, `docs` and dev files.
- Zip upload from the Plugins screen.
