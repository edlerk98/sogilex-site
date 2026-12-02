# Sogilex remediation ledger: step 1 (before any edits)

Checked from this session's own browser and command line on **2026-12-01, 20:19 UTC**, after it was given access to the live sites.
**Updated 2026-12-02 (live database tests added). Earlier, 2026-12-01 21:30 UTC:** the first fixes are **live and verified in production** (sogilex.com `fc3d059`, build.sogilex.com `ce0d995`; all 32 changed files identical live at 21:25:45 UTC, checked from a fresh browser), plus the security tests. Status words: **fixed (verified live)**, **confirmed** (the problem is real), **partial**,
**not tested yet**, **owner decision**, **blocked** (needs something outside this session).

## Production facts (P0-01 evidence)

| Check | Result |
|---|---|
| sogilex.com code on `main` | `415372c`, 2026-11-30 20:25 UTC |
| build.sogilex.com code on `main` | `24526ad`, 2026-12-01 20:05 UTC |
| Live files vs `main` | **29 of 29 identical, byte for byte**: 7 sogilex.com pages, 6 sogilex.com assets, 7 Build pages, 9 Build scripts and styles |
| Website code (Cloudflare) | Checked identical to `main` at every deploy today (last at about 20:10 UTC) |
| www.sogilex.com | 301 redirect to https://sogilex.com/ |
| HTTPS | Valid on every route checked |
| Caching | GitHub Pages `max-age=600` (10 minutes); no service worker |
| http:// to https:// | **Not testable from here**: this session's network only allows HTTPS |
| sogilex.com/about/ | 404, as intended: the About page is a draft waiting on Blake |

**Conclusion:** customers get exactly what's on `main`. The December 1 follow-up was almost certainly looking at an older or cached copy, or a fetch that couldn't run the page's scripts (see P0-03).

## Ledger

| ID | What the brief reported | What's live now | Status | Next step / who |
|---|---|---|---|---|
| P0-01 | Old copy still showing | Live = `main` (above) | **fixed (verified live)** | Dated phone and computer screenshots of each route: Claude |
| P0-02 | Services render as a script-only fallback | The raw HTML (no scripts) has all 6 products with descriptions and links to each tool | **fixed (verified live)** | None |
| P0-03 | "Builder unavailable / being set up" | **Root cause found and fixed; live in `ce0d995`.** Production check: with the library blocked in a fresh browser, build.sogilex.com, /menus/, /flyers/ and /invoices/ all show the new message with no page errors. The message showed when the account library didn't download. Worse: the six other tools showed nothing and stopped with an error. Now every tool says "Couldn't load your Sogilex tools", gives the likely cause, a Try again button and the support email | **fixed (verified live 21:25 UTC)** | 16 browser checks: 8 tools with the library blocked + 8 loading normally, no page errors. Still to do: expired session, quota and offline states |
| P0-04 | Workflows unproven | **Live tests on the production database, 2026-12-02**, as a throwaway user that existed only inside an undone transaction (nothing saved; afterwards 0 test rows, real counts unchanged): **31 of 31 pass.** Quotes & invoices: 13 (below). Save, edit and reload for flyer, post, menu and Shop draft: 4. Publishing: publish a website, live for visitors, can't take another business's name or a reserved name, publish menu and Shop, a photo-read price that wasn't checked is refused, a visitor sees the menu and Shop, unpublish all three, nothing left after: 13. Real businesses untouched: 1. Live published sites as a visitor: Cigars 101 home (banner, Shop button, Featured items), /shop (matching page, 5 items), Evergreen (banner, no Reviews, 0 placeholders), Sweet Annie (no banner: real business), sogilex.net redirects to sogilex.com. **Not done: driving the tools' screens with a real signed-in account.** Sign-in is protected by Cloudflare's bot check, so automated sign-in is blocked by design, and defeating it would weaken production. | **partial (data layer proven live)** | To finish: (a) a Supabase staging branch with the bot check off, small hourly cost, owner OK needed; or (b) you run a 10-minute guided checklist on your phone |
| P0-05 | Security unproven | **Tested 2026-12-01:** row-level security on all 25 tables; anonymous visitors can read only `plans` (the public prices). Acting as a real test account inside an undone transaction, it saw **0 of other accounts' rows** in all 18 data tables and 0 of 148 stored photo files, while 3 sites, 74 photos, 1 flyer and 1 invoice from other accounts existed. Attempts to change other accounts' flyers or delete their photos or invoices affected **0 rows**; updating `sites` directly is refused outright. Supabase's security checker: no real issues (40 notices, all by design). **Not done:** rate limits, account deletion, backups | **partial (isolation proven)** | Backups and account deletion: next |
| P1-01 | Hero doesn't explain the product | The label above the headline does ("Websites, menus, posts and flyers for local businesses"), and so does the page title. The headline is your approved slogan | **owner decision** | You chose the slogan on 11-30. The brief suggests a plainer headline. See decision 1 |
| P1-02 | Two paths unclear; done-for-you described as "for restaurants" | Live: 01 Done for you, then 02 Do it yourself. The brief is **out of date**: done-for-you is for **any local business** (your 11-30 decision) | **partial** | Check both buttons sit near the top on phones: Claude |
| P1-03 | Labels | **Live** (owner: yes). Production check: the sogilex.com menu reads Pricing · Start creating; Build's menu reads Quotes & Invoices; no logo overlap at 1280 or 1440 px. Left over: the homepage button still says "See plans" (next round): `Plans` to `Pricing` and `Open Build` to `Start creating` on all 13 sogilex.com pages and services; Build's `Invoices` to `Quotes & Invoices` on all 8 pages. Build's menu bar now shows the tools from 1280 px, because the longer label touched the logo at 1180 px | **fixed (verified live 21:25 UTC)** | 30 menu-bar checks + 72 sogilex.com page/width checks |
| P1-04 | Product copy | All 6 descriptions are live and match what the tools really do | **partial** | A wording pass after decision 2 |
| P1-05 | Layout at all screen sizes | **sogilex.com: 12 pages x 320/375/390/768/1024/1440 = 72 checks, all clean** after fixing an Examples-page overflow at 320 px that was **already live** (a long site address didn't wrap). Build's menu bar: 30 checks | **partial** | **Live re-run: 66 page x width checks on sogilex.com, all clean** (21:25 UTC), including Examples at 320 px. Build tool pages next |
| P1-06 | Prices and "Printed menu" | The brief's prices are **out of date** (live: Website $249+$35, Website+marketing $399+$139, Menu $149+$25). **"Printed menu" changed everywhere to "print-ready menu (PDF)"**, and Pricing and the homepage now say printing isn't included (owner: PDF only). No price changed | **fixed (verified live 21:25 UTC)** | |
| P1-07 | Beta, ownership, domains | Own web addresses **work** (tested end to end); the $5 add-on can't be charged until Stripe is live. Cancellation, refunds and "after the beta" wording need approved policies | **blocked** | LLC, then terms with a lawyer |
| P1-08 | Done-for-you economics | Your open decision C: cap or track change minutes per client | **owner decision** | Decision 4 |
| P1-09 | Trust and proof | Sweet Annie (real, with permission) kept; Evergreen and Cigars 101 labeled as demos, banner shown, hidden from Google; placeholder reviews removed. About page waiting on Blake | **partial** | Blake's form; an FAQ check: Claude |
| P1-10 | Sample request flow | Tested end to end on 11-30 (arrives in the Sogilex inbox); email now says "Business" | **partial** | Spell out what the sample includes and when to expect it: decision 5 |
| P1-11 | Legal consistency | The privacy wording on kept descriptions was fixed 11-30. Company identity is unresolved (no LLC yet) | **blocked** | LLC and a lawyer |
| P1-12 | Shared workspace | Logo, colors and photos are shared across all tools; "Switch business" works. **No dashboard of recent projects across tools** | **partial / enhancement** | Later, based on demand |
| P1-13 | Website builder | Placeholder warning before publishing, versions, edit by chat or by clicking the words, adjust photos, own address: all live. Guided questions: not built | **partial / enhancement** | |
| P1-14 | Menu builder | Prices read from a photo must be checked before going online (enforced in the code); QR link stays the same; photo fix live today. Sold-out per dish: not built | **partial** | Live test: Claude |
| P2-15 | Flyers and posts | Export sizes (1080 px square, 150 dpi print) tested; multiple photos plus whole/adjust photos live today | **partial** | Live test: Claude |
| P1-16 | Quotes and invoices math | **Tested live (rolled back), 13 of 13.** Lines in cents, quantities with 2 decimals, tax with 3 decimals, halves rounded away from zero; subtotal $145.00, tax $11.98, total $156.98 matches an independent calculation exactly; editing a draft recalculates ($205.98); an optional add-on isn't counted until chosen; quote to invoice with the add-on ($260.41); quotes and invoices numbered separately from 1; a sent quote can't be edited; quote marked accepted; invoice marked paid; a paid invoice can't be deleted; customer saved. *My own first expected totals for two steps were mis-added; the database was right, confirmed independently.* | **fixed (verified live)** | |
| P1-17 | SEO basics | sitemap, robots, canonical links, share previews and structured data live; demo sites send `noindex` (meta + header, **verified live**). **New finding:** Cloudflare's managed robots.txt is switched on for sogilex.net. It puts its own block first (search allowed, AI-training bots blocked), so Sogilex's own "Disallow: /" for demos is overridden. `noindex` still keeps them out of Google. Search Console not checked | **partial** | Your call: keep Cloudflare's AI-training block for all customer sites (my view: yes, but say so in the privacy or terms), and give Search Console access |
| P1-18 | Product landing pages | /menus/, /flyers/, /posts/, /invoices/ exist. No page for the Shop | **partial** | Claude, if approved |
| P1-19 | Accessibility | Focus styles, labels and contrast were designed in; **no automated scan or keyboard test on live yet** | **not tested yet** | Claude (automated + keyboard). Screen reader: partial |
| P1-20 | Performance | **No Lighthouse numbers yet**; no real-user data collected | **not tested yet** | Claude, lab numbers only, clearly labeled as such |
| P1-21 | Other browsers | Only Chromium is available in this session; Safari and Firefox can't be tested here | **blocked (partly)** | You on an iPhone with Safari, or a later session with more browsers |
| P2-22 | Competitors | Not researched | **not tested yet** | Claude, from dated official sources |
| (5-user test) | Explain-back test with 5 first-time users | Not done | **owner** | Only you can recruit them |

## Decisions only you can make

1. **Headline (P1-01).** Keep "Designed for you. Kept up to date." as the headline, or make the plain product line the headline and the slogan the line under it? *My view:* the label line above already explains the product, but the brief has a point. Make the plain line the headline only if the 5-user test shows confusion.
2. ~~Labels~~: **decided, yes** (2026-12-01).
3. ~~Printing~~: **decided, PDF only** (2026-12-01).
4. **Change limits (P1-08).** Cap or track change time per done-for-you client (your open decision C).
5. **Free sample (P1-10).** What exactly does someone get, and how fast? For example: "one homepage or menu design, by email, within 2 business days, no obligation."

## What isn't scored yet

No score is given here. The brief says untested items get no credit, and most rows above are still **partial** or **not tested yet**. I'll fill in the scorecard after the tests below, with evidence per row.
