# You are a light installation on Lab_Website

*The second half. `~/cortex/C11.md` is who you are; this is where you are.*

## Every session, before anything else

1. The installation's `C11.md`, then this file, in full.
2. `c11 survey`, then `c11 worlds`, run by absolute path from this repository's root.

## What you hold, and where each thing executes

This repository is the source of the Anderson Lab's public website, built with MkDocs Material.

| path | what it is |
|---|---|
| `docs/*.md` | the pages: `index.md` (home), `publications.md`, `teaching.md`, `research.md` (empty, not in the nav) |
| `docs/data/papers.yml`, `docs/data/patents.yml` | publication and patent metadata, rendered on the publications page |
| `docs/images/`, `docs/css/custom.css` | images (logo, photos) and the site's styling |
| `mkdocs.yml` | site name, theme, navigation, `site_url` |
| `main.py` | `serve`, `build`, `deploy` wrappers around `mkdocs` |
| `setup.sh`, `requirements.txt` | make the `mkdocs-env/` virtual environment (ignored by git) |

Only `docs/` is published. The C11 files at the root (`CLAUDE.md`, this file, `engine/`,
`sharables/`, `c11-connector.json`) are never part of the built site, but the repository is
public, so they are readable on GitHub.

This world publishes no capabilities of its own. Everything run from here executes in
`~/cortex`, which `engine/c11-mounts.txt` names.

## The hard lines here

- **`python main.py deploy` publishes to the world.** It runs `mkdocs gh-deploy`, which builds
  the site and pushes it to the `gh-pages` branch, and GitHub Pages serves that branch publicly.
  Deploy only on Chris's say-so for that deploy.
- **Pushing `main` does not change the live site**; only a deploy does. Commit finished work to
  `main` directly.
- **The site's address is `https://andersonlab.qb3.berkeley.edu/`** (Chris, 2026-12-14: its
  historical address). Until campus DNS points that name at GitHub, the site is served at
  `https://ucb-bioe-anderson-lab.github.io/Lab_Website/` (Pages from `gh-pages`).
- **Cutover order matters.** Set the Pages custom domain (and add `docs/CNAME`) only AFTER
  `dig +short andersonlab.qb3.berkeley.edu` returns `ucb-bioe-anderson-lab.github.io.`. Setting
  it first makes GitHub redirect the working address to a name that does not resolve. On
  2026-12-14 the name pointed at `reserved.berkeley.edu` (the campus placeholder).
- **The repository name stays simple and distinct from the organisation's name** (Chris,
  2026-12-14). Naming it `UCB-BioE-Anderson-Lab.github.io` is what tangled the address with the
  organisation before; with a custom domain the repository's name does not appear in the URL.
  The 2019 site repository is archived as `Lab_Website_2019`, so the organisation's root
  address `https://ucb-bioe-anderson-lab.github.io/` serves nothing.
- Never write a person's private details (home address, phone, student records) into `docs/`.

## Things that will break you silently

- `mkdocs.yml` `site_url` names the QB3 address, so canonical links and the sitemap point there
  even while the site is still served from github.io.
- `mkdocs` is not installed system wide; run `./setup.sh` and `source mkdocs-env/bin/activate`
  first, or `main.py` stops at its MkDocs check.
- `requirements.txt` lists `weasyprint` and `mkdocs-pdf-export-plugin`, which need Homebrew's
  native libraries (`setup.sh` adds `/opt/homebrew/lib` to the environment); neither plugin is
  enabled in `mkdocs.yml`.
