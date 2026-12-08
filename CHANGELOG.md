# Changelog

All notable changes to this repository are documented here.
Format based on Keep a Changelog (keepachangelog.com).

## [Unreleased]
### Added
- "Flock Cameras in Easton, MD" page at `/flock-cameras-easton-md/`
  (camera locations, the Axon trial, open questions, what the Town has
  said, timeline). It replaces the never-published `local-status` page,
  whose old path now redirects here, and is in the main menu as
  "Easton's Cameras" and first in llms.txt.
- Home page kicker ("Flock license plate cameras in Easton, MD", from a
  new `kicker` front matter param) and a local opening paragraph linking
  to the new page.
- `X-Robots-Tag: noindex` on `.txt` files so Google indexes the HTML
  pages rather than their plain-text copies.
- schema.org structured data (JSON-LD) in every page head: Organization
  and WebSite for the campaign, plus Article for each update. Updates
  now use `og:type` article, and pages carry `og:site_name`/`og:locale`.
- `/llms.txt` (llmstxt.org), generated on every build from
  `themes/deflock/layouts/index.llms.txt` via a new `LLMS` output format
  on the home page. It describes the campaign and lists key pages, every
  published update (with summaries), Easton officials from
  `data/council.yaml`, and community links. Links point at each page's
  plain-text `index.txt` rendition, and drafts are excluded automatically.
- Added a `summary` to the Talbot County Council survey results post so
  its listing (and llms.txt entry) isn't an auto-truncated excerpt.
### Changed
- Site tagline and description now say "Easton, MD", matching how people
  search (e.g. "flock easton md"); the tagline is the home page title.

## [2026-11-07]
### Fixed
- Removed a committed Emacs autosave file
  (`content/updates/candidate-survey/#index.md#`), which Hugo was
  publishing as a static resource inside the post bundle, and added editor
  autosave/backup patterns (`#*#`, `.#*`, `*~`) to `.gitignore`.
- The `updates` archetype now defaults to `draft: false`, matching
  `archetypes/default.org`, so new posts don't get left out of the build
  by accident.
- Updated the GitHub Pages workflow comment, which still described the
  Cloudflare deploy as upcoming, and filled in the ARCHITECTURE.md
  maintainer.

## [2026-08-01]
### Added
- Added a new "How Bad Does It Have to Get?" update post. Same authoring
  slip as the previous post: it used `_index.md` (branch bundle) instead
  of `index.md` (leaf bundle), which would have hidden it from the
  updates listing — renamed to fix.

## [2026-07-31]
### Added
- Added a new "Line of Sight" update post about camera placement near
  Lowe's. Fixed as authored: it used `_index.md` (branch bundle) instead
  of `index.md` (leaf bundle), which would have made it its own section
  and hidden it from the updates listing; also had `draft: true`, which
  would have excluded it from the build entirely. Also downsized the 7
  source photos from full-resolution phone originals (~25MB total) to
  a 1600px max dimension at quality 82 (~2.2MB total).

### Added
- Added a YouTube nav link (external). `nav.html` didn't distinguish
  external (`url:`) from internal (`pageRef:`) menu entries the way
  `footer.html` already did — fixed the same gap there too, so external
  links get the raw URL and `target="_blank"` instead of being run
  through `relLangURL`.

### Added
- Added a new Atlanta clearance-rates story to the home page news list.
- Gave "In the news" a stable `#news` anchor id (`## In the news {#news}`)
  instead of the auto-generated `#in-the-news` slug, so it can be linked
  to directly. Required enabling Goldmark's heading-attribute parser
  (`markup.goldmark.parser.attribute.title` in `hugo.yaml`).

## [2026-07-30]
### Added
- Added a secondary "Join the Discord" button beside the home page's
  "Take action" CTA, moved up to sit right below the hero/scan-panel
  (previously the CTA sat at the very bottom of the page, after all body
  copy and the news list).

### Fixed
- `.prose-site a`'s underline styling had higher CSS specificity than
  `.btn-primary`/`.btn-secondary`'s own `no-underline`, so both buttons
  were getting underlined text — invisible on the red primary button
  (white-on-red) but visible on the light secondary button. Excluded
  both button classes from the prose link-underline rule.

### Changed
- Removed the "What gets logged · no warrant required" eyebrow from the
  home page hero.

### Fixed
- `.txt` pages served without a charset in `Content-Type`, so browsers
  guessed Latin-1 and displayed smart quotes/em dashes as mojibake — the
  underlying file bytes were correct UTF-8 the whole time. Added a
  `/*.txt` rule to `static/_headers` forcing `charset=utf-8`.

### Fixed
- Fixed `wrangler.toml` for Cloudflare Pages deployment (corrected the
  project name, removed an unsupported config key). See `ARCHITECTURE.md`
  § 9 for deployment configuration notes.

### Added
- Added `/consent-withdrawn/` (Declaration-of-Independence-framed essay on
  consent of the governed) to nav, after The Ordinance. Caught and fixed
  the same missing-`layout: single` bug documented in `ARCHITECTURE.md`
  § 5 before it shipped — checked for it this time instead of finding out
  after the fact.

### Removed
- Removed the public `/changelog/` feature entirely: it was a
  misinterpretation of what this site needed — meant to be dev/engineering
  only (this file), never a public content section. Deleted
  `content/changelog/`, the `changelog-entry` archetype, the changelog
  branch in `list.html`, the now-dead type-badge logic and CSS
  (`badge`/`badge-correction`/`badge-update`/`badge-addition`) in
  `single.html`/`main.css`, and the `permalinks.changelog` entry in
  `hugo.yaml`. `ARCHITECTURE.md` § 10 rewritten to document this decision
  so it doesn't get reintroduced by accident.

### Fixed
- `_headers` and `_redirects` lived at the repo root, but Hugo only copies
  `static/*` into the build output — they were never actually reaching
  `public/`, so none of the security headers or redirects were live on
  any deployment, ever. Moved both into `static/`. Confirmed they now
  appear in `public/` after a build.

### Added
- Added `wrangler.toml` for Cloudflare Pages deployment via the Wrangler
  CLI (`wrangler pages deploy public`), as an alternative to the
  dashboard-configured Git integration documented in `ARCHITECTURE.md`
  § 9 — both are now documented there.
- Added `/the-ordinance/` (draft ALPR ban ordinance text, plus PDF/ODT
  downloads) and added it to the nav after Liberty. Its `_index.md`
  originally lacked `layout: single`, so it silently rendered through
  `list.html`'s generic fallback (no eyebrow, wrong heading scale) instead
  of `single.html` — same class of bug as any top-level article page
  missing that front matter field; documented in `ARCHITECTURE.md` § 5 so
  it's checked first next time a new page looks slightly off. Deleted a
  stray `.org` source file that Hugo had auto-published as a garbled
  duplicate page (Hugo treats `.org` as a content format).
- Enabled a plain-text (`.txt`) rendition of every page site-wide: new
  `TXT` output format (`config/_default/hugo.yaml`), rendered by
  `single.txt.txt` / `list.txt.txt` using `.Plain | htmlUnescape` (the
  `htmlUnescape` matters — `.Plain` leaves Goldmark's smart-quote HTML
  entities undecoded otherwise). Linked as "TXT ↗" next to each page's
  other metadata/options in the header, not as a separate bottom link.
- Nav now uses literal `|` separators between items
  (`themes/deflock/layouts/partials/nav.html`).
- Fixed a real Discord invite mismatch: `params.yaml` had
  `discord.gg/qvJ8Mja4z`, a site-launch update post hardcoded a different
  `discord.gg/8ZKSaGc4B`. Confirmed the latter is correct; updated
  `params.yaml` and switched the update post to the `community-link`
  shortcode instead of a hardcoded URL, so there's one source of truth.

## [2026-07-29]
### Added
- Added `LICENSE` (MIT) at the repo root. Footer now links to it and to
  the GitHub repo (`config/_default/menus.yaml`, footer menu); external
  footer links open in a new tab. `footer.html` now distinguishes
  external (`url:`) from internal (`pageRef:`) menu entries so absolute
  GitHub URLs aren't run through `relLangURL`.
- Added `README.md`: explicitly invites forking/copying/modifying for
  other towns' anti-ALPR campaigns, ties that back to the MIT license,
  and documents local dev/build commands.

### Fixed
- Nav wordmark linked to `{{ "/" | relURL }}`, which — unlike every other
  link on the site, all resolved through Hugo's menu/page system — doesn't
  get the baseURL's subpath prepended. Harmless on the real domain (no
  subpath), but on the GitHub Pages preview it sent the logo link to
  `simulacra10.github.io/` instead of `.../gettheflockouttahere.org/`.
  Fixed with `.Site.Home.RelPermalink`, the correct way to link home.

### Fixed
- `.page-hero img` on the Liberty essay: removed the grayscale filter per
  feedback (full color now), and replaced `object-position: top` with
  `center 30%`. The source portrait has a lot of headroom above the head;
  `top` cropped on blank background and cut off the chin — worst on short
  viewports (~700px tall), where it cut through the eyes entirely.
  Verified across mobile, short-desktop, and tall-desktop heights.
- `object-position: center 30%` still wasn't right on normal-height desktop
  (cropped his hairline) — root cause was `h-[Nvh]` sizing the hero off
  *viewport height*, so the same crop percentage landed differently on
  every window size. Switched to a fixed `aspect-[3/4] sm:aspect-[16/9]`
  (driven by container width, which is far more constrained) so the crop
  is deterministic, then tuned `object-position` once against that.
  Verified identical framing at 900px, 700px, and 500px viewport heights
  at the same width, plus mobile.

### Changed
- Redesigned rendering of `/liberty-is-not-the-price-of-safety/` as a proper
  broadside/pamphlet page rather than plain prose:
  - `.page-hero`/`.hero-quote` CSS added (`main.css`) — these classes were
    already in the page's markdown but were never styled, so the Franklin
    portrait and pull-quote rendered as plain unstyled elements. Portrait
    gets a duotone (grayscale) treatment; the quote gets a dark ink panel
    with an oversized decorative quotation mark and mono attribution.
  - Added a `.proclamation` component for the page's closing call to
    action, using the same dark-panel "voice" as the hero quote so
    Franklin's historical judgment and the present-day ask visually rhyme.
  - `.prose-site` headings had no type scale at all (Tailwind's preflight
    normalizes every heading to the same size), so h1/h2/h3 were visually
    identical — fixed with real sizes and a top-rule divider on h2 for part
    breaks. Also styled bare `<blockquote>` (previously invisible).
  - Fixed heading levels in the content itself: the page had four H1s (the
    template's own title plus three `#` part-dividers in the body) — the
    three body dividers are now `##`, and their `##` subheads are now
    `###`, giving one clean two-tier structure under the page's real H1.
  - `single.html`'s type badge (correction/update/addition, meant only for
    changelog entries) was firing for *any* page with a Hugo `type` front
    matter value, rendering a meaningless "PAGE" badge here. Scoped it to
    `.Section == "changelog"`. Added an eyebrow label ("A PAMPHLET FOR
    EASTON") for this page.

### Added
- Added `/liberty-is-not-the-price-of-safety/` (new page bundle with hero
  image) to the main nav, right after "What is Flock?"
  (`config/_default/menus.yaml`).

## [2026-07-28]
### Changed
- Disabled `/local-status/` rather than deleting it: added
  `_build: {render: false, list: false}` to `content/local-status/_index.md`
  so it produces no page, no sitemap entry, and 404s even by direct URL,
  while keeping the source in the repo for a future re-enable. Removed it
  from the nav (`config/_default/menus.yaml`) and its eyebrow-label entry
  in `single.html`. No other page linked to it.

### Removed
- Eliminated Session as a community channel: dropped the "Join on Session"
  button from `/take-action/`, the `session_url` param, the FAQ mention,
  and simplified the `community-link` shortcode to Discord-only (no more
  `platform` param). Updated `ARCHITECTURE.md` accordingly. Set the real
  Discord invite (`discord_url`) at the same time.

### Added
- Appended an "In the news" section to the home page, sourced from
  `drafts/index.org` — ten Flock Safety news links as plain paragraphs (no
  list markers, per explicit preference).

### Fixed
- `.prose-site` had no list-marker styles at all — Tailwind's preflight
  strips default `ol`/`ul` markers, and nothing re-enabled them, so any
  numbered or bulleted list in page content (e.g. the capture-field list on
  `/what-is-flock/`) silently rendered with no visible markers. Added
  `list-decimal`/`list-disc` rules in `main.css`.

### Changed
- Moved `About` from footer-only into the main nav. Removed `Changelog`
  from the footer (`config/_default/menus.yaml`); the page itself is
  untouched and still reachable via in-content links (home, About, FAQ).
  Updated the corresponding rule in `ARCHITECTURE.md` § 9.2.

### Changed
- Swept remaining "proposed"/"considering" framing left over from the
  original site (which treated Flock cameras as a pending decision) and
  replaced it with the current facts: two cameras already installed in
  Easton, campaign goal is removal plus a ban ordinance. Updated home page
  `description`, `local-status/` (which previously said "no confirmed
  contract" — no longer accurate), `about/`, `what-is-flock/`,
  `take-action/`, and the site-launch update's `summary`.

### Removed
- Deleted `/costs/` and `/legal/` sections as no longer relevant to the
  campaign: `content/costs/`, `content/legal/`, `data/costs.yaml`,
  `data/legal_refs.yaml`, and the `legal-ref`/`stat-card`/`stat-grid`
  shortcodes and `stat-card` partial that only existed to render them.
  Removed both from nav (`config/_default/menus.yaml`) and from the
  per-section eyebrow lookup (`single.html`). Fixed the resulting dead
  links in `/faq/`, `/what-is-flock/`, and the site-launch update post.
  The existing public changelog entry about a `/costs/` correction is left
  in place as historical record, per this site's own "entries are never
  deleted" policy.

### Fixed
- The homepage hero's "scan panel" originally presented invented specifics
  (a fabricated 99.7% read-confidence figure, a joke plate read, "RETENTION:
  UNDISCLOSED" stated as fact) captioned "Not a mockup" — an unsourced claim
  of literal accuracy on a site whose stated policy is that every factual
  claim is sourced. Rewrote it as explicitly illustrative: bracketed
  placeholder values, a "Specimen" stamp, and a caption that says so
  outright and points to `/costs/` and `/legal/` for what's actually
  confirmed.

### Changed
- Redesigned the visual system around an "evidence dossier" concept built
  from the subject's own materials: ALPR capture overlays, DMV citation
  tickets, and the Maryland license plate. New palette (plate-white ground,
  ink text, hotlist red accent, citation amber, scanner green reserved for
  the dark capture panel) and type system (Overpass display/UI, Overpass
  Mono for data/timestamps, system serif for long-form reading) in
  `tailwind.config.js` / `assets/css/main.css`.
- Added a signature hero element on `/`: a dark "scan panel" showing the
  exact field set a Flock camera logs per vehicle, per pass — makes the
  abstract capture concrete before a word of body copy is read.
- Added per-section "eyebrow" labels (BUDGET RECORD, CITATION INDEX, ...)
  naming what kind of record each page is, driven from `single.html` /
  `list.html`, no per-page front matter needed.
- Restyled cards (stat-card, legal-ref), badges (changelog type tags),
  buttons (primary/secondary), and the council table around the same
  ticket/plate motif (bolt-hole card corners, dashed ticket-stub badges).
- Added a skip-to-content link and visible focus outline (`baseof.html`,
  `main.css`) as part of the redesign's accessibility floor.

### Fixed
- `legal-ref` shortcode rendered an `<a>` as its root element wrapping
  nested `<p>` tags; when multiple calls appeared with no blank line
  between them (as on `/legal/`), Goldmark merged them into one Markdown
  paragraph, producing invalid nested-`<p>` HTML that browsers silently
  mangled into fragmented, broken-looking cards. This predates today's
  redesign — the new bolt-corner card styling just made it visible. Fixed
  by making the card root a `<div>` (a tag Goldmark's HTML-block parser
  recognizes) with the real link stretched over it via `::after`, and by
  adding blank lines between calls in `content/legal/_index.md`.

### Added
- Filled in `data/council.yaml` with current Town of Easton officials
  (Mayor, Council President, four ward councilmembers) on `/take-action/`.

### Removed
- Deleted superseded logo drafts `static/images/image.jpg` and
  `static/images/flock1.jpg`, unused anywhere in the site.

### Changed
- Extracted all presentational code into a local Hugo theme at
  `themes/deflock/`: layouts, partials, shortcodes, archetypes, and the
  Tailwind config/CSS entry point. Site config now sets `theme: deflock`.
  Content, data, and site config remain at the repo root.
- Updated `package.json` build:css to invoke Tailwind against the theme's
  config and CSS source, still outputting to root `static/css/main.css`.
- Replaced the logo with the new design, named
  `static/images/DeFlockEaston-v2.{jpg,png,svg,webm}`, added a cropped
  square mark (`static/images/DeFlockEaston-v2-mark.png`) as the favicon
  source, and regenerated `static/favicon.ico` from it. Hero image
  (`themes/deflock/layouts/_default/list.html`) and `social_image`
  (`config/_default/params.yaml`) updated to match.
- Removed the logo image from the nav bar (text wordmark only); the mark
  file is kept only as the favicon source.
- Primary domain changed to `gettheflockouttahere.org`; `deflockeaston.org`
  becomes a secondary domain that redirects to it. Updated `baseURL` and
  `static/robots.txt` accordingly.
- Added the full logo as a hero image on the home page.

## [2026-07-27]
### Added
- Initial Hugo scaffold per ARCHITECTURE.md: config, content sections,
  data files, layouts/partials/shortcodes.
- Tailwind CSS build step (`npm run build:css`).
- `legal-ref`, `stat-card`, `stat-grid`, and `council-table` shortcodes,
  and `data/legal_refs.yaml`, `data/costs.yaml`, `data/council.yaml`.
- `community-link` shortcode for Discord/Session links on `/take-action/`.
- Public `/changelog/` section and repository `CHANGELOG.md`.
- `_headers` and `_redirects` for Cloudflare Pages.
