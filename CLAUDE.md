# Jared Owen Animations Website

Rebuild of [jaredowen3d.com](https://www.jaredowen3d.com/) — moved off Wix to a static site so Jared has more control and flexibility. **Cutover is done: this repo is what serves jaredowen3d.com.** Wix is out of the picture.

The folder lives in a shared Dropbox so Jared can see and contribute as the site evolves. Treat changes as visible to a second collaborator (Jared), not just to Kevin.

## Tech stack

Plain static site. **No build step**, no framework, no package manager.

- Vanilla HTML5 + inline `<style>` + inline `<script>` per page
- Google Fonts: **Inter Tight** (400–900) — loaded via `<link>` in each `<head>`
- That's it — no Tailwind, React, Vue, etc. The site works with the file system as the source of truth.

## File layout

```
.
├── index.html              Welcome — full-bleed hero video, stats, latest videos rail
├── about.html              About — bio, headshot, press mentions
├── learn-blender.html      Learn Blender — resource cards + "other YouTube channels" grid. NOT in the nav; reached from the CTA at the bottom of about.html
├── support.html            Support — Patreon CTA, supporter list, PayPal + YouTube CTAs
├── reel.html               Hidden, noindex — hero video alone, looping, with a play/scrub/full-screen strip, for showing on a phone at events (jaredowen3d.com/reel). Not linked anywhere
├── reel.webmanifest        Home-screen settings for reel.html only (opens full-screen landscape). No other page links it
├── assets/
│   ├── logo.png            Channel wordmark (teal "JaredOwen Animations") — used by all 4 pages
│   ├── favicon.jpg         JO book/rocket logo, 192px — favicon + apple-touch-icon on all 4 pages (from Wix CDN)
│   ├── youtube-logo.png    YouTube wordmark — used as nav button on all 4 pages
│   ├── jared-headshot.jpg  Used on about.html
│   ├── hero-loop.mp4       720p H.264, ~3.5 MB, 30s — homepage hero (two-pass, 950 kbps)
│   ├── hero-poster.jpg     Poster fallback for the hero video
│   ├── hero-captions.vtt   Empty WebVTT — satisfies a11y linter for muted decorative video
│   └── hero-descriptions.vtt   Empty WebVTT — same reason
├── _redirects              Cloudflare short links (e.g. /store → store.jaredowen3d.com). Cloudflare-only; GitHub Pages ignores it
├── stats.json              Live YouTube channel stats — written by the update-stats Action
├── videos.json             Latest 3 long-form videos — written by the update-videos Action
├── .github/
│   ├── workflows/
│   │   ├── update-stats.yml    Cron every 6h at :17 — refreshes stats.json
│   │   └── update-videos.yml   Cron daily at 04:23 UTC — refreshes videos.json
│   └── scripts/
│       ├── fetch-stats.mjs     YouTube Data API channels.list → stats.json
│       └── fetch-videos.mjs    channels → uploads playlist → videos.list (durations) → videos.json, filtering Shorts (≤180s) from a pool of 20
├── docs/
│   ├── web-presence-research.md   2026-09-12 sweep of every page that references Jared or his videos — press, podcasts, Wikipedia citations, profiles, non-English coverage. Check here before adding press links or social icons
│   ├── store.md                   The Fourthwall store's open to-dos, how it connects to Search Console / Google Analytics / the YouTube merch shelf, things never to do, and the merch-shelf reconnect steps. **Start here for any store work**
│   └── store-launch-checklist.md  Fourthwall go-live checklist (written 2026-10-12). Historical now: the store is live and the November launch problems are resolved
├── README.md               User-facing project description + deploy steps
└── CLAUDE.md               This file
```

Each HTML page is self-contained: it includes its own `<style>` block and (where needed) its own `<script>` block. There is no shared `styles.css` or `scripts.js` — those existed in the original prototype and were removed during the cleanup pass.

## Design system

The chosen direction (after evaluating four mockups: A Light, B Dark, B2 Light Blue, C Editorial) is **B2 — Light Blue**: full-bleed cinematic hero video, deep navy banner, blue/white throughout.

CSS custom properties (consistent across all four pages):

```css
--paper:        #ffffff;   /* page bg */
--surface:      #f7fbff;   /* alt section bg */
--ink:          #0e1e3f;   /* deep navy — also banner bg */
--ink-soft:     #4b587a;   /* secondary text */
--line:         #e6ebf2;   /* hairline borders */
--accent:       #2758c4;   /* brand blue (links, primary buttons, etc.) */
--accent-hover: #1d4aa8;
--accent-soft:  #eaf0fc;   /* tinted backgrounds */
```

Brand-specific accent colors (only on support.html):
- `--patreon: #ff424d`
- `--paypal:  #003087`

### Hero treatment (homepage only)

- Video plays at **100% opacity** — never fade the video itself.
- Subtle bottom-vignette gradient `linear-gradient(180deg, transparent 35%, rgba(10, 22, 50, 0.55))` darkens *only the lower band* so white headline text stays readable. This was a deliberate concession to readability while honoring "no opacity on the background video."
- Headline is white text overlaid directly on the video (no card). The accent in the headline is a lighter sky blue (`#8fb6ff`), not the brand `--accent`, because the deeper blue disappears against bright video frames.
- Eyebrow chip has a translucent dark pill backdrop for the same reason.

### Topbar (all four pages)

- Navy `--ink` background, white text, sticky
- Layout is a **3-column grid** (`1fr auto 1fr`) so the nav sits truly centered between the logo (left) and the YouTube button (right) — replicates the Wix homepage header
- Logo at `3.5rem` height (`2.6rem` on mobile), native colors (NOT filtered to white) — matches Wix
- YouTube button is a sibling of `<nav>`, not inside it — needed so it can occupy its own grid column. CSS selector is `.yt-btn`, not `.nav .yt-btn`
- Right-side YouTube button is the **YouTube wordmark image** in a transparent pill (hover gives a subtle white tint backdrop)
- Active page highlighted with `background: #1f3463;` via `.active` class
- The nav carries four links: Welcome, About, Support, and **Store**. (Learn Blender was dropped from the nav on 2026-09-12 — the page still exists and is linked from a "Do you want to learn Blender?" CTA at the bottom of about.html.) Store is the only *external* one — it points straight at `https://store.jaredowen3d.com/` (Fourthwall), so it never gets `.active` and it doesn't depend on any host-level redirect
- Mobile (`max-width: 900px`): the desktop `.nav` link row is hidden and a hamburger button (`.menu-btn`) appears next to the YouTube button. Tapping it toggles `.is-open` on the topbar, which reveals `.mobile-nav` (a dropdown panel below the row, also rendered into the same `<header class="topbar">`) and animates the three bars into an X via CSS. A small inline script wires the click handler and Escape-to-close. There are now two `<nav>` landmarks per page (`.nav aria-label="Primary"`, `.mobile-nav aria-label="Site navigation"`) — keep both in sync when adding or renaming links

### Inner pages (about / learn-blender / support)

- Same topbar
- A **page-head band** with `--ink` bg, blue `--accent` 4px bottom border, an uppercase blue-tinted `.crumb` label, big bold `<h1>`, and a `.subhead` paragraph
- Content sections alternate `--paper` and `--surface` backgrounds for rhythm

## Conventions

- **Inline CSS/JS per page**, accepting some duplication, until/unless maintenance becomes painful — at which point we extract a shared `styles.css`. We're not there yet.
- **Every text file is LF**, in git and in the working tree. `.gitattributes` (`* text=auto eol=lf`, with jpg/png/mp4 marked `binary`) keeps it so whatever a tool or `core.autocrlf` does, and `.vscode/settings.json` (`files.eol`) makes new files start LF. That settings file is the one thing under `.vscode/` that `.gitignore` lets through. A new binary file type needs its own `binary` line in `.gitattributes`.
- **No emojis in markup, copy, or commit messages** unless the user explicitly asks.
- **Hero video must autoplay**: `autoplay muted playsinline loop preload="auto" tabindex="-1" aria-hidden="true"` — plus a small inline JS that calls `.play()` programmatically and falls back to the first user click if autoplay is blocked.
- **A11y warnings are addressed for real**, not suppressed: e.g. opaque dark hover bgs instead of translucent white tints; real `<track>` elements pointing at empty `.vtt` stub files for decorative video.
- **Homepage stats and latest-videos rail are live**, fetched at page load from `stats.json` and `videos.json`. Both files are committed by scheduled GitHub Actions (`update-stats.yml` every 6h, `update-videos.yml` daily). The hardcoded numbers in `index.html` are fallbacks shown only if the fetch fails — keep them roughly current as a reasonable degraded state. The Shorts filter in `fetch-videos.mjs` keys off a 180s duration cap; that's tied to YouTube's current Shorts limit and would need updating if YouTube changes it.

## Local development

The project is served as plain static files. Use **`npx serve .` from the project root** (not from a subfolder — relative paths break). Browse to `http://localhost:3000/`.

Avoid Python's `http.server` for video work — its HTTP Range request support is unreliable, and browsers refuse to stream MP4 without it.

## Hosting

Two hosts deploy automatically from `main` (repo: https://github.com/kevinowen3/jaredowen3d-website):

- **Cloudflare** — serves **jaredowen3d.com** (production) *and* **jaredowenanimations.com**, both attached as custom domains on the same `jaredowen3d-website` Worker. No build step: framework preset "None", output directory `/`. Verified 2026-09-09: jaredowen3d.com is on Cloudflare nameservers (`terin`/`millie.ns.cloudflare.com`), resolves to Cloudflare, and returns this repo's markup.
- **GitHub Pages** — preview at **https://kevinowen3.github.io/jaredowen3d-website/** (deploy from `main`, root).

**Finding things in the Cloudflare dashboard.** The login has *two* accounts — `Jared@jaredowen3d.com's Account` and `Kevin@jaredowen3d.com's Account`. Everything lives in **Kevin's**: both zones and the `jaredowen3d-website` Worker. The Worker is a static-assets Worker (no `wrangler.toml` in this repo — it's dashboard-configured, git-connected to `kevinowen3/jaredowen3d-website`, deploy command `npx wrangler deploy`). Two bits of UI that have moved and cost time to find:
- Custom domains are under the Worker's own **Domains** tab, *not* Settings.
- Redirect Rules are under a zone's **Rules → Overview** (as templates plus a Create button), *not* a "Redirect Rules" sidebar entry. Don't use **Page Rules** — legacy, deprecated, capped at 3 on the free plan.

**Cutover off Wix is complete.** jaredowen3d.com's zone moved to Cloudflare with the Zoho mail records intact — MX still `mx`/`mx2`/`mx3.zoho.com` (verified 2026-09-09), so business email is unaffected. Any future change to this zone must keep those MX/SPF/DKIM records or email breaks. It must also keep both `google-site-verification` TXT records, or Google Search Console (Domain property, set up 2026-11-19, covers the site and the store) loses verification. jaredowenanimations.com carries no email (verified 2026-08-01: no MX records).

**`robots.txt` comes from Cloudflare, not this repo** (checked 2026-11-30). There's no `robots.txt` file here; Cloudflare's *managed robots.txt* serves one on every hostname, before the redirect rules run. It allows all search engines and blocks AI-training crawlers (GPTBot, ClaudeBot, Google-Extended, …). If a `robots.txt` is ever added to the repo (e.g. to name a sitemap), Cloudflare places its managed block above that file's contents.

**The site is indexable.** The `_headers` file that sent `X-Robots-Tag: noindex` throughout staging was deleted on 2026-09-09 — there is no longer a `_headers` file, so don't go looking for one. If indexing ever needs suppressing again, recreate it with `/*` + `X-Robots-Tag: noindex` (Cloudflare only; GitHub Pages ignores `_headers` entirely, which is why the kevinowen3.github.io preview was always indexable).

**jaredowen3d.com is the canonical site.** As of 2026-09-09 **jaredowenanimations.com no longer serves the site** — it is a pure 301 onto jaredowen3d.com, preserving path and query string in a single hop. Its zone is now redirect-only, so there's no reason to re-attach it to the Worker. (Doing so would *not* actually bypass the redirect — rules fire ahead of Worker custom domains, as the www rule demonstrates — but it would recreate DNS records that the redirect-only setup doesn't want.)

`www.jaredowen3d.com` likewise 301s to the apex (2026-09-09) — the apex is the canonical form, so use bare `jaredowen3d.com` in any link, sitemap or canonical tag. "Always Use HTTPS" is on for the zone, and every entry point (either hostname, either scheme, either domain) reaches the canonical HTTPS apex URL in exactly **one hop** with the query string intact. That single-hop property is worth re-checking after any future redirect change; chains creep in easily.

Two copies of the site are still live and indexable and are *not* covered by either redirect: the GitHub Pages preview and the Worker's own `.workers.dev` URL. See todos.

## Open todos

In rough priority order — none of these are blocking the current state of the site.

- [ ] **Store: launch on Fourthwall and connect it to the YouTube merch shelf** (decided 2026-10-01 — staying on Fourthwall; see decisions log). **The step-by-step go-live plan is `docs/store-launch-checklist.md`** — the numbered list below is the summary.
  1. ✅ Initial products created in Fourthwall (2026-10-01). **Next: send them to the team for a final review** and make their changes, especially titles, main images and prices, since those are what the YouTube shelf shows and changing them later could trigger another Google review. Descriptions can keep changing after launch.
  1b. ✅ **Payments are ready** (verified 2026-10-12 from Settings → Billing and payouts). Payouts go to a connected bank account via Stripe Connect, set up by Jared on 2026-08-18 as a **business** account (Company → single-member LLC, US; Jared is the account representative; not individual — switching types later needs a support reset, so don't). Stripe's "Review and confirm" page was checked 2026-10-12: business type, representative, and payout bank all complete, nothing pending. A Visa is on file as the default charge card for the rare creator-side bills (promo codes, giveaways, below-cost products), capped at $100/month. Customer payment methods (cards, Apple/Google Pay, PayPal) need no setup. Payouts are monthly on the prior month's UTC sales, $25 minimum. (The Stripe Connect dashboard opens from the "..." next to *Connected*; if Stripe ever shows a "Review and confirm" page again, just confirm it.) One thing still to expect: Fourthwall holds the *first* payout until a one-time manual shop review, which goes faster with an About section and a connected social channel (YouTube) under Settings. Selling works during the review. No status indicator — if the first payout date passes with nothing, email support@fourthwall.com with the shop URL.
  2. ✅ Published: the store is Live (confirmed 2026-11-18) and the first customer order came in 2026-11-16.
  2b. ✅ Resolved 2026-11-22: the shop's noindex (found 2026-11-18) was Fourthwall's one-time new-shop review, lifted 2026-11-19, and all 15 products are now approved on the merch shelf. History in `docs/store.md`. **The store's remaining to-dos live in `docs/store.md`.**
  3. ✅ Connected 2026-11 (all 15 products approved 2026-11-22; see 2b). Original instructions, kept for reference: right after publishing, connect Fourthwall to YouTube Shopping so products show on the merch shelf under videos. Fourthwall has a native YouTube integration, so there's no Merchant Center step: Fourthwall dashboard → **Apps** → YouTube → Connect → authorize with the Google account that owns the channel → follow the steps that turn on the shelf. Requirements: 500+ subscribers, YouTube Partner Program with monetization on, at least one **published** product, and a channel that isn't set (or mostly set) to "made for kids" — check the audience setting. Google reviews the products after linking, which typically takes 24–48h. Fourthwall's docs don't say whether the store itself must be out of "Coming soon" first.
  4. Tidy up the Shopify experiment (see the 2026-09-30 entry). ✅ The `jaredowen3d.myshopify.com` trial was canceled 2026-10-13 after a single $1 charge (per `docs/store-launch-checklist.md`). Still open: the Printify account also still has the Shopify-connected "Jared Owen 3D" store with unpublished copied products, plus the original Pop-Up Store (`jared-owen-animations.printify.me`).
- [ ] **Deal with the two remaining duplicate copies of the site.** Neither is covered by the jaredowenanimations.com redirect, and both are publicly indexable:
  - `kevinowen3.github.io/jaredowen3d-website` — GitHub Pages ignores `_headers`, so the staging `noindex` never applied to it either. Switch Pages off now that Cloudflare is production, or add `rel="canonical"` tags.
  - `jaredowen3d-website.kevin-29d.workers.dev` — the Worker's own URL, enabled and marked "Anyone with this URL can visit" (Worker → Domains tab, top of page). Almost certainly safe to toggle off since the custom domains carry all real traffic, but verify before flipping it.
- ✅ ~~**Point jaredowenanimations.com at production with a 301.**~~ Done 2026-09-09 — see decisions log.
- ✅ ~~**Redirect www to the apex.**~~ Done 2026-09-09 — see decisions log.
- ✅ ~~**Turn on "Always Use HTTPS" for the jaredowen3d.com zone.**~~ Done 2026-09-09. **HSTS was deliberately left off** — it instructs browsers to refuse plain HTTP for months and is cached client-side, so a certificate problem can't be undone by flipping the switch back. Revisit only once the zone has a long, uneventful track record.
- [ ] **Footer Facebook link points at the smaller of Jared's two pages.** All four pages link `facebook.com/JaredOwen3d` (~117K followers); `facebook.com/jaredowenanimations` (~975K) is the one the Shorts channel, the old Wix site and the social-media contractor use. Confirm with Jared which is primary, then switch. Details and other unlinked profiles (Shorts channel, Threads, LinkedIn) in `docs/web-presence-research.md`.
- [ ] **Reel page: more than one video** (Jared, 2026-12-03, "near future"). He wants to add other clips to `/reel`, possibly several, and pick between them depending on what he's highlighting to the person in front of him. Not designed yet — decide the picker (e.g. `/reel?v=bridges` links vs. an on-page chooser) when the clips exist.
- [ ] **Add a `sitemap.xml` for the main site.** `jaredowen3d.com/sitemap.xml` is 404 (checked 2026-11-30). Search Console is already set up for the domain (see `docs/store.md`), so once one exists, submit it there next to the store's.
- ✅ ~~**Audit old Wix URLs.**~~ Done 2026-11-30. The Internet Archive's index of jaredowen3d.com holds only four pages, `/`, `/about`, `/learn-blender`, `/support`, and all four answer 200 today on the apex, `www.` and jaredowenanimations.com (one hop each), so no redirects were needed. The archive may have missed Wix pages it never crawled; Search Console → Pages → "Not found (404)" is the place to catch any later. Checked there the same day: its only 404 is `www.jaredowen3d.com/_api/v1/access-tokens`, an internal Wix system address (not a page anyone visited), so it needs no redirect and will drop out on its own.
- ✅ ~~**Remove the `noindex` header.**~~ Done 2026-09-09 — see decisions log.
- [ ] **Contact form** via [Formspree](https://formspree.io/) — useful for press/sponsor inquiries. Free tier: 50 submissions/month.
- [ ] **Get a white-text version of the channel logo** from Jared. The current `logo.png` has a dark "Animations" subtitle that reads poorly on the navy banner.
- [ ] **Newsletter signup** (deferred — Buttondown or ConvertKit when there's an audience to send to).
- ✅ ~~**Social links footer**? The original Wix site had a "Find Jared online" social row.~~ Done 2026-05-06 — see decisions log.

## Brief log of decisions

- **2026-04-27** — Starting point: an HTML/CSS prototype scaffolded by a previous session, with assets already downloaded from the Wix site.
- **Hosting** picked: GitHub Pages.
- **Visual direction** picked: Mockup B2 (cinematic hero video + blue/white theme + navy banner).
- **Headline copy** finalized: "I create / 3D Animations / that explain how things work" with "3D Animations" as the blue accent.
- **Lede copy** finalized: "Bridges, buildings, engines, telescopes, spacecraft and more — Jared turns complex objects into clear, beautiful 3D video animations using Blender."
- **Logo treatment** decided: native colors on navy banner (not white-filtered), matching the Wix site's approach.
- **Promoted from `mockups/` to root** as the real `index.html`/`about.html` once direction was firm; original prototype `learn-blender.html` and `support.html` rebuilt in the same B2 style.
- **Cleanup pass**: removed `mockups/`, `styles.css`, `scripts.js`, 6 social-icon PNGs, 2 PayPal logos. All recoverable from initial commit `6587809` if needed.
- **2026-04-29** — **Hero video re-encoded**: 1080p / 13.7 MB → 720p / 3.6 MB (74% smaller). Two-pass H.264 at 950 kbps target, lanczos downscale, faststart. Original recoverable from git history.
- **2026-05-04** — **GitHub Pages enabled** for preview at `kevinowen3.github.io/jaredowen3d-website/`. No DNS change — custom domain field intentionally left blank so Wix keeps serving `jaredowen3d.com` until cutover.
- **2026-05-04** — **Topbar redesigned** to match the Wix homepage header: switched from flex `space-between` to a `1fr auto 1fr` grid so the nav is truly centered, bumped the logo from 2.4rem to 3.5rem, pulled the YouTube button out of `<nav>` so it can live in its own grid column.
- **2026-05-04** — **Learn Blender refresh**: removed the numbered "Recommended starting paths" section (was just restating the four resource cards). Added an "Other YouTube channels I really like" section replicated from Wix — six creators (Blender, Grant Abbitt, Josh Gambrell, Erindale, Curtis Holt, Polyfjord) presented as cards reusing the `.resource-card` pattern with a monospace `@handle` in place of the platform logo. Affiliate disclaimer moved to sit under the resource grid.
- **2026-05-04** — **Homepage stats and latest videos went live** via the YouTube Data API. Two scheduled GitHub Actions (`update-stats.yml` every 6h, `update-videos.yml` daily) fetch from the API, write `stats.json` / `videos.json`, and commit if changed. `index.html` fetches both at load with a cache-busting query string and keeps its hardcoded markup as a fallback if the JSON file is missing or `fetch` fails. The `fetch-videos.mjs` script pulls 20 candidates and filters out anything ≤180s (Shorts) before taking the top 3, since the rail is meant for long-form animations only. API key lives in the repo `YT_API_KEY` secret.
- **2026-05-06** — **Site footer rebuilt** as a navy "Find Jared online" social bar above a copyright line. Replicates the original Wix site's social row. Six platforms — YouTube, Facebook, Instagram, Patreon, X (Twitter), TikTok — each rendered as an inline SVG icon (Simple Icons paths, public domain) inside an `<a>` with an `aria-label`. Icons inherit `fill: currentColor` so the rest/hover color comes from CSS (white on navy → navy on white pill on hover). Per CLAUDE.md guidance, SVGs are inlined rather than added as PNG assets so there are no new image files. Each `<nav>`/`<footer>` block is duplicated across the four pages in keeping with the "inline CSS/JS per page" convention. Linter caveat: do *not* set a rest-state `background: rgba(255,255,255,0.08)` on `.social-links a` — the contrast checker can't model alpha-stacking against the navy footer and will flag it as white-on-white. Hover bg (white) is fine because the link gets `color: var(--ink)` then.
- **2026-05-06** — **PayPal mark in the donate button**: first attempt was an inline SVG of the PayPal "PP" monogram. The simple-icons single-path version rendered as a flat blob; splitting into two paths with the back P at lower opacity helped, but still didn't read as the brand. Final approach: dropped the SVG and replaced the button's plain "Donate with PayPal" text with an italic, weight-800 two-tone wordmark — `Pay` in white, `Pal` in `#66c5f0` (PayPal sky cyan, contrast 6.4:1 against the navy `--paypal` button bg). Reads instantly as the PayPal logo lockup, no asset needed. Markup uses two nested spans so the styling is purely a CSS concern.
- **2026-08-01** — **Cloudflare Pages staging decided**: the new site will stage at `jaredowenanimations.com` (previously a Zoho-served 301 redirect to jaredowen3d.com) via Cloudflare Pages connected to the GitHub repo, while Wix keeps serving `jaredowen3d.com`. Domain registration stays at Zoho; only its nameservers move to Cloudflare. Verified the domain has no MX records, so the move can't affect email (which lives on jaredowen3d.com's zone). Added `_headers` with `X-Robots-Tag: noindex` to keep the staging copy out of search engines — Cloudflare-only, remove at launch. GitHub Pages preview stays active in parallel.
- **2026-08-03** — **Staging went live at jaredowenanimations.com.** The Cloudflare zone activated after the nameserver switch, and both `jaredowenanimations.com` and `www.jaredowenanimations.com` were attached as custom domains on the `jaredowen3d-website` Worker (Workers & Pages → Domains tab). Verified: HTTPS 200 on both hostnames, live stats.json, hero video, and the `x-robots-tag: noindex` header. Note: the Worker serves clean URLs — `/about.html` 307-redirects to `/about`. Same day: internal links normalized to clean URLs (`about`, `./`), favicon added (`assets/favicon.jpg`, JO logo from the Wix CDN, linked on all 4 pages), and "Always Use HTTPS" enabled on the zone so `http://` 301s to `https://`. Ops note: Cloudflare's git-connected builds can lag 10–40 min behind a push with no failure shown; check the Deployments tab's "Active deployment" before debugging. GitHub Pages deploys the same commit independently (its checks are named build/deploy — easy to mistake for Cloudflare's).
- **2026-09-09** — **Store tab added** as a fifth nav item on all four pages (desktop `.nav` and `.mobile-nav`), linking directly to `https://store.jaredowen3d.com/` rather than to a local `/store` path. Direct-link was chosen over a `/store` redirect so the tab works identically on every host (jaredowen3d.com, jaredowenanimations.com, and the GitHub Pages preview) with no dashboard configuration. Verified by headless screenshot that five links still fit the centered grid down to 940px — no CSS change was needed.
- **2026-09-09** — **The store is [Fourthwall](https://fourthwall.com/)**, not Shopify (an earlier note in this file guessed Shopify from the Rails-ish response headers — wrong). It is in Fourthwall's pre-launch state: `store.jaredowen3d.com/` 302s to `/password`, which renders a public **"Coming soon" page**. That is what *every* visitor sees, signed in or not — so the new Store tab currently leads to that holding page until Jared publishes the store in Fourthwall. The `/password` path is just Fourthwall's fixed URL for the unpublished-store holding page; no password is set.
- **2026-09-12** — **Mailing-list form removed from the Fourthwall coming-soon page.** It shipped on by default and was collecting addresses Jared had no plan to email. Turned off in the Fourthwall admin (Site design → Layout → page dropdown "Coming soon" → uncheck *Show mailing list form* → Save) and verified the live page no longer has an email input. Fourthwall never emails subscribers itself; it only stores them (CSV under Settings → General → Email marketing, visible once at least one exists). Nothing in this repo changed — the Store tab still points at the same URL.
- **2026-09-09** — **`jaredowen3d.com/store` decided against as a proxy.** A plain redirect (`/store` → the subdomain) was left as an option; it was added on 2026-11-09 (see that entry). *Serving* the storefront under a subpath via reverse proxy was rejected — hosted storefronts like Fourthwall emit absolute URLs against their own hostname, scope cart/session cookies to it, and hand checkout off to their own domain, so a proxy looks right until someone tries to buy something.
- **2026-09-09** — **`noindex` removed; the site is now open to search engines.** Deleted `_headers` entirely (its only contents were `/*` + `X-Robots-Tag: noindex`), which had been added for the staging period and outlived it — it was still suppressing indexing of the live jaredowen3d.com. Known side effects, both accepted at the time: jaredowenanimations.com and the GitHub Pages preview serve the same markup and are now equally indexable (no `rel="canonical"` yet), and any URL the old Wix site had that this one lacks now 404s for already-indexed links. Both are tracked in the todos above.
- **2026-09-09** — **jaredowenanimations.com reduced to a 301 onto jaredowen3d.com**, ending the duplicate-site problem for that hostname. A redirect beats `rel="canonical"` here because canonical is only a hint to search engines, whereas a redirect means there genuinely is one site and old links land in the right place. The recipe, in order — the ordering matters:
  1. Worker → **Domains** tab → remove `jaredowenanimations.com` and `www.`. Removing them also deletes the zone's DNS records, so the domain goes dark until step 3. **This step turned out to be unnecessary** — see the www rule below, which proves a zone Redirect Rule fires even while the hostname is still an attached Worker custom domain. It was done here on the assumption that the Worker would win, and it does no harm (the zone is now cleanly redirect-only), but a future redirect of this kind can skip straight to the rule and avoid the downtime.
  2. jaredowenanimations.com zone → DNS → add `AAAA @ → 100::` and `AAAA www → 100::`, both **Proxied**. `100::` is the IPv6 discard prefix; nothing connects to it. The orange cloud is the load-bearing part — grey-clouded, Cloudflare hands the visitor the black-hole address and the redirect never runs. Cloudflare's proxy answers on IPv4 too (an A record is synthesised), so AAAA-only records don't strand IPv4 clients.
  3. Rules → Overview → the **"Redirect to a different domain"** template → match **All incoming requests** (not the template's hostname filter, which would miss `www`), Dynamic, `concat("https://jaredowen3d.com", http.request.uri.path)`, 301, preserve query string.
  Verified end to end: apex, `www`, deep paths, query strings, and plain `http://` all 301 in a **single hop** to the matching path on production, and production itself still answers 200 with zero redirects.
- **2026-09-09** — **`www.jaredowen3d.com` 301s to the apex.** Both had been serving 200 independently, so every page had two live URLs — and the URLs Google carried over from the Wix era are the `www` ones, making this the duplicate that actually mattered. One Redirect Rule on the jaredowen3d.com zone, filter `http.host eq "www.jaredowen3d.com"`, dynamic target `concat("https://jaredowen3d.com", http.request.uri.path)`, 301, preserve query string on. Verified: `www` over HTTPS *and* plain HTTP both reach the matching apex path in a single hop, query strings intact, and the apex itself still answers 200 with zero redirects. `www.jaredowen3d.com` remains attached as a Worker custom domain and the rule fires anyway.

  Two traps, both hit live during setup:
  - **Cloudflare's "Redirect from WWW to root" template self-redirects on plain HTTP.** Its expression is `wildcard_replace(http.request.full_uri, "https://www.*", "https://${1}")`, which only matches `https://`. On an `http://` request `wildcard_replace` returns the input **unchanged**, so the rule redirects the URL to itself — an infinite loop, which is exactly what `http://www.jaredowen3d.com/...` did until the expression was swapped for the `concat` form above. Prefer `concat` + the *Preserve query string* checkbox over anything scheme-dependent.
  - **The template also ships matching "All incoming requests."** On a zone that serves the real site that is dangerous for the same reason: an `http://` apex request would have self-redirected and taken production down. Always scope a www→apex rule with an explicit `http.host` filter.

  Note the *Preserve query string* checkbox is not a free win — it appends the query, so it must be **off** with a `full_uri`-based expression (which already carries it) and **on** with a `uri.path`-based one. Ticking it in the wrong pairing yields `?a=1?a=1`.
- **2026-09-09** — **Verified the Wix cutover is complete** (it had happened in an earlier session and was never written down; exact date unknown). jaredowen3d.com now runs on Cloudflare nameservers and serves this repo. Zoho MX records survived the zone move. The `noindex` header did *not* get removed as part of it — see Hosting.
- **2026-09-12** — **Learn Blender removed from the nav, page kept.** Jared wanted a leaner topbar. The `learn-blender` link was deleted from both `.nav` and `.mobile-nav` on all four pages, and `learn-blender.html` itself is unchanged apart from losing its `.active` nav item (nothing in its nav is highlighted now, which is fine). The page's new front door is a `.learn-cta` section at the bottom of `about.html`, between the press list and the footer: an `--accent-soft` card with the heading "Do you want to learn Blender?", a one-line pitch, and a pill button to the page. The URL still works directly and from search engines, so no redirect was needed. Since the page has no nav highlight anymore, it carries two "← Back to About" links: `.back-link` above the crumb in the page head, and `.back-row` just above the footer.
- **2026-09-12** — **Web-presence research and a fifth press item.** A wide web sweep for anything referencing Jared or his videos is written up in `docs/web-presence-research.md` (press, podcasts, Wikipedia citations, a peer-reviewed paper, Epic, non-English coverage, profile pages, and what was checked and not found). From it, the diginomica interview by George Lawton (2024-04-09, "Telling 3D stories about things") was added to the About page press list, placed chronologically between Hackaday and vidIQ. The rest of the findings are candidates only; the Facebook-page discrepancy is tracked in the todos.
- **2026-05-06** — **Mobile navigation** added across all four pages. Previously the desktop nav was just hidden at ≤900px, which left mobile users with no way to reach other pages. Now a hamburger button sits next to the YouTube button on mobile and toggles a dropdown menu (`.mobile-nav`) with all four links. The dropdown is a sibling of the row inside `<header class="topbar">`, so it inherits the sticky positioning naturally. Bars animate to an X via CSS; toggle JS is duplicated inline on each page (about/learn-blender/support gained their first `<script>` block). Also added `aria-label="Primary"` to the desktop navs to satisfy the "two `<nav>` landmarks need distinct labels" a11y rule.
- **2026-09-28** — **4K comparison test page** added at `lab/falkirk-4k.html` (TEMPORARY). Jared is weighing a move from HD to 4K uploads for visibility and watch time, so the page lines up four versions of the same 30-second Falkirk Wheel sequence as YouTube-thumbnail cards linking out to YouTube: the published 1080p video (deep-linked to 14:25 via `&t=865s`), an ffmpeg lanczos upscale to 2160p, the same upscale plus sharpening, and a native 2160p Blender render, plus a "How to compare fairly" section (set quality manually; Auto often picks a lower stream). Kept deliberately hard to stumble on: it lives in a `lab/` subfolder (served as `https://jaredowen3d.com/lab/falkirk-4k`), is not linked from any nav, footer, page, or `videos.json`, and carries `<meta name="robots" content="noindex, nofollow">`, which, now that the site is indexable, is the only thing keeping it out of search. It has a slim logo-only topbar with an "Internal test page" tag instead of the site nav, so it never reads as a real page; relative paths use `../`. Thumbnails are hotlinked from `i.ytimg.com/vi/<id>/maxresdefault.jpg` (all four verified present on 2026-09-28; `hqdefault.jpg` always exists if one ever goes missing), so no new image assets. An inline `onerror` fallback was tried and removed because the IDE linter flags inline event handlers on `<img>`. The three test clips are hosted on a separate test channel ("Good Deals"), not @JaredOwen. **Removed 2026-10-01** — see that entry.
- **2026-09-30** — **Store moving from Fourthwall to Shopify + Printify.** Printify's catalog fits Jared's products much better (a lot of product design already done there), and Shopify's theme editor gives the design control Fourthwall lacked; the extra admin (Shopify monthly fee — Basic plan, since Starter has no themed storefront — plus handling customer service and sales-tax filing ourselves) was judged worth it. Shopify is also the bridge to the **YouTube merch shelf**: Printify has no YouTube Shopping integration of its own. The store stays a hosted Shopify storefront at the existing `store.jaredowen3d.com` (not `shop.`), themed to match this site, rather than Buy Button embeds or a headless Storefront-API build here — keeps this repo script-free and keeps Shopify's editor as the design tool. The Fourthwall store never launched, so there is nothing to migrate. **Reversed 2026-10-01** — see that entry. The Shopify cutover recipe is kept here in case this option comes back: remove the custom domain in Fourthwall, add `store.jaredowen3d.com` in Shopify (Settings → Domains), then in Cloudflare replace the `store` record with CNAME `store` → `shops.myshopify.com`, **DNS only (grey cloud)**, touching nothing else in the zone (Zoho MX). For the merch shelf, Shopify's route is its **Google & YouTube** app → Merchant Center → YouTube Studio → Earn → Shopping. When Shopify publishes a product, it fixes the product's URL handle from its title, so rename the copied products first.
- **2026-10-01** — **4K comparison test page removed.** `lab/falkirk-4k.html` and the `lab/` folder are gone; the page did its job and `https://jaredowen3d.com/lab/falkirk-4k` now 404s. Outcome of the comparison: the plan for the next animation is likely the **ffmpeg lanczos upscale to 2160p with sharpening** (clip 3 on the test page) rather than a native 4K Blender render. The page is recoverable from commit `1e94e98` if the comparison ever needs repeating. The three test clips still exist on the "Good Deals" test channel; nothing on this site links to them.
- **2026-10-01** — **Store stays on Fourthwall; the Shopify + Printify move is called off.** The Shopify + Printify setup was only a short trial. Fourthwall can make the products Jared wants, and it is much simpler: one account, and no rebuilding the store in Shopify. Shopify + Printify is still a fallback if Fourthwall ever falls short (the recipe is in the 2026-09-30 entry). Next step: connect Fourthwall to YouTube Shopping for the merch shelf. Checklist in open todos.
- **2026-11-09** — **`jaredowen3d.com/store` now redirects to `store.jaredowen3d.com`**, so Jared can use the shorter link in video descriptions. Done with a `_redirects` file in the repo (Cloudflare Workers static assets reads it on deploy) rather than a dashboard Redirect Rule, so the redirect is versioned and needs no Cloudflare login. Uses **302, not 301**: browsers cache a 301 indefinitely, so a 302 keeps the short link retargetable. The query string carries through (UTM tags survive). `npx serve` ignores `_redirects`; preview it with `npx wrangler dev --assets .` (no login needed) at `http://127.0.0.1:8787/store`. More short links (e.g. `/patreon`) can go in the same file.
- **2026-12-03** — **Hidden reel page at `jaredowen3d.com/reel`**, for Jared to show his work in person (networking events) without YouTube ads or seeking. `reel.html` plays `assets/hero-loop.mp4` alone on black, looping, with no nav/text; a tap toggles full screen (whole page + landscape lock on Android, native video player on iPhone), and a Screen Wake Lock keeps the phone from dimming. `reel.webmanifest` + Apple meta tags let it run from a home-screen icon without browser chrome. Kept out of search with `noindex` and by not linking it. Deliberately not offline-capable yet: a service worker caching the MP4 is the next step if venue Wi-Fi ever fails; until then Jared keeps the clip in his phone's Photos as backup. Swapping in a longer "best scenes" cut later only needs a different `<source>` (keep it a few MB).
- **2026-12-03** — **Reel page got a time strip**: play/pause, elapsed time, a scrubber, total time, and a full-screen button (which replaced the original tap-anywhere-for-full-screen). Custom controls rather than the browser's own `controls`, so it looks the same on every phone and carries no volume/download/cast clutter. Placement adapts: when the letterbox under the picture has room (phone held upright) the strip sits there, always visible; otherwise (sideways, full screen, desktop) it overlays the bottom of the picture and fades after 3 s, back on tap or mouse move. Desktop keys: Space/K play-pause, ←/→ 5 s, F full screen. On iPhone, full screen hands off to Safari's native player, which has its own scrubber.
