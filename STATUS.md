# STATUS — The Hobbinomicon · updated 2026-12-08

## Now
**Live** (`main` @ `77fea54`, deployed 11-17). **`dev` is 2 commits ahead, not pushed:** the Miniswap affiliate work (`faa7731`, `f9fca09`). **119 games.** PSI mobile is 100.
- **Miniswap affiliate (12-08):** the owners asked Matt to join. Game pages for 9 systems get a "Buy it secondhand" card (`src/components/MiniswapCard.astro`, links in `src/data/miniswap.json`, `?ref=the-hobbinomicon`). Terms §5, Privacy §4.7 and the Disclaimer now name Corvus Belli and Miniswap. **Any deploy ships these.** The announcement is a draft video script (`src/content/news/hobbinomicon-joins-miniswap-affiliate-program.mdx`); preview it on `astro dev` by URL.
- **Game review:** 1 of 119 ticked (TONKS). Argatoria is half-done.
- **Strategy (11-17; drafts in `../strategy/`):** high-production flagships, first the Pillage starter set (page exists). Production starts in December; regular publishing starts the week of Mon 4 Jan 2027. Future quick tips and vlogs go to Alone in the Dungeon.
- **Goals:** 1,000 subscribers and monetized (448 on 11-17), memberships at 500, 5,000 GA sessions a month (baseline 1,711 in the 28 days to 11-17).
- **Newsletter:** starts Tue 5 Jan 2027 under one `mattglbrt` Substack. Transfer the publication, never delete it (subdomain is hardcoded here and named in the privacy policy and terms).

`npm run refresh-vlogs` is load-bearing (Netlify-built vlogs have no transcript); no new vlog since the last refresh (Matt, 11-23). Facet values on cards are mostly unreviewed. Mac notes: `astro dev` logs a harmless Edge Functions error, npm 11 rewrites `comments-api/package-lock.json` (revert it), port 4399 is often taken. Every full build rewrites `youtube-stats.json`; revert before committing.

## Next (ranked)
1. **Matt, Fri 12-11: film the Miniswap review.** List one of your minis, buy some by going to miniswap.gg directly (self-purchases through the ref link don't earn and break their terms), and get the eBay sold-price/fee numbers and a store trade-in offer (cash + credit) for the same mini. Then fill the [FILL IN]s in the script and turn it into the companion post.
2. **Decide: deploy the Miniswap cards and legal pages now, or hold until after the test?** Before deploying: read the card copy and the new legal text for voice, and open `https://miniswap.gg/us?ref=the-hobbinomicon` once (untested).
3. **Overdue: recheck Hallowtide and Steel Psalm** against the release rule (31 Oct has passed). Outlaws stays a draft until it delivers.
4. **Matt: finish the directory review in `GAME-REVIEW.md`.** Argatoria: players, length, the $32 / $70 prices, "mass battle" vs "rank-and-flank", `competitive`. Blood Eagle next. `node scripts/game-review.mjs` keeps ticks.
5. **Before January:** transfer the Substack publication to `mattglbrt`; check the hardcoded subdomain, privacy policy and terms.
6. **Matt: real-phone check** of the homepage, `/games/` filter drawer and footer byline; **voice read** of the six setting intros, free-rules and mini-agnostic intros, `/games/` description, TTRPG line, "Browse similar", TONKS page, `goobins-gits` tag.
7. **YouTube OAuth is expired.** `npm run youtube-auth` (Hobbinomicon channel) before the next write.
8. **Matt: 7 *(verify)* identities, 8 wave-3 one-liners, MESBG tier.** Comments moderation pending-notification (manual D1 SQL today).

## Blockers
—

## Recently done
- 12-08: Miniswap affiliate card on 9 game pages, legal pages updated, review-video script drafted, drafts previewable on `astro dev`. Committed to `dev`, not deployed.
- 11-17: Deployed `77fea54` ("By Matt Gilbert" footer byline). Strategy handoff folded in. Traffic baseline taken.
- 11-01: Deployed `89dbb2d` (CMON removal, TONKS Discord, Argatoria scale).

## Open questions (Matt)
- **12-08:** Keep Warcry and Underworlds on the AoS listings and Mordheim on Warhammer Fantasy? `voice.md` isn't in this repo (CLAUDE.md calls it the master copy): where does it live now? Wrangler isn't logged in, so the planner's today.html deploy fails.
- **11-17:** "Toolbox kit" and "Painting Old Miniatures" go on Alone in the Dungeon "i think". Confirm. The 1,711 baseline is not yet in `../strategy/`. TikTok trial from @hobbinomicon: who cuts the shorts, and when?
- **10-20:** TONKS play time? **10-19:** Is Goobinsgitz the Goobins Gits sculptor? Keep `indie-miniatures` or rename to `indie-models`?
- **Rounds 6-8:** the "Matt Gilbert" in KoW 4E and DreadBall credits · Firefight and X-Wing format, no `10mm` tag · small heroes (Deadzone, Walking Dead, KoW, SAGA, X-Wing, Bushido) · missing logos (Song of Blades, Sellswords, Cyberpunk CZ, Blood Eagle, DreadBall, Fantastic Battles) · designers *(verify)* (Cyberpunk CZ, Bushido, X-Wing 2E, Argatoria) · Cavatore's Conquest line, Brethren's studio, Steamforged's HQ.
- **Earlier:** see SESSION_LOG (release-rule pass on Here's the Ruckus, assorted links, logos, credits). Directory: a "big publisher" marker on cards?
- **Carried:** r/mordheim unconfirmed · `--verify-urls` checks `dist/` only.
