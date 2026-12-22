# Decisions

Why felipeharker.org is built the way it is. Newest first. Each entry says
what was decided, why, and what it replaced; reverse one by adding a new
entry, not by editing an old one.

## 2026-12-22 — Hosting moves from Render to Cloudflare

**Every site moves from Render to Cloudflare, each as a Worker of static
files with no script,** named as its Render service is and set up in its
repository's `wrangler.jsonc`. Workers Builds deploys it from `main` on
every push. **A site keeps its address:** each felipeharker.org name is
pointed at its Worker once the Worker has been checked against the live
site, and a Render service is removed only after that. DNS for
felipeharker.org moved to Cloudflare the same day; the registration stays
at Porkbun. *Why:* the owner's call — the domain, the sites and the apps
beside them in one place.

**The addresses moved the same day.** felipeharker.org is the custom domain
of the Worker `hark-site`, set in `wrangler.jsonc`, and academic., birds.,
resume., dove., charmera., alexandria., urbanism. and games.felipeharker.org
are their Workers' the same way. Each Worker's workers.dev and preview
addresses are off, so a site still has one address. `www` is a redirect
rule on the zone, to felipeharker.org, not a site. The Render services
stay, building from `main` and reaching no visitor, until the owner removes
them; a `render.yaml` goes with its service. *Replaces:* the Render custom
domains and Porkbun CNAMEs of 2026-10-28.

**The sites' Render services were removed the same day,** once each name
answered from Cloudflare: `hark-site`, `hark-academic`, `hark-birding`,
`hark-resume`, `hark-dove-habitat`, `hark-charmera` and
`alexandria-phoenix`, each with its Blueprint disconnected first and its
repository's `render.yaml` taken out after. *Why:* the owner's call — none
reached a visitor any more, and Render charges for a custom domain past the
plan's two. The games keep their Render services for now, so their first
addresses still forward. *Replaces:* "the Render services stay", in the
paragraph above.

**Every push is still checked before it deploys.** A Worker's build command
is its repository's check — here `node tools/check.mjs`, then the build —
and Workers Builds deploys only if it passes. The `Check` GitHub Action
still runs on every push and pull request. *Replaces:* Render's Auto-Deploy
"After CI Checks Pass" (2026-10-28).

**Every file answers at its own path.** A page keeps its `.html` address:
Cloudflare's own handling, which redirects every `.html` address to one
without it, is turned off (`html_handling: none`), and `_redirects` in the
published folder has a folder's `index.html` answer at the folder and, on
felipeharker.org, sends the old paths to the new sites. A page asked for
without its `.html`, which Render also answered, is not found now; no page
links one that way, and `resolveUrl` in each repository's tools no longer
accepts such a link. *Why:* the addresses in every sitemap, canonical link
and share card stay the ones that answer.

## 2026-11-30 — The birding report reads its map, places and species together

**On the birding report the map sits beside the location list, sticky on a
wide screen, and the two share one selection:** a pin opens its row, a row
flies the map to its pin, and pointing at either labels the pin. A closed
row already carries its county and state, last visit, checklists, species
and photos; the list filters by name or place and sorts by latest visit
(the default), A–Z, place (grouped by county and state — the eBird export
has no city) or most species, one click each, in a line of small capitals
like the design switch. An open row shows its figures, photos, species with
how often each was recorded, and checklists. **A Species section** lists
every species with its photo, the places it was seen (each opens that
location), its checklist count and last sighting, in taxonomic, A–Z, most
recorded or latest order. **Media is one gallery**, newest first, captioned
with date and place; the masthead's dateline carries the totals; checklist
pages show species and photos together and link the location on the map
and the checklist on eBird. Below 1080px the map moves above the list.
*Why:* the owner's call — fewer clicks, more information, and a selection
that shows clearly where it is and what it holds; a pin used to scroll the
map out of view, and a row said nothing until opened. *Replaces:* the Map
section above a list of name-only rows, busiest first, and Media as one
collapsible row per place.

## 2026-11-11 — Five diagram plates per academic project, drawn from the models

**Each academic project has the same five diagram plates, drawn from its
Rhino model to one standard: site plan, axonometric from the south-east,
the project's organisation in the diagram palette, movement, and a
section.** One 3:2 plate in the site's type (Inter, IBM Plex Mono): a
bracketed project kicker, a Title Case title and a one-sentence subtitle,
place and projection at the right; north arrow, graphic scale or "not to
scale", and a legend of only what the plate shows; two to six callouts,
each a dot, a leader and a short label. One display mode and capture size
for every drawing, so line weights match; fills at their own colour from
any angle; emphasis in the standard's six diagram colours, everything else
ghosted; sections cut in one poché with a slice beyond. What each plate
shows is plain data in `hark_academic`'s `tools/rhino/diagram_specs.py`;
the standard is in its `MODELS.md`. The plates are working files in
`source/`, unpublished: whether and where the project pages show them is
still open. *Why:* the owner's call — the projects' graphics should read as
one family, in what they show and how they show it. *Replaces:* nothing;
the board images on the project pages stay as they are.

## 2026-11-10 — The academic projects have Rhino models, built to one standard

**Each academic project has a Rhino model, and all three follow one model
standard, hark-model 1.0, described in `hark_academic`'s `MODELS.md` and
set down by the scripts in its `tools/rhino/`.** Inches, north +Y, a
meaningful origin and the site's latitude and longitude; seven top-level
layers in a fixed order, elements named by what they are, everything by
layer; one physically based material palette, with a six-colour diagram
palette; one block library (trees, lights, furniture, figures, vehicles);
the same named views and layer states in every model; metadata as Document
User Text and the Notes; a check that every model passes before it is
saved. Dead Mall Fall and Collingsworth Marketplace are new; Living Outside
the Box's model (v0.5.0) is brought to the standard with its geometry
untouched, and v0.5.0 is kept beside it. The models are working files in
`source/`, out of the repository and unlinked, like the board sets. *Why:*
the owner's call — the projects are to be documented with drawings,
diagrams, maps and renders that read as one family, at the portfolio's
level of detail: enough to show the idea, not construction documents.
*Replaces:* nothing; v0.5.0's own layer scheme becomes the standard's
element layers.

## 2026-11-04 — Charmera; the Birding section becomes Personal

**Charmera is a project site, https://charmera.felipeharker.org/, from the
public `hark_charmera`.** Custom effects for the Kodak Charmera keychain
camera, patched into its stock firmware, documented on one static page built
to the standard (Render static site `hark-charmera`, a Render Blueprint, its
address a Porkbun CNAME, like Dove Habitat). It has a tile in the row with the
birding report and Dove Habitat, now a row of three, and an entry in that
row's menu. Its cover is its own viewfinder screenshots, rendered by the
patched firmware in an emulator. *Why:* the owner's call, the row included.

**No firmware in the repository.** The camera's firmware, original or
patched, and anything extracted from it, is third-party material, so it stays
on disk (`hark_charmera/.gitignore`); the build patches a public dump on the
reader's own computer. *Why:* rule 12 of `AGENTS.md`.

**The Birding section is renamed Personal, and Charmera joins it.** The row's
menu in the portfolio's running head is Personal, and every page of the
section — the birding report, Dove Habitat and Charmera — carries Portfolio ·
Ornithology Report · Dove Habitat · Charmera in its running head and
colophon. *Why:* the owner's call; the row's tiles were already all
"Personal", and a camera does not belong under Birding. *Replaces:* the
Birding section (Portfolio · Ornithology Report · Dove Habitat).

## 2026-11-04 — Hark Urbanism has a tile, in a row of its own at the top

**The game Hark Urbanism has a tile in a new first row of the Work section,
and the running head a Games menu, first after Portfolio, that lists it.**
Both open https://urbanism.felipeharker.org/, the custom domain of the Render
static site `hark-urbanism`, built from the private `hark_urbanism`, so only
the game is linked. The game keeps its own design, outside the standard. Its
cover is the game's sample city, captured from the game at 3:2. *Why:* the
owner's call, the row and its place included.

**The game's first address stays on.** Unlike every other site's,
hark-urbanism.onrender.com still answers, and the game forwards each visit
there to urbanism.felipeharker.org, path and all, carrying a guest's saved
city with it (browsers keep a guest's city per address). *Why:* the owner's
call — old links keep working. *Replaces:* nothing; it is the one exception
to "one address per site" (2026-10-28).

## 2026-10-28 — One address per site, one cookie, checks before deploys

**Each site has one address.** The Render Subdomain of every service with a
custom domain is turned off, so hark-site.onrender.com and the others no
longer answer; each site is only its felipeharker.org address. *Why:* the
owner's call — no second copy of any page for a search engine to find.

**The design choice is one cookie for felipeharker.org.** The front page's
switch writes `hark-design` with `Domain=felipeharker.org`, so the browser
sends it to every subdomain, and every site reads it; only the front page
writes it. A reader who lands on any site directly now gets their choice.
`hark.js` no longer adds `?design=` to links (and takes one out of an old
address, unread), and a choice in the front page's old localStorage moves
into the cookie once. `tools/check.mjs` now checks that every site in
`FAMILY` is a subdomain of felipeharker.org. *Why:* every site being a
subdomain made one shared cookie possible. *Replaces:* "carrying the
choice" in the address (2026-10-26).

**Every push is checked, and Render deploys only once the check passes.**
Each repository has a `Check` GitHub Action — its `tools/check.mjs` (the
birding report builds and lints first; Alexandria Phoenix runs
`tools/check_site.py`) — and each service's Auto-Deploy is "After CI Checks
Pass". Every `render.yaml` says so (`autoDeployTrigger: checksPass`) and
records `renderSubdomainPolicy: disabled`; Alexandria Phoenix has one now.
*Why:* a broken link or page never reaches the live site.

**Every page has a share card, and every site a sitemap.** Open Graph and
Twitter meta and a canonical link in every `<head>`, absolute on the site's
subdomain; `robots.txt` (allow all) and `sitemap.xml` at each site's root.
The image is the page's own cover where it has one, otherwise a typographic
card in the standard's type, `assets/og.jpg` — never a Macaulay Library
photograph. *Why:* links pasted into LinkedIn and messages showed no
card.

**`hark-site-staging` is deleted;** its `staging` branch, two commits ahead
of main (an accent, pointer brackets, a favicon, a little drawn motion), is
kept. **The Alexandria Phoenix docs link Parametric Studies** from their
running head and masthead. *Why:* the owner's call.

## 2026-10-28 — Every site on a subdomain of felipeharker.org

**Each site the portfolio links is served at a subdomain of
felipeharker.org, as its Render service's custom domain:**
academic.felipeharker.org, birds.felipeharker.org, resume.felipeharker.org,
dove.felipeharker.org and alexandria.felipeharker.org. Each is a Porkbun
CNAME to the service's `onrender.com` address, which still answers but is
linked from nowhere. Every link between the sites, `FAMILY`, `hark.js`'s
list of sites and `hark-site`'s redirects for the old paths use them.
birds.felipeharker.org moves from `hark-birding-redirect` to `hark-birding`
itself, and Porkbun's URL forwards for academic and resume are gone. *Why:*
the owner's call — every address on the site's own domain, done properly
rather than by forwarding. *The cost:* the Hobby plan includes two custom
domains; the four past them are $0.25 a month each, $1.00 a month.
*Replaces:* "Links between the sites are absolute and open in the same tab"
(2026-10-20) as to the addresses (they still open in the same tab), and the
Porkbun forwarding in "The old addresses redirect, path and all"
(2026-10-20).

**Parametric Living and Parametric Reference move to a Render project of
their own, Archive,** out of Parametric. Both stay live. *Why:* the owner's
call — neither is on the site.

**Every Render service is in a project:** `alexandria-phoenix` in
Parametric, `hark-site-staging` in Hark. *Why:* the owner's call.

**The three redirect services are deleted:** `hark-birding-redirect`
(hark-ornithology.onrender.com), `hark-resume-redirect`
(resume-site-0rfl.onrender.com) and `dove-habitat`
(dove-habitat.onrender.com). Old links to those addresses no longer work;
felipeharker.org/academic/, /birds/ and /resume/ still redirect, from
`hark-site`. *Why:* the owner's call, to clear out services kept only for
old links. *Replaces:* the redirect services in "The old addresses
redirect, path and all" (2026-10-20).

## 2026-10-28 — Parametric Studies beside the Alexandria Phoenix Documentation

**The professional row has two tiles: Parametric Studies, then the
Alexandria Phoenix Documentation.** The Alexandria Phoenix tile and menu
entry are renamed "Alexandria Phoenix Documentation" and still link
https://alexandria-phoenix.onrender.com/. Parametric Studies, to its left,
links https://alexandria-phoenix.onrender.com/studies/, the site's studies
page — until now its unlisted Testing page — and has an entry above it in
the Professional menu. Its cover is the Voronoi study's own. *Why:* the
owner's call. *Replaces:* "Alexandria Phoenix has the first row of the
portfolio, alone" (2026-10-27, below).

## 2026-10-27 — Alexandria Phoenix replaces the parametric tiles

**Alexandria Phoenix has the first row of the portfolio, alone,** linking
https://alexandria-phoenix.onrender.com/ in a new tab, and is the one entry
in the running head's Professional menu. The site is built from the private
`alexandria_phoenix` (its `site/`); only the site is linked. It is built to
this standard, like Dove Habitat: it links `hark.css` and `hark.js` from
here, so it follows the reader's design, and `hark.js` lists it to carry
the choice. Its cover is its 33 component icons, drawn large from the
plugin's icon script, in tab order on white at 3:2. *Why:* the owner's
call. *Replaces:* "Alexandria stays out of the portfolio" (2026-10-19, below).

**Parametric Living and Parametric Reference are no longer linked:** their
tiles and menu entries are removed, and their covers deleted. Both sites stay
up on Render, as they were. *Why:* the owner's call — Alexandria Phoenix
replaces the reference, and Parametric Living stays live but unlinked.
*Replaces:* "Parametric Living has a row of its own" (2026-10-20) and
"Parametric Reference has a tile" (2026-10-26).

## 2026-10-26 — Two designs, chosen on the front page

**The standard has two designs, sans and serif, and the reader chooses.**
Sans is the design as it was, and stays the default. Serif is the same page
set in Source Serif 4 instead of Inter: the grid, the ink, the rules, the
space and the mono for recorded values are unchanged; the reading sizes go
up a step, the tracking relaxes, and the page title is in upper and lower
case at the regular weight. Only tokens change, on
`:root:where([data-design='serif'])` in `hark.css`. *Why:* the owner's
call — to try the sites in another face, live, without giving up the
first. *Replaces:* the one design.

**The choice is made in one place, the front page, and reaches every site
in the family.** A switch at the foot of the portfolio's masthead — "Type:
Sans, Serif" — is the only one. A shared script, `hark.js`, beside
`hark.css` and linked by every page on every site, sets the design before a
page is drawn. Each site is its own origin and a browser keeps each
origin's storage apart, so the choice travels in the address: a link to
another site in the family gains `?design=…` as it is followed, and the
site it lands on keeps it and takes it out of the address. felipeharker.org
never takes a value in, so only its front page decides. A site the reader
reaches without passing through the front page keeps the last choice that
reached it, or is sans. *Why:* the owner's call — "the only place to make
the decision is on the home page". A cookie cannot be shared between
felipeharker.org and the `onrender.com` sites, and a frame on another
origin gets storage of its own in today's browsers, so the address is the
one way across. *Replaces:* "no JavaScript" on every page; the colophon now
says "Static HTML; no framework." Parametric Living and Parametric
Reference, outside the family and on their own copy of the standard, are
not changed and do not follow the choice.

## 2026-10-26 — Menus in the portfolio's running head; Parametric Reference has a tile

**The portfolio's running head names the work: Portfolio, Academic,
Professional, Birding, Resume.** Academic, Professional and Birding are
menus (`<details class="runhead-menu">`): Academic opens onto the academic
site's front page and its three projects; Professional onto Parametric
Living and Parametric Reference; Birding onto the ornithology report and
Dove Habitat. Their links open in the same tab, like the rest of the
running head. Every other page keeps the plain running head. *Why:* the
owner's call. *Replaces:* the portfolio's plain running head.

**Parametric Reference has a tile,** beside Parametric Living in the first
row, linking https://parametric-reference.onrender.com/ in a new tab. The
site is built from the private `parametric_reference`, outside this family;
only the site is linked. Its cover is its cut and fabrication sheet
(`rh_fab.png` on that site), set on white at 3:2. *Why:* the owner's call,
and its cover the owner left to choose. *Replaces:* nothing; it adds a
tile.

## 2026-10-20 — A cover on every portfolio tile

**Every tile on the front page shows a cover taken from its project.** The
academic projects show their own covers, from
`https://hark-academic.onrender.com/assets/covers/`; the birding report, one
of its own photographs (a Northern Mockingbird, ML 656802002), linked from
the Macaulay Library as the report links its media; Parametric Living, its
axonometric (`living_axo.png`), and Dove Habitat, an exploded perch mount
(`split-ph1.webp`), each set on white at 3:2 and kept in
`web/portfolio/site/assets/covers/`. *Why:* the owner's call — any graphic
from the project, for now. *Replaces:* placeholder covers (below), on the
front page only; the academic site's own index keeps its placeholders.

## 2026-10-20 — Every tile the same size

**A work list's tiles are all one size, whatever the number in a row**: a
third of the page, or 300px if a third is narrower. A row of two or of one
leaves the rest of its line empty. *Why:* the owner's call — the bird
projects' two tiles, and Parametric Living's one, were larger than the
academic projects'. *Replaces:* `auto-fit`, under which two tiles took half
the page each, and the rule that kept a tile alone in its list a third
wide (below), which this covers.

## 2026-10-20 — Parametric Living has a row of its own

**The portfolio's Work section opens with a row holding one tile, Parametric
Living, linking https://parametric-living.onrender.com/ in a new tab**,
above the academic projects. The site is built from the private
`parametric_living`, outside this family; the tile links its address and
nothing else — its repository and its Render service are left as they are,
and the repository is not linked (`AGENTS.md`, rule 4). *Why:* the owner's
call. *Replaces:* nothing; it adds a row.

**A tile alone in its list keeps a tile's width**, a third of the row, in
`hark.css`; on a phone, the whole width. *Why:* alone, a tile spread across
the page, its cover about 1345 x 900.

## 2026-10-20 — Dove Habitat is a project site, with a tile

**Dove Habitat moves to its own public repository, `hark_dove_habitat`, and
its own Render site, `hark-dove-habitat` (https://hark-dove-habitat.onrender.com/),
with a tile on the portfolio.** It was made from the private `dove_habitat`
as it stood at `e4db1c7` — the page built to the standard, before it was
made to stand alone — with a fresh history; that repository is archived as
`dove_habitat_archive`, and the old `dove-habitat` service only redirects,
path and all. The model, the STLs and the PDFs stay on disk in its
`source/`, out of git, and the page no longer offers the PDF. *Why:* the
owner's call. *Replaces:* "The birding report links the Dove Habitat site"
(below), in so far as the site stood alone and was linked from nowhere else;
the birding report's Reference link stays, at the new address.

**A project site is not one of the family.** Its running head and its site
links lead home, to the portfolio, and nowhere else; it still links the
shared stylesheet and the standards. The family — Portfolio, Academic,
Birding, Resume — and every other page's site links are unchanged.
*Why:* the owner's call: a project's site is reached from its tile, and
leads back to the portfolio.

**The portfolio's tiles open their projects in a new tab.** Every tile's
cover, title and address carry `target="_blank" rel="noopener noreferrer"`.
The running head, the site links and Elsewhere stay in the same tab.
*Why:* the owner's call; the front page stays where the reader left it.
*Replaces:* same-tab links from the tiles ("Links between the sites are
absolute and open in the same tab", below).

**The Work section is two rows**: the academic projects, three across, then
the bird projects — the birding report and Dove Habitat — two across. Each
row is its own `.work-list`; the standard spaces one list after another as
it spaces two rows within one. *Replaces:* the one list of four tiles.

## 2026-10-20 — Four repositories, four sites

**The academic projects, the birding report and the resume are their own
repositories and their own sites.** `hark_academic`, `hark_birding` and
`hark_resume` hold what was `web/academic`, `web/birds` and `web/resume`
here, as it stood at b1008cc, with fresh histories; each is a Render static
site on its free `onrender.com` address (`hark-academic`, `hark-birding`,
`hark-resume`). This repository, renamed `hark_web`, keeps the portfolio,
the standard, and the planning and wiki for all four. *Why:* the user's
call — each body of work in a repository of its own. *Replaces:* "One
domain, with paths" (2026-10-19, below), and the monorepo's single deploy.

**Built from this repository, never from the archives.** The new
repositories were made from what was here, not from the earlier
`hark_birding` and `hark_resume`. Those, and every other archived `hark_*`
repository, were renamed `<name>_archive` (unarchived for the rename, then
archived again) so the names were free.

**Still one stylesheet.** `web/standards/site/hark.css` stays here, served
at `https://felipeharker.org/standards/hark.css`. The academic and resume
pages link it by that full address; the birding app fetches it at build time
instead of copying it from a sibling folder. *Why:* one standard with no
copies, as before. *The cost:* the other sites show the standard as it is
deployed, without the fingerprint `hark-site`'s build adds (so for a few
minutes after a deploy they may get the last one), and the birding report
only after its next build, whose fetch is the one thing it downloads
besides its packages.

**Links between the sites are absolute and open in the same tab.** The
running heads, the site links and the portfolio's tiles point at the
`onrender.com` addresses directly, not at a forwarding address, so a link
never takes an extra hop. *Replaces:* root-relative links between parts.

**The old addresses redirect, path and all.** `hark-site` sends
`/academic/*`, `/birds/*` and `/resume/*` to the same path on the new
sites; birds.felipeharker.org and resume-site-0rfl.onrender.com redirect
straight to the new sites; resume.felipeharker.org and a new
academic.felipeharker.org are Porkbun URL forwarding to their front pages.
*Why:* nothing that linked the old paths breaks, and no custom domain is
added on Render.

## 2026-10-20 — The birding report links the Dove Habitat site

**The Dove Habitat site, dove-habitat.onrender.com, is linked from the
birding report's Reference section, and from nowhere else on
felipeharker.org.** The link is `SITE_LINKS.doveHabitat` in the birding
app's `siteConfig.ts` and opens in a new tab, like every off-site link.
*Why:* the owner's call. The cage accessory system is its own project, with
its own site, repository and design; the birding report is where a reader
of this site would look for it. The Dove Habitat site links nothing back: it
has no running head, no site links and no link to the standards, and it
carries its own stylesheet. *Replaces:* nothing; it adds one link.

## 2026-10-20 — Placeholder covers, for now

**Every tile shows a placeholder block instead of a cover**, on the front
page and on `/academic/`: a `.work-cover-placeholder` naming the project,
like the birding report's. *Why:* the owner's call, for now. The cover files
stay in `web/academic/site/assets/covers/`, so bringing one back is its
`<img>` alone. *Replaces:* the three academic covers, on both pages.

## 2026-10-20 — A tile per academic project on the front page

**Each academic project has its own tile on the portfolio**, linking its
page under `/academic/projects/`, beside the birding report's. *Why:* one
tile for all of them hid the projects behind a page that only listed them;
now each one is seen, and reached, from the front page. `/academic/` stays,
as their index. *Replaces:* the single Academic Projects row, and "a row for
each body of work" (One repository, below).

**The front page shows each project's own cover**, root-relative from
`/academic/assets/covers/`. *Why:* one file per cover, so the two pages
cannot show different ones. *Replaces:* `academic-projects.jpg` in the
portfolio, a copy of Living Outside the Box's cover.

## 2026-10-19 — Stylesheet links carry a fingerprint

**`tools/build.mjs` adds a hash of each stylesheet to every static page's
link to it** (`/standards/hark.css?v=3e228ce5fe`). *Why:* Render's CDN caches
each file for up to five minutes, so just after the minimal redesign went
live a phone got the new pages with the old `hark.css`. A changed stylesheet
now has a new address. The source pages keep the plain link, which is what
`tools/check.mjs` and the local server expect. *Replaces:* "nothing is
transformed" in the build.

## 2026-10-19 — No build downloads a font

**The birding app loads its fonts with a `<link>`, like every other page.**
*Why:* `next/font/google` downloaded Inter and IBM Plex Mono during
`next build`, and on Render that step failed (a Turbopack bug in resolving
the downloaded files), so a merge to `main` did not deploy. A build now
fetches nothing it does not have. *Replaces:* `next/font` in the birding
app, and the `--font-sans` / `--font-mono-face` variables it defined.

## 2026-10-19 — A minimal standard

**The standard becomes an index in ink on white.** Every page is laid on
one grid of two columns — bracketed labels on the left, everything a reader
reads from the middle of the page — with a very large page title in
capitals and small type for the rest. *Why:* a more minimal design, after
two references: a portfolio laid out on a two-column grid with tiny
bracketed labels and very large type, and a black-and-white presentation
deck. *Replaces:* the centred masthead, the 1000px centred column and the
section heading set as a 23px title. "Front pages centre, records align
left" goes with them: nothing is centred, and `.masthead--left` is gone.

**No colour.** The accent is ink (`#111111`); a link is told apart by its
underline, its hover or its place. The accent stays a token, so the deep red
`#7c1405` comes back by setting `--color-accent` alone. *Replaces:* the deep
red as the one accent, and the warm greys.

**Square and unboxed.** No radius anywhere, no border around a cover or a
plate, an underline for a text input. Covers are shown in greys until their
tile is hovered; plates — the work itself — always in colour.

**A running head on every page.** The owner's name and a link to every part
of the site, at the top of every page, as well as in the colophon at the
foot. *Why:* the site links were only at the foot of the page, after the
whole of the birding report. *Replaces:* the birding report's own nav bar on
its interior pages. `tools/check.mjs` checks the running head as it checks
the colophon.

**The work list becomes tiles.** Cover over facts, as many across as fit,
instead of one large cover beside its facts per row, so a page of projects
shows them all at once.

## 2026-10-19 — The wiki is a copy of `wiki/`

**The GitHub wiki is published from `wiki/`, never edited on GitHub.**
`.github/workflows/wiki.yml` runs `tools/wiki.mjs` on every push to `main`
that changes `wiki/`; it rewrites the links for the wiki and replaces every
page there. *Why:* a guide changes in the same commit as the thing it
describes (`AGENTS.md`, rule 13), and the wiki is a separate git repository
that no commit here can touch. Keeping the pages here, and the wiki as their
copy, keeps one source. *Replaces:* pushing `wiki/` to the wiki by hand.

## 2026-10-19 — resume.felipeharker.org

**resume.felipeharker.org forwards to `/resume/`, through Porkbun.**
Porkbun's free URL forwarding sends it to `https://felipeharker.org/resume/`
with a permanent (301) redirect, over HTTP and HTTPS. *Why:* the resume was
the one redirect with only an `onrender.com` address; this gives it a short
one on the site's own domain at no cost and with no change to Render, where
a custom domain beyond the Hobby plan's two costs $0.25 a month. It is a
redirect, not a site, so "One domain, with paths" still holds.
`resume-site-0rfl.onrender.com` keeps redirecting, for old links.
*Replaces:* nothing; it adds an address.

## 2026-10-19 — The old system repositories, archived

**`hark_system` is archived.** Its web standard already lives here; its
Rhino / Grasshopper and repository standards went to
`parametric_living_standards`, in the separate parametric workspace. Its
pull request handing the web styles to this repository was closed without
merging. *Why:* each standard now lives with the work it governs, and
nothing reads `hark_system`. *Replaces:* "the rest of the CODEBASE
standards stay in `hark_system`" (One repository, below).

**Third-party material stays on disk, out of git.** It goes in a part's
`source/` or the birding report's `notebook/`, both ignored. *Why:* the
`hark_references` repository meant for it was never used, and is archived.
*Replaces:* `hark_references` as its home.

## 2026-10-19 — The open questions, settled

**The resume carries no phone number and no referees' email addresses.**
The contact line is the city and an email address; each reference is a name
and a role. *Why:* the repository and the site are public, and those details
are private. *Replaces:* the phone number in the contact line and an email
address under each referee.

**Alexandria stays out of the portfolio, and the PDFs out of the
repository.** Both entries below stand, unchanged; neither comes back now.

**The birding report shows the eBird exports exactly as they are.** Every
location name — "Home (private)" and those named by an address included —
every map pin and every field is published as eBird exports it. Nothing is
renamed, hidden or filtered, in eBird or at build time. *Why:* the report is
the eBird record, shared as it is. It is the one exception to "no street
address" (`AGENTS.md`, rule 3).

## 2026-10-19 — One repository

**The `hark` folder becomes one repository.** The portfolio, the birding
report and the resume — the three folders in `hark` — are organised into one
repository with the academic projects and the web standard, under `web/`. The
repository root holds the tools, the wiki and the planning. *Why:* one person
maintains five parts that share one design and link to each other. Separate
repositories bought no isolation and cost a copy of the stylesheet in each, a
sync to keep the copies in step, and five commits for one change to the
standard. *Replaces:* `hark_portfolio`, `hark_resume` and `hark_birding`,
which are archived.

**Built from the folder, as a new repository.** The content is what was in
the `hark` folder, standardised and reorganised, plus the tools and docs made
for it. Work that existed only elsewhere — unmerged branches and later
commits in the old repositories, and other CODEBASE repositories — is not
brought in. The history starts fresh; the old repositories keep theirs.

**Public.** *Why:* nothing in it is private once the street address is taken
out of the resume's Markdown copy, and the birding notebook (personal notes,
third-party field guides) stays on disk, out of git. Every other CODEBASE
repository stays private, so no page links one.

**One domain, with paths.** `/` portfolio, `/academic/`, `/birds/`,
`/resume/`, `/standards/`, all from one Render static site. *Why:* one
deploy, no DNS record per site, and links between parts that are just paths.
birds.felipeharker.org and resume-site-0rfl.onrender.com redirect to their
paths. *Replaces:* those addresses as separate sites, and the planned
academic site on its own `onrender.com` address.

**The academic projects are their own part.** `/academic/` holds the three
University of Houston projects that were pages of the portfolio. *Why:* the
portfolio becomes the front page — a row for each body of work, About, and
how to get in touch — with no pages of its own.

**Alexandria is out of the portfolio, for now.** Its row and links are
removed. *Why:* it has its own site and will be linked from there when it
returns.

**PDFs are out of the repository, for now.** Board sets are ignored (`*.pdf`)
and every link to one is removed; the files stay on disk in
`web/academic/source/`. *Why:* they were most of the repository's size, and
nothing on the site depends on them.

**The web standard lives here, as one stylesheet with no copies.**
`web/standards/site/hark.css`, linked by every page at `/standards/hark.css`,
with docs, a specimen page and `tools/check.mjs`. The birding app copies it
in at build time. *Why:* the standard and the pages it governs change
together, in one commit. It was built from the three sites' own stylesheets:
the components they shared became one set (masthead, work list, entries,
plates, definition grid, disclosures, controls, colophon); four names for the
label/value grid became `.facts`; three separator classes became `.sep`; two
back links became `.backlink`. *Replaces:* the copy of the tokens in each
site, and the birding report's `/design-standards` page. The rest of the
CODEBASE standards stay in `hark_system`.

**Links between parts open in the same tab.** Root-relative, same tab; links
to anyone else open a new tab. *Why:* it is one site, and moving around it is
navigation.
