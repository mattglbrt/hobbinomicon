# Session Log — The Hobbinomicon

Append-only. **Newest entry first.** Pre-existing planning history lives in `roadmap/*.md` (status legend `[x]/[~]/[ ]/[?]/[-]`).

---

## 2026-12-29 — Motley Crews: Aurelia the Nymph (draft post + live page); Monster Friends price + free rules

**Deployed: `main` @ `2109c71`** (five deploys, last `2109c71`: `912558c`; `eee7070`; `9ae017f`; `a6c5a0e`).
Handoff from the orchestrator (12-29, year-end push) folded in and deleted.

### Done
- **Motley Crews news post** `src/content/news/motley-crews-aurelia-the-nymph.mdx`,
  **`draft: true`** for Matt's voice read. Sources: the three links Matt gave
  (two _nubmark videos, both uploaded 2026-12-21, and the itch page), plus both
  video transcripts fetched with `scripts/lib/fetch-transcript.js`. Covers the
  Nymph (first standalone figure class, Advanced roster, $2+, free Frog STL, A4
  cards, 50% to the Baltic Sea Foundation), her rules (Mage stats, Swim, Shield
  of Virtue vs all Knights, Frogify), the design story (Ebi's moon-jellyfish
  sketch, Lady of the Lake), the 3-game battle report, and Board 04 "The Dread
  River" with water ("proper introduction in an upcoming video"). Written
  neutral, with no invented first-person lines. Hero:
  `public/images/news/motley-crews-aurelia-the-nymph/aurelia-the-nymph.jpg`
  (itch cover). pubDate 12-29, so change it if it should lead on Jan 1.
- **Motley Crews game page:** "What's new (December 2026)" section with both
  videos; `updatedDate` 12-29. Deliberately **no link to the draft post**
  (it would 404 live). Add the link when the post is un-drafted. itch says
  only "7 days ago", so the page says "around 22 December".
- **Monster Friends: no new post.** Nothing new since 12-11 (no new Orc the
  Brand product since July; `products.json` checked). Matt pointed at v1.5 +
  card format, which the 12-11 post already covers, and said to disregard.
  Core rules PDF was quietly re-uploaded 12/14 (`..._v1-5.pdf?v=1797291854`):
  game page now links it. The 12-11 news post still links the 12-11 file
  (still 200).
- **Monster Friends prices (Matt):** starter ~$100 → **~$115** (kit is $114.99;
  still the 75plus band). `rulesPriceUsd` 100 → **0** (rules are free), so it is
  now on `/games/free-rules/` (verified in `dist/`).
- **Miniswap: "push it live" not done, and correctly so.** The cards and legal
  pages have been live since 12-11. The only thing on `dev` was the
  announcement, which is the video script with ~40 [FILL IN]s. Told Matt,
  who agreed. The ref link returns 403 to curl (likely bot protection), so a
  browser click is still needed.

### After the first wrap (same day)
- **Substack transferred to `mattglbrt`** (Matt, 12-29). Checked: the
  publication still lives at `hobbinomicon.substack.com` (the `mattglbrt`
  handle shows on it), so the hardcoded signup forms in `NewsletterSignup.astro`
  and `newsletter.astro` work unchanged.
- **First issue is late January 2027** (Matt), not 5 Jan. `/newsletter/` says
  "late January 2027" (no exact date given; set one when Matt picks it).
- **Privacy 4.6 + Terms §6** (Matt asked): the newsletter is published by Matt
  Gilbert from his @mattglbrt Substack, delivered by Substack, and an issue
  "may occasionally" include news about his other projects (Matt: "it might
  on occasion"). Both dated December 29, 2026.
- **Nymph post published** (Matt: "should be live... its out now"): draft flag removed, pubDate kept at 12-29, linked from the game page's December section. Matt: it's a new figure for Motley Crews, not a game.
- Deployed: `main` @ `2109c71`; `dev` = `main`.

### Handoff items
- MC + MF news posts: MC drafted; MF disregarded (post already exists).
- Posting starts **Jan 1** (Matt, 12-29), not the week of Jan 4. Now in STATUS.
- Substack transfer and YouTube OAuth: still open, carried in STATUS.

### Open
- Nothing from this session.

---

## 2026-12-11 — Monster Friends 1.5 post, take updated, full deploy (Miniswap cards live)

**Deployed: `main` @ `c3e2c30`** (fast-forward of everything on `dev`:
`faa7731`, `f9fca09`, `76c4775`, `49a00ca`, `c3e2c30`). No handoff.

### Done
- **News post** `src/content/news/monster-friends-1-5-rules-print-and-play-cards.mdx`
  (`kind: release`): Orc the Brand released v1.5 of the core and monster rules
  plus a new 7-page **monster cards print sheet** (9 cards a page; each
  monster has a stat card, a basic attacks card and its special abilities).
  Links go straight to the Shopify CDN PDFs. Live at
  `/news/monster-friends-1-5-rules-print-and-play-cards/` (200 checked).
- **No changelog exists**: the rulebook page and PDFs don't have one. So the
  post says so and only claims the 1.5 rules *differ from early versions*,
  not that each thing changed in 1.5.
- **Game page** `monster-friends-battle-for-new-florida.mdx`: Drive links
  replaced with the three v1.5 PDFs + pointer to the rulebook page. Facts
  from the 1.5 core rules: players 2 → **2–4**, board ~2×2 → **3×3 ft**,
  length 30–45 min → **1–2 hours**, points "(75 rec.)" → **"(100 standard)"**
  (50 PP intro). "3-/4-player in development" now says it's in the rules.
- **Matt's take** (his words, 12-11): "I finally have the full model line
  primed and on the workbench soon." Put in the verdict and the take
  section; "haven't played yet" kept.
- **Matt: "deploy it all"**, so the Miniswap card (9 pages) and the
  Terms/Privacy/Disclaimer changes are now live, ahead of the voice read
  and the unopened ref-link check. **Miniswap announcement stays a draft**
  (Matt, 12-11). Confirmed `draft: true`; live URL 404s.
- SESSION_LOG compacted (09-16 → 10-06 entries moved to the archive).

### Open
- Miniswap: open the live ref link once; voice read of card + legal copy.
- Matt's Miniswap filming (planned for today) not reported as done.

---

## 2026-12-08 — Miniswap affiliate: game-page card, legal pages, review-video script

**Commits on `dev`, not pushed or deployed:** `faa7731` (Miniswap card + legal
pages), `f9fca09` (review-video script draft + dev-only draft news preview).
**Handoff** (orchestrator 11-23 weekly): no new vlog since the last refresh, so
the Wed task was only the Hallowtide / Steel Psalm recheck. That recheck is
still not done and stays in Next. Handoff deleted.

### What Matt settled (2026-12-08)
- **Joined the Miniswap affiliate program**: the owners asked him to join.
  Their terms (pasted by Matt): no self-purchases or friends' orders, never
  speak for Miniswap or promise its prices or policies, paid via Stripe, rate
  can change, can leave any time.
- **Miniswap carries:** 40k, Age of Sigmar, Horus Heresy, The Old World, Blood
  Bowl, Necromunda, Kill Team, Lord of the Rings, Warhammer Fantasy, Infinity,
  BattleTech, Warmachine, Star Wars Legion. Matt gave the category URL for
  each; ref format `?ref=the-hobbinomicon`.
- **Placement:** a card after the body on game pages (chosen over the sidebar).
- **Announcement post becomes a review video.** Matt will list one of his own
  minis, buy some, film it, and compare against eBay and a store trade-in.
  The post stays a draft until he has done that. Filming is on the planner
  for Fri 12-11.

### Done
- `src/components/MiniswapCard.astro`: "Buy it secondhand / Find <game> on
  Miniswap", disclosure built into the component (same rule as
  PartnerStore), link `rel="sponsored nofollow noopener"`. Copy says we don't
  run Miniswap and prices, listings and policies are theirs.
- `src/data/miniswap.json`: links keyed by game slug, with `_rules`. The card
  renders only for a non-empty link. **9 live pages:** blood-bowl,
  necromunda, kill-team, infinity, battletech, warmachine, plus warcry and
  warhammer-underworlds (AoS category) and mordheim (WFB category), which
  were my calls, flagged to Matt and not objected to. age-of-sigmar-spearhead
  also has the AoS link but is a draft. 40k, Horus Heresy, Old World, LotR
  and Legion have no directory page.
- **Legal pages, all dated December 8, 2026:** Terms §5 is now "External and
  Affiliate Links" (names Corvus Belli and Miniswap; we don't speak for
  partners; orders are between buyer and retailer). New Privacy §4.7
  "Affiliate Partners" (no affiliate script or cookie on the site; the link
  carries the referral; partner cookies on their site). Corvus Belli was
  missing from the privacy policy before. The Disclaimer's "one exception"
  line now names both partners.
- **Draft post** `src/content/news/hobbinomicon-joins-miniswap-affiliate-program.mdx`,
  rewritten as a video outline / script: cold open, why it matters ("crazy
  to me"), disclosure, what Miniswap is, selling, buying, head to head with
  eBay and trade-in (callback to the $190 → ~$41 fees → ~$135 Thousand Sons
  example from the besides-eBay guide), liked/didn't, verdict, site changes
  + outro, description copy, shot checklist. Every experience line and the
  verdict are [FILL IN] for Matt.
- `src/pages/news/[slug].astro`: draft news posts get a page on `astro dev`
  only, so Matt can preview by URL. Production builds still skip them.
- Builds passed. A dummy-link test build confirmed the card renders with the
  link and is absent without one. `youtube-stats.json` was not touched.
- Planner: added Fri major "Miniswap review: list a mini, buy some (direct,
  not ref link), film it + eBay/trade-in comparison" at Matt's request.

### Found
- **miniswap.com is a parked GoDaddy for-sale domain.** The real site is
  miniswap.gg. Miniswap returns 403 to curl, so no link was checked from here.
- `voice.md` is not in this repo (CLAUDE.md calls it the master copy). Card
  and legal copy were matched to PartnerStore instead.
- `plan.mjs` warned the today.html deploy failed: wrangler is not logged in.

### Not done
- Nothing deployed. Any `dev` → `main` merge ships the Miniswap cards and
  legal pages even while the post is a draft. Matt has not said to hold them.
- Voice read of the card and the legal text.
- `https://miniswap.gg/us?ref=the-hobbinomicon` (the generic link in the
  script) is inferred and untested.

---

## 2026-11-17 — Strategy handoff folded in, footer byline deployed

**Deploy:** `77fea54` (merge of `dev` into `main`, pushed). `dev` was then
fast-forwarded to it, so `dev`, `main` and both remotes are level. The live
site was not checked after the push. **Handoff** (orchestrator 11-09
/plan-week, plus the 11-17 strategy session): folded into STATUS, then deleted.

### What Matt settled (2026-11-17)
- **Warmachine:** "i just meant im not making a dedicated warmachine channel."
  All current Warmachine content on the site stays untouched.
- **Tips and vlogs:** existing ones stay on the site. The move to Alone in the
  Dungeon is "only for future videos". Hobby tips keep a place here, but "the
  bulk of videos will be long form". The vlog sync pipeline is unchanged.
- **Newsletter:** the Wed 11-18 issue #1 is off. Start is Tue 5 Jan 2027 on
  the `mattglbrt` Substack (transfer the publication, never delete it).
- **This week's videos** ("Toolbox kit", "Painting Old Miniatures"): going on
  Alone in the Dungeon, "i think". Not final.
- **Channel description byline:** "we dont need the channel desciprtion byline
  change right now". Parked.
- **Traffic baseline:** "last 28 days google analyics traffic 1711". That is
  sessions: "sessions thats what i mean in all cases", so the 5,000-a-month
  goal is measured in GA sessions too. Not written into `../strategy/`, since
  those drafts belong to the strategy session.

### Done
- **Footer byline:** "By Matt Gilbert" linking to mattglbrt.com, under the
  tagline in the brand column of `src/components/Footer.astro`. Build passed
  (560 pages) and the link is in the built HTML of `/` and `/games/pillage/`.
  Not looked at in a browser.
- **Pillage has a directory page:** `src/content/games/pillage.mdx`, `active`,
  not a draft. The first flagship video has a page to link to.
- `youtube-stats.json` was rewritten by the build and reverted.

### Not done
- The 11-10 directory review day left no trace: still 1 of 119 ticked.
- The planner still shows the two tip videos under Hobbinomicon. That is the
  orchestrator's to change.

---

## 2026-11-01 — First session on the Mac: setup and smoke test

**Deploy:** none. `dev` is still 3 commits ahead of `main`. No code changes
this session. **Handoff** (orchestrator, 10-31, Windows → Mac migration): all
four items addressed, then deleted.

### Setup (handoff items 1–3)
- `npm install` is done at the root and in `comments-api/`. npm 11 now holds
  back install scripts (esbuild, sharp, fsevents, workerd…). Not approved,
  because esbuild and sharp load fine without them.
- npm 11 also rewrote `comments-api/package-lock.json` (it dropped `peer`
  flags). Reverted, since that's noise rather than a change.
- `.env` loads, and the API key resolves to "The Hobbinomicon" channel.
- **YouTube OAuth is dead:** the refresh returns `invalid_grant`, as
  expected, because it was authorized 10-19 and the 7-day limit has passed.
  The check refreshed in memory only and wrote nothing. Re-auth needs Matt
  in a browser.
- No Windows leftovers. A grep for `C:\`, `powershell`, `.ps1`, `.bat` and
  `cmd /c` came up empty outside HANDOFF.md.

### Smoke test (handoff item 4)
- `refresh-vlogs`: 277 of 277 videos already have posts, so nothing new
  since 10-19. The hero cache (gitignored) was re-downloaded, 276 images.
- Transcript fetch from the home connection works: `getTranscriptResult` →
  `ok`, 12k chars.
- `npm run build` passes (560 pages, pagefind, ~1m40s).
  `youtube-stats.json` was reverted afterwards.
- `astro dev`: `/`, `/games/`, `/vlog/` and `/games/tonks/` all return 200. It
  logs a Netlify Edge Functions "could not establish a connection" error.
  That's harmless, because the project has no edge functions (Deno is
  installed).
- `comments-api` passes `tsc --noEmit`.
- Gotcha: port 4399 belongs to another session's aloneinthedungeon dev
  server, so my first dev-server check hit the wrong site and showed 404s.
  Pick a free port, and stop servers by PID, not by a `pkill` pattern.

### Not found on this Mac
- `mdggrowth/PROJECTS.md` doesn't exist, so the board row went unupdated.
  It's probably not restored yet. Flag it to the orchestrator.

---

## 2026-10-20 — Game review started: TONKS done, CMON removed, Argatoria in progress

**Deploy:** none. `dev` is 3 commits ahead of `main` (`0b63811`, `bc6eef3`,
`8db3b33`), not pushed. No HANDOFF.md.

### GAME-REVIEW.md walkthrough (1 of 119 ticked)
- **TONKS!:** `discordUrl` added (Matt's link,
  `discord.com/invite/28-951450773823316028`), which turns on the header's
  "Official Discord" link. The body's "28 Discord" card had the same invite as
  `discord.gg/…` and now matches. Matt: "tonks is good". Ticked. Length is still
  blank.
- **Argatoria, in progress, not ticked:** Matt confirmed own line and "10mm mass
  battle". `scale: rank-and-flank` → `mass-battle`. I ticked it too early and
  Matt said "dont mark it done yet", so only tick on his explicit sign-off.
  Still open: players, length, the £→$ prices ($32 / $70 from £25 / £55), whether
  the description should say "mass battle" rather than "rank-and-flank", and
  whether the `competitive` tag fits.

### CMON removed (Matt: they're out of business and he won't support them)
- A Song of Ice and Fire was the only CMON game. Drafted it, plus
  `studios/cmon` and its three designers (Eric M. Lang, Fábio Cury, Michael
  Shinall), whose pages existed only for ASOIAF.
- Drafted, not deleted (the BONEZONE pattern). The 301s (permanent, since they
  aren't coming back) go to `/games/`, `/studios/` and `/people/`, with slash and
  `.md` variants. No other page referenced them, and the build was clean with no
  leftover links in `dist/`.
- CLAUDE.md: new "No CMON games" section.

---

## 2026-10-19 — BONEZONE dropped, orc skin vlog, goobins-gits tag, footers

**Deploy:** `main` @ `40f349f` (one merge from `dev`).

**Handoff (orchestrator, 10-13) addressed:** Matt isn't entering BONEZONE
("im not going to be able to participate"). "Paint the Royal Herald" dropped
from Next. HANDOFF.md deleted.

### BONEZONE removed from the site
- `news/bonezone-2026-open.mdx` → `draft: true`, URL 301s to
  `/guides/a-new-way-to-paint-skeletons/` (the post's subject; permanent, so
  301 not the parked-page 302).
- Skeleton guide update line now only mentions the 2027 Tomb Kings army.
- `online-painting-competitions-2026`: dropped "I'm entering this one" + link.
  The neutral BONEZONE listing stays.
- `oldhammer-year-2027`: the Tomb Kings link re-pointed to the skeleton guide.
- CLAUDE.md "BONEZONE 2026 is a hub" section deleted.
- Left: the newsletter page example "BONEZONE 2026 is open; entries close on
  Halloween." (true, says nothing about entering).

### New vlog + tags
- `npm run refresh-vlogs` (Matt): "How to paint old school orc skin" (10-15)
  synced with transcript; untagged (no TTY).
- Tags (Matt): painting, tutorial, skin-tones, glazing, orcs-and-goblins,
  **goobins-gits** (new, category `brand`), and indie-miniatures. Matt asked
  for `indie-models`; the existing `indie-miniatures` is the same thing (9 vlogs)
  so it was used instead of a duplicate. Matt can ask for a rename.
- `goobins-gits` also added to the other three Orctober vlogs (same model, Matt
  said yes). Keyword `goobins gits` added to `tag-keywords.json`.
- `transcript-normalize.json`: "Goobins Gits" ← "Guben's gits", "Gooen Gits"
  (both seen in this transcript; spelling from Matt). The maker's people page is
  `goobinsgitz` (assumed same person, unconfirmed).

### YouTube footers
- `youtube-auth` (Matt, Hobbinomicon channel) → backup
  `scripts/backups/descriptions-backup-2026-10-19T13-23-48.json` → dry run →
  `--run --only` on the 4 latest. All 4 verified on YouTube. Three had empty
  descriptions, so they are footer-only now.
- Correction: STATUS's "paste the new ork-armor description in Studio" was a
  past session's suggestion (copy the site meta description to YouTube), not
  something Matt wrote. Dropped.

---

## 2026-09-16 → 10-06 — archived era: directory build-out to 120 games, RPGs out, homepage redesign

*Eight entries covering 16 Sep to 6 Oct 2026 moved to `SESSION_LOG_ARCHIVE.md` on 2026-12-11. Read that file only when the detail is needed.*

- **Description pass finished** (09-16): 269 of 269 videos carry the two-link footer.
- **Directory built from 5 to 120 games** (09-23 → 10-01) in batches and backlog rounds, each page researched by a subagent under the **sourced-or-left-out rule**. On 09-23 the Infinity page turned up two invented Corvus Belli founders; they were removed.
- **Rules Matt set:** `notPlayed: true` + "My take on this one is coming soon." (09-24); **only released games** with `draft: true` + `302!` for the rest (09-30); **RPGs out**, sent to aloneinthedungeon.com (09-30); Gundam Assemble published early as a one-off exception.
- **`chessboard: true` shelf** and affiliate links added (09-23); gang-builder tools on Necromunda / Forbidden Psalm (09-24).
- **Directory + homepage redesign, Phases 1-3** (10-02 → 10-06), brief filed at `roadmap/rebuild/05-directory-and-homepage.md`. TONKS page and Orctober vlogs shipped.

---

## 2026-08-27 → 09-15 — archived era: description pass, mobile pass, Meta pixel, Substack

*Five entries covering 27 Aug to 15 Sep 2026 moved to `SESSION_LOG_ARCHIVE.md` on 2026-09-30. Read that file only when the detail is needed.*

- **YouTube description footer pass** (08-27 → 09-16): two site links per video, one per surface (guides, games), deep-linked where known. `--verify-urls` pre-flight added. First attempt burned a day's quota on the wrong channel (all writes 403), so `assertRightChannel()` now checks before writing. Finished 269 of 269 on 09-16.
- **Mobile pass and two invisible bugs** (08-27): header/hero/search fixes, thumbnail 404s, and dark-mode text rendering the same colour as the page.
- **Meta pixel live** (09-10). The site runs **Swup, not View Transitions**, so PageView fires from Swup hooks. Privacy policy updated.
- **Mac → PC migration** (09-15): the damage was a darwin-arm64 `node_modules` (esbuild, rollup, sharp), not metadata files. **Newsletter moved to Substack, Mailgun deleted**, legal pages rewritten, Yellow Imp leads separated.

---

## 2026-08-11 → 08-25 — archived era: funnel, channel strategy, AI disclosure, news posts

*Three entries covering 11-25 August 2026 moved to `SESSION_LOG_ARCHIVE.md` on 2026-09-15. Read that file only when the detail is needed.*

- **Funnel mechanic v1 shipped** (`src/utils/funnel.ts` + `FunnelSection.astro`). Editorial `relatedGames` win and are never filtered; remaining slots scored on structured fields, with shared tags capped at 3 because ad-hoc game tags would otherwise outrank a format match on a ten-game corpus. Below `MIN_SCORE` 3 nothing renders — an empty section beats a non-sequitur.
- **Three-channel strategy set** from a full YouTube data analysis: Hobbinomicon (GW-tired painter), a dedicated Warmachine channel as a deliberate positional bet, and AITD for solo/co-op. Carried into `strategy/channels.md`.
- **AI disclosure reframed as a promise**, not a legal notice: "All artwork and creative content by Matt Gilbert — no AI-generated art." That footer promise governs the brands and is a hard rule in `CLAUDE.md`.
- **BONEZONE 2026 became a hub** (`/news/bonezone-2026-open/`) with everything else linking back to it. Synced vlogs arrive with no body links, so that edit is manual after each `refresh-vlogs` and must be committed. Runs to 31 Oct.
- **Countdown component died under Swup** — the third instance of component-local `<script>` not executing after a client-side swap. Same fix, same lesson.

---

## 2026-07-22 → 07-31 — archived era: tag collapse, Swup sweep, manual tagging, description pass finished

*Four entries covering 22–31 July 2026 moved to `SESSION_LOG_ARCHIVE.md` on 2026-08-27. Read that file only when the detail is needed.*

- **Tag taxonomy collapsed 304 → 69**, registry brought 1:1, redirects shipped. `public/_redirects` is the canonical "this tag became that" record — the tag prompt reads it to reject a retired tag with its replacement.
- **Swup killed three components' JS.** Content swapped in as parsed markup never executes a component-local `<script>`, so anything shipped only on the pages that use it silently died on click-through. Fixed for `LiteYouTube`, `Comments`, and the reading progress bar by moving scripts to `BaseLayout` outside `#swup`. **This class of bug has recurred three times since** (progress bar 07-31, Countdown 08-24) — check it whenever a component ships its own script.
- **Vlog tagging went manual** (Matt, 07-28). Keyword matching only *prefills a suggestion*; nothing reaches frontmatter without someone pressing Enter. Auto-tagging was quietly rebuilding the junk taxonomy the collapse had just removed. `auto-tag-posts.js` deleted rather than documented-around. **The prompt must never block a build** — without a TTY it is skipped and the post is created untagged.
- **Keyword matching has no word boundaries** — a plain substring count, so `ork` matched "work" 903 times across 77% of the corpus. Prefer plurals, phrases, or proper nouns in `tag-keywords.json`.
- **Drafts were public.** `draft: true` posts were building and being served. Fixed and swept.
- **Description pass finished at 269/269**, back-catalogue swept, two transcripts polished.

---

## 2026-07-21 — archived era: standard installed, description pass, GEO, transcript pipeline

*Five entries covering 21 July 2026 moved to `SESSION_LOG_ARCHIVE.md` on 2026-08-11. Read that file only when the detail is needed.*

- **Everyway organization standard installed** (CLAUDE.md · STATUS.md · SESSION_LOG.md, `/orient` + `/wrap` ritual).
- **YouTube description pass** — 190 videos updated in the first run, two bugs fixed. `push-descriptions.cjs` and the `descriptions/` corpus retired: it matched files to videos by fuzzy *title* similarity and would have pushed the wrong description to a short-titled video. `update-descriptions.cjs` matches on video ID and supersedes it. **Closed decision:** the OAuth app stays unverified and local-only, so the refresh token dies weekly — don't propose publishing it again.
- **Transcripts were never reaching the live site.** YouTube blocks the caption endpoint from datacenter IPs, so every fetch fails on Netlify and succeeds from home. Hidden for six weeks because the failure was logged identically to "this video has no captions." `fetch-transcript.js` now returns `{status, text}` distinguishing `no-captions` from `blocked`, and both scripts print a loud banner. Consequence that still governs the repo: **a vlog is a thin, transcript-less page until someone syncs locally and commits it.** `_system/RECURRING.md` created. A proxy was considered and deferred on cost/complexity.
- **GEO output built and deployed** (`17ce0c7`) — `/llms.txt`, `/llms-full.txt`, and `.md` renderings of every page, verified live.
- **A timezone bug fell out of the GEO diff** — 192 `pubDate` values written as `"YYYY-MM-DD HH:MM:SS"` parse as *local* time, so those posts resolve to a different instant on Netlify (UTC) than locally. Legacy data, still open, cosmetic-only.

---

