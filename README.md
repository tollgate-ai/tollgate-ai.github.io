<img src="public/favicon.svg" width="72" height="72" alt="Tollgate" />

# Tollgate website

This repository is the source of [tollgate-ai.github.io](https://tollgate-ai.github.io/), the home page of Tollgate.

**Looking for Tollgate itself?** It lives in [tollgate-ai/tollgate](https://github.com/tollgate-ai/tollgate): the plugin for Claude Code, how to install it, and how it works. Nothing here is needed to use it.

## Why it is a separate repository

GitHub publishes the address tollgate-ai.github.io only from a repository with that name. The page's pictures are not copied here: the build reads them from Tollgate's own diagrams, so the website and Tollgate's README always show the same thing.

## Where to change the page

| To change | Edit |
| --- | --- |
| The install lines, what you need, the commands, the rules, and the links | `src/content.ts` |
| A section's words or layout | its file in `src/sections/` |
| The order of the sections | `src/App.vue` |
| The colours and the fonts | `src/style.css` |
| The logo | `src/components/TollgateLogo.vue`, `public/favicon.svg`, and `public/favicon.png` |
| A picture | its spec in tollgate-ai/tollgate, under `docs/diagrams/src/` |

Every fact on the page comes from Tollgate's README, principles, and design. Change a fact there first.

## Start

You need Node.js 22 and a copy of tollgate-ai/tollgate next to this repository, because the build reads the pictures from `../tollgate`.

```sh
git clone https://github.com/tollgate-ai/tollgate
git clone https://github.com/tollgate-ai/tollgate-ai.github.io
cd tollgate-ai.github.io
npm ci
npm run dev       # a live preview at http://localhost:5173/
npm run build     # checks the types, then writes the site to dist/
```

To keep Tollgate's copy somewhere else, set `TOLLGATE_DIR` to its folder.

## Checks before a commit

Install the checks once:

```sh
pipx install pre-commit==4.7.0
pre-commit install
```

Each commit then checks the YAML and JSON files, conflict marks, large files, and whitespace, and the message must read `type(scope): subject`. Each push runs the type check and the build. CI runs the same file checks on each pull request.

## When a change goes live

- **A release** publishes the site. release-please keeps one pull request open that bumps the version and writes `CHANGELOG.md`. Merging it tags the release, and the release workflow then builds and publishes that tag.
- **A push to main** publishes nothing. It updates the open release pull request.
- **A pull request** gets the same build, without the publish.
- **Again, by hand:** in this repository's Actions tab, run "deploy" and pick the tag under "Use workflow from", such as `v1.0.0`.

The pictures come from tollgate-ai/tollgate's main at build time, so a picture redrawn there shows up with the next release.

## Licence

Apache License 2.0, the same as Tollgate. See `LICENSE` and `NOTICE`.

## Diagram viewer

The hero uses the entire ticket journey. The workflow viewer loads the
current scene as an SVG object so its CSS, animation and keyboard highlights
work without modifying the file. Use trusted diagrams only. Step numbers
refer to arrows. The rules below the picture apply across the workflow.

Run `TOLLGATE_DIR=/path/to/tollgate npm run build` to test a plugin branch.
After the plugin update lands, rebuild the site from that revision. Other
projects can run `python3 -m diagram viewer path/to/diagram.svg` from the
plugin root to get a script-free viewer for their own diagrams.

## Brand files

The header, hero and footer share the same SVG as the browser tab.
Keep `public/favicon.svg` identical to the plugin's `assets/brand/tg-splice.svg`.
The sharing card uses the same paths in `tg-preview.svg`. Regenerate the
1200 × 630 image with `inkscape tg-preview.svg -o public/tg-preview.png`.
