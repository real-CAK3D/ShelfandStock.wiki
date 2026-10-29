# Development

Vanilla JavaScript modules, no build step.

```
www/js/store.js          state, persistence, migrations, matching logic
www/js/data/foods.js     food catalog (category, emoji, storage times, aliases)
www/js/data/recipes.js   built-in recipes
www/js/data/layout.js    storage zones/sections and default placement
www/js/views/kitchen.js  the walk-around rooms (ROOMS) and storage interiors
www/js/services/         Open Food Facts, TheMealDB, household sync
```

Run locally: `npx http-server www -p 5290 -c-1`

- **Add a food:** one row in `foods.js`.
- **Add a recipe:** one object in `recipes.js`; ingredient names resolve against the catalog.
- **Change the kitchen drawing:** edit `ROOMS` in `kitchen.js` (boxes are left/top/width/height in %) and the zones in `layout.js`.
- **Change the saved data shape:** bump `VERSION` in `store.js` and add a migration.

Deployed to Vercel from this repo (`vercel.json` serves `www/`).
