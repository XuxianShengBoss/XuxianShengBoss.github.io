# LIU Games homepage

Developer homepage for our Google Play games, served by GitHub Pages at
https://xuxianshengboss.github.io/

- `index.html` — homepage listing every live game with intro + Play links
  (links carry UTM referrer so installs from the site can be attributed).
- `games.json` — cross-promotion / recommendation feed shared by all games.
- `app-ads.txt` (root + per-game folders) — AdMob verification, do not move.

## Live games (2026-12-26)

| Game | Package |
|---|---|
| Merge Cats: Idle Boss RPG | com.mergecats.idlebossrpg |
| Sniper Shooting Games Offline | com.snipermaster.targetshootingsniper.com |
| Wood Mahjong: Tile Match | com.yuanshiliu.woodmahjong |

Unpublished / removed titles are intentionally not listed.

## In-game recommendation system (cross-promo)

Each game fetches `https://xuxianshengboss.github.io/games.json` and shows a
"More games" panel recommending our other titles:

1. Fetch on launch, cache 24h; bundle a fallback copy in the build.
2. Filter out the current game's own `package`, keep `status: "live"` only.
3. Sort by `weight` descending (raise weight to push a new launch).
4. Show on the home screen and/or level-complete screen, max once per
   session, never interrupt gameplay or stack with an ad.
5. Open `play_url` with a referrer so installs are attributable, e.g.
   `&referrer=utm_source%3Dmerge_cats%26utm_medium%3Dcrosspromo%26utm_campaign%3Dsniper`
   (source = the game showing the panel, campaign = the recommended game).
6. Track panel impressions / clicks with the game's analytics to tune weights.

Adding a new game = add one entry to `games.json` + one card to `index.html`;
every installed game picks it up on next fetch, no app update needed.
