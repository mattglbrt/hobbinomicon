# STATUS — The Hobbinomicon · updated 2026-12-29

## Now
**Live** (`main` @ `a6c5a0e`, deployed 12-29; `dev` = `main`). **119 games.** PSI mobile is 100.
- **Content posting starts Jan 1** (Matt, 12-29; replaces "week of Jan 4").
- **Motley Crews: Aurelia the Nymph (12-29).** The game page's December section and both _nubmark videos are live. The news post `src/content/news/motley-crews-aurelia-the-nymph.mdx` is **`draft: true`** until Matt reads it for voice. Preview on `astro dev` by URL.
- **Monster Friends:** the 1.5 post has been live since 12-11 (no newer release). The game page links the 12/14 core rules file and now shows ~$115 to start and free rules (on `/games/free-rules/`).
- **Miniswap:** cards on 9 game pages and the legal changes have been live since 12-11. The announcement is the review-video script (full of [FILL IN]s) and stays a draft until the video is filmed.
- **Game review:** 1 of 119 ticked (TONKS). Argatoria is half done.
- **Strategy (11-17, `../strategy/`):** high-production flagships, Pillage starter set first. Quick tips and vlogs go to Alone in the Dungeon.
- **Goals:** 1,000 subscribers and monetized (448 on 11-17), memberships at 500, 5,000 GA sessions a month (baseline 1,711 in the 28 days to 11-17).
- **Newsletter: first issue late January 2027** (Matt, 12-29). Matt transferred the publication to `mattglbrt` on 12-29. It still lives at `hobbinomicon.substack.com`, so the hardcoded signup forms keep working. `/newsletter/` says "late January 2027". Privacy 4.6 and Terms §6 name Matt Gilbert's @mattglbrt Substack as publisher and say issues may occasionally cover his other projects (both dated Dec 29). Never delete the publication.

`npm run refresh-vlogs` is load-bearing (Netlify-built vlogs have no transcript). `npm run build` rewrites `youtube-stats.json`; revert it before committing (`npx astro build` doesn't). npm 11 rewrites `comments-api/package-lock.json` (revert it). Port 4399 is often taken.

## Next (ranked)
1. **Matt: voice read of the Nymph post**, then publish: un-draft it, maybe set pubDate to 2027-01-01 so it leads on Jan 1, link it from the Motley Crews game page's December section, and deploy.
2. **Matt: open `https://miniswap.gg/us?ref=the-hobbinomicon` in a browser once** (curl gets a 403, likely bot protection). Read the card copy and legal text for voice.
3. **Matt: film the Miniswap review** (list a mini, buy some directly, eBay sold/fee numbers, store trade-in offer), then fill the [FILL IN]s and turn the script into the companion post.
4. **Overdue: recheck Hallowtide and Steel Psalm** against the release rule. Outlaws stays a draft until it delivers.
5. **Matt: finish the directory review in `GAME-REVIEW.md`** (Argatoria, then Blood Eagle). `node scripts/game-review.mjs`.
6. **YouTube OAuth is expired.** Run `npm run youtube-auth` (Hobbinomicon channel) before the next write.
7. **Matt: real-phone check and voice reads** (homepage, `/games/` drawer, setting intros, TONKS page, Monster Friends 1.5 post). Also: 7 *(verify)* identities, 8 wave-3 one-liners, MESBG tier.

## Blockers
—

## Recently done
- 12-29: Substack transferred; newsletter now says late January; privacy and terms updated. Motley Crews Nymph section live + draft news post; Monster Friends ~$115 to start, free rules, 12/14 core rules link. Orchestrator handoff folded in.
- 12-11: Monster Friends 1.5 news post + game page; deployed the Miniswap cards and legal pages.
- 12-08: Miniswap affiliate card, legal pages, review-video script drafted.

## Open questions (Matt)
- **12-29:** The 12-11 Monster Friends post still links the 12-11 core rules file (it still works). Repoint it to the 12/14 file?
- **12-11:** The 1.5 post doesn't claim what changed since 1.3 (there's no changelog). OK?
- **12-08:** Keep Warcry/Underworlds on the AoS listings and Mordheim on Warhammer Fantasy? `voice.md` isn't in this repo: where does it live now?
- **11-17:** "Toolbox kit" and "Painting Old Miniatures" go to Alone in the Dungeon? The 1,711 baseline isn't in `../strategy/` yet. TikTok trial: who cuts the shorts, and when?
- **10-20:** TONKS play time? **10-19:** Is Goobinsgitz the Goobins Gits sculptor? Keep `indie-miniatures` or rename it?
- **Carried:** r/mordheim unconfirmed · `--verify-urls` checks `dist/` only · a "big publisher" marker on cards?
