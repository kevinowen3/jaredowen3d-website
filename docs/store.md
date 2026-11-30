# Store: setup, rules and open to-dos

The merch store at `store.jaredowen3d.com` runs on Fourthwall. This file covers how the store is connected to Google and YouTube, what never to do, and what is still open. The go-live plan and its history are in `store-launch-checklist.md`.

Moved here on 2026-11-30 from the JaredSocialMediaApp project's notes, so all store notes are in one place. This repo is public, so private details (account emails, revenue figures, ad account numbers) stayed in that project's private notes.

## Open to-dos

- [ ] **Waiting on Fourthwall support: will future hat orders be held too?** On Sat 2026-11-28, support put a customer's order (#PUNFFLS0, one Jared Owen Hat, Navy, placed 2026-11-26) on hold because the embroidery design didn't meet Printful's rules, and sent an adjusted design for approval. ✅ Jared checked the approval sheet and **approved it on 2026-11-30**, so the order goes back into production. The same reply asked support to save the adjusted design to the hat product for every color, so future hat orders aren't held the same way. Waiting for their answer. If they say the product itself needs changing, update the hat's design in Fourthwall to match the approved version.
- [ ] **Add the adult products to the YouTube channel's Store tab.** YouTube Studio → Earn → Shopping → the **Channel store** button at the bottom of the page (not Connected stores) → the custom selection. The custom selection was made on 2026-11-21, when the adult shirts were still rejected. Checked 2026-11-30: it shows 12 tiles, and **6 of the store's 15 products are missing**: the adult Adventure, Titanic Cutout, Titanic at Sea and Titanic Deck by Deck T-shirts, the Signature Jared Owen Tee, and the Signature Adult Hoodie. Meanwhile 3 tiles are extra colors of kids' shirts (Titanic Cutout Kids ×2, Adventure Kids ×3), which could make room. A custom selection doesn't add newly approved products by itself. To undo the custom selection: ⋮ → Back to auto selection.
- [ ] **Rename the product URL `/products/copy-of-titanic-cutout-kids-t-shirt`.** That address is actually the **Titanic Deck by Deck Kids T-Shirt**: it was made by duplicating the Titanic Cutout Kids shirt, and the URL kept the copy's name (Google shows it that way). Rename it to `titanic-deck-by-deck-kids-t-shirt` to match the other products. Renaming changes the link. Expect the product to show Pending on the merch shelf for a short time afterwards.
- [ ] **Shop description** (Fourthwall → Settings → General) still reads like Fourthwall's generic default ("The official website and shop of Jared Owen…"). Google shows this text in search results, so write something specific.
- ✅ **Google has indexed the store.** Checked 2026-11-30: Search Console → Indexing → Pages showed **113 indexed / 49 not indexed** (data as of 2026-11-26). The property also covers the main site, but that has only 4 pages, so nearly all of the 113 are store pages. Most of the "not indexed" reasons are normal: alternate pages pointing to a main version (19), redirects such as www → apex (6), "Discovered - currently not indexed" (11, Google hasn't got to them yet), duplicates where Google picked a different main version (10), and "Crawled - currently not indexed" (1, Google looked and passed for now). The last two, a 404 and a noindex page, are both false alarms; see "Things that look wrong but aren't".
- [ ] Optional: request indexing for the kids' shirts and the hoodies (see "Search Console" below for how).
- [ ] **Backup logins.** Add Jared's other Google account as an owner in Search Console (Settings → Users and permissions) and as an Administrator in Google Analytics, so losing one login doesn't lock anyone out.
- [ ] Alan confirms he can open the Google Analytics property at analytics.google.com.
- [ ] Check what **Products and timestamps** (YouTube Studio → Earn → Shopping → Automation) tagged on the VCR and Nerf Gun videos. If it's affiliate items rather than merch, decide whether to keep it.
- [ ] Optional, low priority: ask Fourthwall support (support@fourthwall.com) whether free listings on Google's Shopping tab can be turned on in the Merchant Center account they run for the shop. See the "Shopping tab" email under "Things that look wrong but aren't".
- [ ] **Browsing-vs-buying report**, after a few weeks of data: Google Analytics → Explore → Funnel exploration, with the steps `page_view` → `view_item` → `add_to_cart` → `purchase`. Fourthwall's docs only list those events. Before adding a checkout step (`begin_checkout`), confirm the event exists with a test visit in Realtime or DebugView.

## How the store is connected

- **DNS:** the `store` record in Cloudflare points straight at Fourthwall and is not proxied (grey cloud). Cloudflare plays no part in serving the store.
- **Google Search Console:** a Domain property for `jaredowen3d.com`, verified 2026-11-19 through Cloudflare DNS ("Domain name provider"). It covers both the main site and `store.`. The store sitemap `https://store.jaredowen3d.com/sitemap.xml` was submitted 2026-11-19 and read successfully (24 pages) by 2026-11-21. Sitemaps are under the left menu's Indexing group → Sitemaps. To ask Google to index a page, paste its URL into the URL Inspection bar at the top and click "Request indexing". About 10 a day are allowed, and asking twice doesn't help.
- **Google Analytics:** property **"Jared Owen Animations LLC"**, data stream **"Jared Owen Store"**. The two have different names, which is easy to mix up. The store loads one Google Analytics tag, `G-74B85DWTTL` (the stream's Measurement ID), plus `GTM-PV2BBNN`, which is probably Fourthwall's own. Tracking works end to end: the first order (2026-11-16) showed in Google Analytics as a purchase the same day. Alan has the **Analyst** role (added 2026-11-18); Analyst can share reports but can't change data collection, and Viewer couldn't share. The five "Google Ads account …" rows under Property access management are expected: they're role groups that come from the linked Google Ads account, not people, so leave them.
- **Fourthwall → Analytics → Connect** pulls Google Analytics numbers into Fourthwall's dashboard (connected 2026-11-18). It needs **both** boxes ticked on Google's consent screen; with read-only access it shows "Missing access / Connection issue". Only the tiles marked with the Google Analytics icon ("Sales by traffic source", "Sales by social platform") use it. Visitor counts are in Google Analytics itself.
- **YouTube merch shelf:** Fourthwall's own YouTube app (Fourthwall → Apps → YouTube product shelf). Fourthwall runs the Merchant Center account for the shop (Merchant ID 5902845062). Since 2026-11-22 all 15 products are approved.
  - **Rejection reasons** are only in Fourthwall: Apps → YouTube product shelf → click "N products rejected" → expand a product. YouTube Studio (Earn → Shopping → Connected stores) shows no reasons, and clicking a product there just opens the store.
  - The counts overlap: a product with any rejected variant counts as rejected. YouTube also lists each color (and sometimes size) as its own product, which is why YouTube Studio's product count (40) is higher than the store's (15).

## Orders on hold

Fourthwall has products made by partner factories such as Printful. If a factory decides a design won't print or embroider well (for example thin lines, small text, too many colors, or color gradients on embroidery), the order is put on hold. Fourthwall support then emails a "Design Alteration Approval Needed" message with an approval sheet showing the change. The order waits until someone replies, so answer these quickly: the customer has already paid and is waiting.

## Never do

- **Never delete the `google-site-verification` TXT records** in Cloudflare DNS for `jaredowen3d.com`, or Search Console loses verification. There are two: ours and an older one that was already there (possibly Google Workspace's, or an earlier Search Console setup). Leave both.
- **Never create a Merchant Center account** or claim the site in one. Fourthwall runs the shop's account and warns that a second one conflicts. YouTube Studio's "Resolve" button leads to a Merchant Center login Jared has no access to; that is expected.
- **Never click Disconnect or Remove store** on the store in YouTube Studio → Connected stores ⋮. The one exception is the recovery steps below, which support gave us.

## If the merch shelf link drops

On 2026-11-19 Fourthwall's YouTube app suddenly showed "Not connected" while YouTube Studio still listed the store. Clicking Connect in Fourthwall wasn't enough: the link was waiting on the YouTube Shopping terms, which only YouTube Studio can accept. Fourthwall support's steps (2026-11-21), which worked and did not create a duplicate store:

1. YouTube Studio → Earn → Shopping → Connected stores → ⋮ → **Remove store**.
2. Fourthwall → Apps → YouTube product shelf → disconnect, then **Connect** with the same Google account, granting all permissions.
3. YouTube Studio → **Connect new store** → Fourthwall → tick "I agree to all of the above" → Accept.
4. Fourthwall → "Click here in order to reconnect".

Products disappear from YouTube briefly after step 1. Afterwards, ask Fourthwall support to refresh the products with Google; Google re-checks in 3 to 5 days.

## Things that look wrong but aren't

- **Search Console "structured data issues" emails** (Merchant listings missing `hasMerchantReturnPolicy` / `shippingDetails`; Product snippets missing `review` / `aggregateRating`). These are about Fourthwall's product markup on the store pages, not this repo, and need no action. They say "jaredowen3d.com" only because the Domain property covers `store.`. Fourthwall's article "How SEO works for your Fourthwall shop" covers them.
- **Search Console "Your products aren't on the Search Shopping tab" email** (first received 2026-11-30, said 55 products). It's about Google's free Shopping-tab listings, which are separate from the YouTube merch shelf. The count is higher than 15 because Google counts each color and size as its own product. **Don't click "Get started"**: it leads to connecting a Merchant Center account (see "Never do"). The only safe route is asking Fourthwall, which is an optional to-do above.
- **Search Console "New reasons prevent pages from being indexed" email** (received 2026-11-30, listing alternate/canonical, redirect, duplicate, 404 and noindex). Every reason on it is one of the normal or false-alarm cases in the indexing check at the top of this file, so it needs no action. Only look closer if a later email names a reason not covered there (for example "Server error (5xx)" or "Blocked by robots.txt").
- **`jared-owen-shop.fourthwall.com` showing up in Google** is harmless; its pages point to the custom domain.
- **Search Console's "Excluded by 'noindex' tag" lists `store.jaredowen3d.com/platform/creators/handoff/start`.** That's Fourthwall's sign-in link for the shop owner, which Fourthwall correctly keeps out of Google. It's not a product, so leave it alone (checked 2026-11-30).
- **Deleted products** can be cleared from Google faster with Search Console → Removals.
- **Reading the analytics:** visitors are anonymous (counts, not identities), and ad blockers hide roughly 20 to 30 percent of them. For revenue, trust Fourthwall's sales numbers. With small weekly numbers, one sale moves the purchase rate a lot, so read trends, not single weeks.

## History: the November 2026 launch problems (resolved)

- **2026-11-18: the shop was hidden from search engines** (a `noindex` tag on every page, a `robots.txt` blocking everything but Google's shopping bot, and an empty sitemap), and 4 adult T-shirts (about 105 variants) were rejected from the merch shelf with "Google cannot crawl your product landing page". **Cause, confirmed by support:** every new Fourthwall shop goes through a one-time review, and while it runs the shop is blocked from search engines and custom code is switched off. Nothing in this repo or Cloudflare was involved.
- **2026-11-19:** the review finished. Search was unblocked (checked from outside: normal `robots.txt`, no `noindex`, sitemap listing all 15 products) and Search Console was set up. Fourthwall's YouTube app showed "Not connected" the same day.
- **2026-11-21:** the shelf was reconnected with support's four steps above. It then showed 15 approved / 10 rejected (20 variants, all "Google cannot crawl", left over from the review period).
- **2026-11-22:** support refreshed all 10 products with Google, and the shelf showed **15 approved / 0 pending / 0 rejected** the same day. YouTube Studio's "products not approved" warning disappeared. (An earlier "19 products" count was wrong; it came from the overlapping per-variant counts.)
