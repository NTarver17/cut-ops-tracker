# Cut Ops Tracker

A mobile web app for cutting weight, built like a fighting game. Log calories eaten and burned, macros and weigh-ins. Each day you hit a deficit, you damage the current boss. Each boss you defeat unlocks a new scene, all the way to your goal weight.

## Features

- **Daily logging:** calories eaten, calories burned, protein, carbs, fats and weigh-ins
- **Net calories:** each day's deficit or surplus, with an estimated +/- in pounds (3,500 kcal ≈ 1 lb)
- **Real vs. estimated:** scale change between weigh-ins shown next to the calorie-based estimate
- **Macro bars:** progress against your protein, carb and fat targets
- **Boss campaign:** 5 lb per boss by default, across Scorched Outpost, Frozen Ridge, Neon District, Toxic Swamp, Storm Citadel and Volcano Core, then The Summit at your goal
- **Game layer:** XP, Marine-rank levels, a daily streak, 10 medals and a "Mission Complete" screen after every log
- **Live animations:** weather particles, an attacking boss, damage numbers and screen flashes (all respect "reduce motion")
- **Charts:** weight trajectory with a goal line, and a 7-day net-calorie chart

## Put it on GitHub Pages

1. Create a new repository on GitHub (for example `cut-ops-tracker`).
2. Upload every file in this folder to the root of the repo: `index.html`, `manifest.json`, `sw.js`, `apple-touch-icon.png`, `icon-192.png`, `icon-512.png`, `README.md`.
3. Go to **Settings → Pages**, set **Source** to **Deploy from a branch**, choose `main` and `/ (root)`, and save.
4. Wait a minute, then open `https://<your-username>.github.io/cut-ops-tracker/`.

## Install on iPhone

Open the link in Safari → **Share** → **Add to Home Screen**. It opens full screen with the Cut Ops icon and works offline after the first load.

## Notes

- Progress is saved in the browser on that device (localStorage). It does not sync between devices.
- Deleting the Home Screen app or clearing Safari website data erases progress.
- GitHub Pages sites on a free account are public: anyone with the link can open the app, but they only see their own (empty) progress, never yours.
- The 3,500 kcal ≈ 1 lb rule is an estimate. Compare it to your real weigh-ins over 2–3 weeks and adjust **Base burn** in Loadout settings until they line up.
