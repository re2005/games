# Automagis games

One page with all our browser games: https://games.automagis.space

| Game | Where it lives |
|---|---|
| Princess bubble pop | `public/princess/` (this repo) |
| Move the Cursor | `public/move-the-cursor/` (this repo) |
| Toddler Tap | source in `../pixijs`, built into `public/toddler-tap/` |
| Saltline | own repo, https://saltline.automagis.space |
| OffRoadWorld | `../block-city-drive`, https://race.automagis.space |
| Block City Drive | `../block-city-drive`, https://block-city-drive.re2005.workers.dev |
| Copper Gulch | `../super-off-road-cursor`, https://copper-gulch.automagis.space |

## Work on it

Plain HTML with no build step.

```bash
npx wrangler dev      # local copy at http://localhost:8787
npx wrangler deploy   # puts it online
```

To add a game, put it in `public/<name>/` (or host it elsewhere), save a 960x600 picture in `public/pictures/`, and add a line to `public/index.html`.

To update Toddler Tap after changing its source:

```bash
(cd ../pixijs && npx vite build --base=/toddler-tap/ --outDir ../games/public/toddler-tap --emptyOutDir)
sed -i '' 's#`/animals/#`/toddler-tap/animals/#g' public/toddler-tap/assets/index-*.js   # the source asks for /animals/ at the site root
```
