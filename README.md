# hark_web

[felipeharker.org](https://felipeharker.org/): the portfolio, and the web
standards that it and the sites beside it are built to. It is the front of a
family of four sites, each in its own repository and served by its own
Cloudflare Worker, all linked from here and from each other, and the project sites
its tiles open, such as Dove Habitat:

| Site | Address | Repository | What it holds |
|---|---|---|---|
| Portfolio | https://felipeharker.org/ | `hark_web`, this one ([`web/portfolio/`](web/portfolio/)) | The front page: rows of tiles — Hark Urbanism, Parametric Studies and the Alexandria Phoenix Documentation, the academic projects, the personal projects (the birding report, Dove Habitat and Charmera) — About, contact; menus of the projects in its running head; and the switch between the two designs. |
| Standards | https://felipeharker.org/standards/ | `hark_web`, this one ([`web/standards/`](web/standards/)) | The web design and development standards, the one shared stylesheet and script, and a page that renders them. |
| Academic | https://academic.felipeharker.org/ | [`hark_academic`](https://github.com/felipeharker/hark_academic) | Architecture and urban design projects from the University of Houston, a page each. |
| Birding | https://birds.felipeharker.org/ | [`hark_birding`](https://github.com/felipeharker/hark_birding) | The Harker Ornithology Report: eBird observations, checklists, media and field notes. Next.js. |
| Resume | https://resume.felipeharker.org/ | [`hark_resume`](https://github.com/felipeharker/hark_resume) | The resume, as one printable page. |
| Dove Habitat | https://dove.felipeharker.org/ | [`hark_dove_habitat`](https://github.com/felipeharker/hark_dove_habitat) | A project site: the design documentation for a modular cage accessory system. In the Personal section with the report and Charmera: its running head links Portfolio, the Ornithology Report, itself and Charmera. |
| Charmera | https://charmera.felipeharker.org/ | [`hark_charmera`](https://github.com/felipeharker/hark_charmera) | A project site: four new effects for the Kodak Charmera keychain camera, patched into its stock firmware, with the patcher, the C source and the emulator tests. In the Personal section: its running head links Portfolio, the Ornithology Report, Dove Habitat and itself. |
| Hark Urbanism | https://urbanism.felipeharker.org/ | `hark_urbanism` (private, so not linked) | A project site: a city-building game about urban planning, with its own design rather than the standard's. The top row's tile and the running head's Games menu open it. |
| Alexandria Phoenix | https://alexandria.felipeharker.org/ | `alexandria_phoenix` (private, so not linked) | A project site: the documentation for a Grasshopper plugin and Rhino toolbar, and its Parametric Studies (`/studies/`), built to the standard. The Professional section: its running head links Portfolio, the documentation and the studies. |

Every page on every site links the one stylesheet and the one script served
from here, `https://felipeharker.org/standards/hark.css` and `hark.js`
beside it. The standard has two designs, sans and serif; a reader picks one
on the portfolio's front page, and the script carries the choice to every
site. Every page ends with the same site
links. The decision log and the roadmap for all four live here, in
[`planning/`](planning/).

## Layout

```
hark_web/
  README.md           this page
  ARCHITECTURE.md     diagrams: how the sites, the stylesheet, the builds and the services relate
  AGENTS.md           rules for coding agents (CLAUDE.md points here)
  wrangler.jsonc      the Cloudflare Worker that publishes dist/
  render.yaml         the Render service, recorded, until it is removed
  tools/
    sites.mjs         the parts served here, and the family of sites
    serve.mjs         serve the site locally, from source
    check.mjs         check pages, links, published files and docs
    build.mjs         build the site into dist/ for the host
    wiki.mjs          publish wiki/ as the GitHub wiki
  web/
    standards/        the standard: site/hark.css, site/hark.js, docs/, the specimen page
    portfolio/        site/ is published at /
  wiki/               how-to guides: running, editing, deploying
  planning/           the roadmap and the decision log, for every site
  .github/workflows/  wiki.yml: publishes wiki/ to the GitHub wiki
```

Each part keeps what it publishes in `site/` and nothing else there.

## Quick start

Node 20.9 or newer, nothing else.

```bash
node tools/serve.mjs
```

serves the portfolio and the standards at http://localhost:8000/, straight
from source, so an edit shows on the next refresh. The site links to the
other sites lead to them, live; each is served locally from its own
repository with the same command.

Before a commit:

```bash
node tools/check.mjs
```

## Where to read next

- **[ARCHITECTURE.md](ARCHITECTURE.md)** — the system in diagrams: the
  repositories, the one stylesheet, the builds and deploys, how a reader
  moves between sites, and the services outside the repositories.
- **[wiki/](wiki/Home.md)** — how to do things: run the site, edit the
  portfolio, change the standard, deploy. The same pages are the
  repository's [GitHub wiki](https://github.com/felipeharker/hark_web/wiki).
- **[web/standards/](web/standards/)** — the rules every page follows:
  [design](web/standards/docs/design.md),
  [components](web/standards/docs/components.md),
  [writing](web/standards/docs/writing.md),
  [development](web/standards/docs/development.md).
- **[planning/](planning/roadmap.md)** — what is next, what is open, and
  [why things are the way they are](planning/decisions.md).
- **[AGENTS.md](AGENTS.md)** — the rules for anyone, or anything, editing
  this repository.

## Deploying

Cloudflare publishes the site: the Worker `hark-site`, static files with no
script, set up in [`wrangler.jsonc`](wrangler.jsonc). Workers Builds runs
`node tools/check.mjs` and `node tools/build.mjs` on every push to `main`
and, if both pass, publishes `dist`. `web/portfolio/site/_redirects`, which
Cloudflare reads and does not serve, sends the old paths `/academic/`,
`/birds/` and `/resume/` to the new sites and has a folder's `index.html`
answer at the folder.

The site's address, felipeharker.org, is the Worker's custom domain, set in
`wrangler.jsonc`; its workers.dev and preview addresses are off, so the site
has one address. `www.felipeharker.org` is sent there by a redirect rule on
the zone.

The site was on Render until 2026-12-22. The Render static site `hark-site`
is still there, recorded in [`render.yaml`](render.yaml), and still builds
from `main`, but no visitor reaches it: the names point at Cloudflare, and
the service's onrender.com address is off. `render.yaml` goes when the
service is removed. See [wiki/Deploying.md](wiki/Deploying.md).

## Elsewhere in CODEBASE

`hark_academic`, `hark_birding` and `hark_resume` sit beside this folder in
`CODEBASE\hark_sites`; `hark_dove_habitat` and `hark_charmera` are in
`CODEBASE\hark_projects`. The Rhino and Grasshopper work, with its own standards, lives in
a separate workspace, `CODEBASE\parametric` (the private `parametric_*`
repositories); nothing here depends on it. The earlier `hark_*` repositories
are archived under `<name>_archive`.
