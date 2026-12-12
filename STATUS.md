# STATUS — The Hobbinomicon · updated 2026-12-11

## Now
**Live** (`main` @ `c3e2c30`, deployed 12-11; `dev` = `main`). **119 games.** PSI mobile is 100.
- **Miniswap affiliate is live (12-11):** the "Buy it secondhand" card on 9 game pages (`src/components/MiniswapCard.astro`, links in `src/data/miniswap.json`, `?ref=the-hobbinomicon`) and the Terms §5 / Privacy §4.7 / Disclaimer changes. The announcement (`src/content/news/hobbinomicon-joins-miniswap-affiliate-program.mdx`) **stays `draft: true` until Matt says** (12-11). Preview it on `astro dev` by URL.
- **Monster Friends 1.5 (12-11):** news post live; game page links the v1.5 core rules, monster rules and the new card print sheets, with 2–4 players / 3×3 ft / 1–2 h. Matt's take: full model line primed, on the workbench soon.
- **Game review:** 1 of 119 ticked (TONKS). Argatoria is half-done.
- **Strategy (11-17; drafts in `../strategy/`):** high-production flagships, first the Pillage starter set (page exists). Production starts in December; regular publishing starts the week of Mon 4 Jan 2027. Future quick tips and vlogs go to Alone in the Dungeon.
- **Goals:** 1,000 subscribers and monetized (448 on 11-17), memberships at 500, 5,000 GA sessions a month (baseline 1,711 in the 28 days to 11-17).
- **Newsletter:** starts Tue 5 Jan 2027 under one `mattglbrt` Substack. Transfer the publication, never delete it (subdomain is hardcoded here and named in the privacy policy and terms).

`npm run refresh-vlogs` is load-bearing (Netlify-built vlogs have no transcript). Facet values on cards are mostly unreviewed. Mac notes: `astro dev` logs a harmless Edge Functions error, npm 11 rewrites `comments-api/package-lock.json` (revert it), port 4399 is often taken. `npm run build` rewrites `youtube-stats.json`; revert before committing (`npx astro build` doesn't).

## Next (ranked)
1. **Miniswap, now that it's live:** open `https://miniswap.gg/us?ref=the-hobbinomicon` once (never tested), and Matt reads the card copy and the new legal text for voice.
2. **Matt: film the Miniswap review** (was planned for Fri 12-11). List one of your minis, buy some at miniswap.gg directly (not the ref link), get eBay sold-price/fee numbers and a store trade-in offer (cash + credit) for the same mini. Then fill the [FILL IN]s and turn it into the companion post; un-draft the announcement only on Matt's word.
3. **Overdue: recheck Hallowtide and Steel Psalm** against the release rule (31 Oct has passed). Outlaws stays a draft until it delivers.
4. **Before January:** transfer the Substack publication to `mattglbrt`; check the hardcoded subdomain, privacy policy and terms.
5. **Matt: finish the directory review in `GAME-REVIEW.md`.** Argatoria: players, length, the $32 / $70 prices, "mass battle" vs "rank-and-flank", `competitive`. Blood Eagle next. `node scripts/game-review.mjs` keeps ticks.
6. **Matt: real-phone check** of the homepage, `/games/` filter drawer and footer byline; **voice read** of the six setting intros, free-rules and mini-agnostic intros, `/games/` description, TTRPG line, "Browse similar", TONKS page, `goobins-gits` tag, and the Monster Friends 1.5 post.
7. **YouTube OAuth is expired.** `npm run youtube-auth` (Hobbinomicon channel) before the next write.
8. **Matt: 7 *(verify)* identities, 8 wave-3 one-liners, MESBG tier.** Comments moderation pending-notification (manual D1 SQL today).

## Blockers
—

## Recently done
- 12-11: Monster Friends 1.5 news post + game page update; take updated; deployed everything on `dev` (Miniswap cards + legal pages live, announcement still a draft).
- 12-08: Miniswap affiliate card, legal pages, review-video script drafted.
- 11-17: Deployed `77fea54` ("By Matt Gilbert" footer byline). Strategy handoff folded in. Traffic baseline taken.

## Open questions (Matt)
- **12-11:** Monster Friends 1.5 has no changelog, so the post doesn't claim what changed since 1.3. OK, or do you know the changes?
- **12-08:** Keep Warcry and Underworlds on the AoS listings and Mordheim on Warhammer Fantasy? `voice.md` isn't in this repo (CLAUDE.md calls it the master copy): where does it live now?
- **11-17:** "Toolbox kit" and "Painting Old Miniatures" go on Alone in the Dungeon "i think". Confirm. The 1,711 baseline is not yet in `../strategy/`. TikTok trial from @hobbinomicon: who cuts the shorts, and when?
- **10-20:** TONKS play time? **10-19:** Is Goobinsgitz the Goobins Gits sculptor? Keep `indie-miniatures` or rename to `indie-models`?
- **Rounds 6-8 and earlier:** see SESSION_LOG / archive (credits, missing logos, designers *(verify)*, small heroes). Directory: a "big publisher" marker on cards?
- **Carried:** r/mordheim unconfirmed · `--verify-urls` checks `dist/` only.
