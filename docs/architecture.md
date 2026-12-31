# Architecture

A static website: Markdown pages built by VitePress and served by GitHub Pages. Reasons are in [decisions](decisions.md).

## Overview

The guide is a set of Markdown files at the root of the repository. The repository has two long-lived branches: `main` holds only the content, and `docs` holds the same content plus everything that builds the site. A push to `docs` publishes the site.

```text
main (content)
  |  the same change is committed to docs by hand
  v
docs (content + site) --push--> GitHub Actions --> GitHub Pages --> vibecoders.ismail9k.com
```

There is no server code, database, user account or analytics.

## Main parts

Paths marked * exist only on the `docs` branch.

| Part | What it does | Where it lives |
| --- | --- | --- |
| Guide pages | The content readers see, one file per page | `*.md` at the root |
| Home page | The site's front page: title, two buttons and section cards | `index.md` |
| README | The front page on GitHub. Not part of the site | `README.md` |
| Site config | Navigation, sidebar, search, edit links, heading anchors, and which files stay off the site | `.vitepress/config.ts` * |
| Theme | The default VitePress theme with an emerald accent colour | `.vitepress/theme/` * |
| Deploy workflow | Builds and publishes the site | `.github/workflows/deploy.yml` * |
| Project docs | These files, for maintainers and agents. Not part of the site | `docs/` |

A new page is published as soon as its file is on `docs`, but readers only find it once it is in the sidebar in `.vitepress/config.ts`. The README's index and the cards in `index.md` are also kept by hand.

Page addresses such as `/web` and `/buy-dont-build` are linked from outside this repository, and AI agents are told to read them. Renaming a page breaks those links.

## How data moves

**Publishing a change**

1. A page changes on `main`, directly or through a pull request.
2. The same change is committed to `docs`. No workflow does this.
3. The push to `docs` starts `.github/workflows/deploy.yml`. It installs with pnpm 10 on Node.js 22, runs `pnpm docs:build`, and uploads `.vitepress/dist` to GitHub Pages.

The build fails on a link to a page that doesn't exist. It does not fail on a link to a heading that doesn't exist.

**Reading a page**

GitHub Pages serves the built HTML through Cloudflare. Search runs in the reader's browser, from an index made during the build. "Edit this page on GitHub" opens the file on `main`.

**Storage:** the Markdown in git is the only data, and the only thing that must not be lost. The site can always be rebuilt from it.

## Outside services

| Service | Used for | Configured in |
| --- | --- | --- |
| GitHub Pages | Hosting the site. Without it the site is offline | Repository settings, Pages: source is GitHub Actions |
| GitHub Actions | Building and publishing. Without it changes don't go live | `.github/workflows/deploy.yml` |
| Custom domain | The address `vibecoders.ismail9k.com` | Repository settings, Pages. There is no `CNAME` file |
| Cloudflare | Sits in front of the custom domain | Outside this repository |
