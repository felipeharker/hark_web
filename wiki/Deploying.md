# Deploying

felipeharker.org is one Cloudflare Worker, `hark-site`: static files with no
script, built from this repository's `main` branch. Every push to `main`
that passes the check deploys. The academic projects, the birding report and
the resume are their own Workers, each deployed from its own repository's
`main` the same way. The family was on Render until 2026-12-22
(`planning/decisions.md`).

## What Cloudflare Runs

| Setting | Value |
|---|---|
| Worker | `hark-site`, in the owner's Cloudflare account, set up in [`wrangler.jsonc`](../wrangler.jsonc) |
| Repository / branch | `felipeharker/hark_web`, `main`, built by Workers Builds on every push |
| Build command | `node tools/check.mjs && node tools/build.mjs`: a failing check stops the deploy |
| Deploy command | `npx wrangler deploy` |
| Published | `dist` |
| Address | `felipeharker.org`, the Worker's custom domain; its workers.dev and preview addresses are off |
| Redirects | `web/portfolio/site/_redirects`, copied to `dist/` by the build: the old paths to the new sites, and a folder's `index.html` at the folder |

Change a setting in `wrangler.jsonc`, not in the dashboard: the next deploy
puts back what the file says.

Every file answers at its own path, so a page keeps its `.html` address. A
page asked for without its `.html`, which Render also answered, is not
found. No page links one that way, and `tools/check.mjs` fails a link that
does. A new part of the site at a path of its own (`SITES` in
`tools/sites.mjs`) gets two lines in `_redirects`, as `/standards` has: its
`index.html` at the folder, and its address without the closing slash
leading there. Each folder is named: one rule for every folder at once is
matched ahead of the old paths' redirects for an address that ends in a
slash, and `/birds/` would be not found.

`tools/build.mjs` copies each part's published folder to its path in
`dist/`: the portfolio to `/`, the standards to `/standards/`. Last, it adds
a fingerprint of each stylesheet's and script's contents to every page's
link to it (`/standards/hark.css?v=3e228ce5fe`, `/standards/hark.js?v=…`),
so a page from a new deploy never gets the stylesheet or script from the
last one, whatever a cache between holds. The other sites link both by
their full addresses, without a fingerprint.

Nothing in the build needs the network: no packages, fonts or data are
downloaded, so a push to `main` that passes `node tools/check.mjs` and
`node tools/build.mjs` locally deploys.

## The Other Sites

| Worker | Repository | Build command | Published | Address |
|---|---|---|---|---|
| `hark-academic` | `felipeharker/hark_academic` | `node tools/check.mjs` | `site` | https://academic.felipeharker.org/ |
| `hark-birding` | `felipeharker/hark_birding` | `npm ci`, the build and the lint in `web/`, then `node tools/check.mjs` | `web/out` | https://birds.felipeharker.org/ |
| `hark-resume` | `felipeharker/hark_resume` | `node tools/check.mjs` | `site` | https://resume.felipeharker.org/ |

Each is set up in its own repository's `wrangler.jsonc`, with its address as
the Worker's custom domain and `_redirects` in the published folder. The
project sites are the same: `hark-dove-habitat`, `hark-charmera`, and
`alexandria-phoenix`, whose check is `python3 tools/check_site.py`. The
birding build fetches the shared stylesheet from felipeharker.org, so a
change to the standard reaches the report on its next deploy: push to
`hark_birding`, or start a build of `hark-birding` by hand in Cloudflare.

## Before you push

```bash
node tools/check.mjs
node tools/build.mjs && node tools/serve.mjs --dist
```

The second line shows exactly what will be published.

## Domains and the Old Addresses

- **felipeharker.org** is the custom domain of the Worker `hark-site`. DNS
  is at Cloudflare; the registration stays at Porkbun. A Worker's custom
  domain makes and keeps its own DNS record, so there is none to add by
  hand.
- **www.felipeharker.org** has no site. A redirect rule on the zone
  (Rules, Redirect Rules: "www.felipeharker.org goes to felipeharker.org,
  path and query kept") answers it with a permanent redirect, and a proxied
  DNS record with no origin behind it lets the rule run. The rule is the one
  setting that lives in Cloudflare's dashboard and not in a repository.
- **Every other site is a subdomain**, the custom domain of its own Worker:
  academic.felipeharker.org (`hark-academic`), birds.felipeharker.org
  (`hark-birding`), resume.felipeharker.org (`hark-resume`),
  dove.felipeharker.org (`hark-dove-habitat`), charmera.felipeharker.org
  (`hark-charmera`), alexandria.felipeharker.org (`alexandria-phoenix`) and
  urbanism.felipeharker.org (`hark-urbanism`, the game). Each Worker's
  workers.dev and preview addresses are off, so every site has one address.
  The game's first address, hark-urbanism.onrender.com, still forwards each
  visit to urbanism.felipeharker.org, carrying a guest's saved city along
  (`hark_urbanism`'s README), for as long as its Render service is kept.
- **felipeharker.org/academic/, /birds/ and /resume/** held those sites until
  2026-10-20. The rules in `_redirects` send each of them, path
  and all, to the same path on the new site: `/birds/checklist/S123/` →
  `https://birds.felipeharker.org/checklist/S123/`. The rules without a
  trailing slash catch `/academic`, `/birds` and `/resume` themselves.
- **Porkbun URL forwarding** sent resume.felipeharker.org and
  academic.felipeharker.org to the sites until 2026-10-28; now that they are
  the sites' own domains, and no forward is left (the last, an old one for
  the apex to portfolio.felipeharker.com, went the same day). Porkbun asks before deleting a forward with a
  browser dialog, which the Claude browser pane dismisses, so a delete there
  has to be clicked by hand.
- **The first addresses are gone.** hark-ornithology.onrender.com (the
  birding report's first site), resume-site-0rfl.onrender.com (the resume's)
  and dove-habitat.onrender.com (Dove Habitat's until 2026-10-20) were kept
  by three redirect services, `hark-birding-redirect`,
  `hark-resume-redirect` and `dove-habitat`, deleted on 2026-10-28; old
  links to them no longer work.

## What Is Left on Render

Every service the sites had on Render is still there, in the workspace
Harker-Hub, until the owner removes it: `hark-site`, `hark-academic`,
`hark-birding`, `hark-resume`, `hark-dove-habitat`, `hark-charmera` and
`alexandria-phoenix`. Each still builds from `main`, as its `render.yaml` records, and reaches no visitor: its names
point at Cloudflare and its `onrender.com` address is off. A `render.yaml`
is synced as a Render Blueprint named after its repository, and goes when
its service does. While a service keeps a custom domain it counts toward
Render's charge for them ($0.25 a month each past the plan's two).

The move to four sites is tracked in
[`planning/roadmap.md`](../planning/roadmap.md).
