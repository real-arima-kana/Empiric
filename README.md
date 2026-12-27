# EMPIRIC

A minimalist habit-building PWA with two challenge shapes: the original 30-day Pyramid and Build & Hold.

## Deploy to GitHub Pages

1. Create a public GitHub repository (e.g. `empiric`).
2. Upload all five files from this folder to the repository root.
3. In **Settings → Pages**, select **Deploy from a branch**, choose `main` and `/ (root)`, and save.
4. Open `https://YOUR-USERNAME.github.io/empiric/` on your phone. Add it to your home screen from the browser's share/menu controls.

## Rules

The original Pyramid starts with two habits: Habit 1 is answered on Day 1, and Habit 2 becomes active on Day 2. Each following day adds one new habit for the next day. Build & Hold starts with one habit on Day 1, introduces another every other day (Days 3, 5, 7, ...), then holds the selected maximum for 10 additional days beginning the day after the final habit is introduced. The maximum is selectable from 3 to 20 (default 5). Unanswered check-ins are recorded as No at the next 4 AM local-time boundary. Past days cannot be edited. The original 30-day Pyramid contains 465 blocks.

## Storage

All data is stored in browser localStorage, not synced between devices. Settings provides JSON export/import. Keep regular backups. The 4 AM boundary is calculated when the app is opened or resumed, rather than requiring background execution.

## Preview

The home page has a preview mode showing all 30 rows. It does not change challenge progress.

## Version 1.1

Refined forest-green palette, SOLO LEVELING branding, animated interactions, and a mobile keyboard fix (the app no longer re-renders on viewport resize).

## Version 1.2

Home fits the viewport, pending check-in badge, selectable list/swipe check-in, optional bottom-up pyramid build, cascaded screen entrances, and isolated demo presets with next-day simulation. Debug data uses a separate localStorage key.


## Challenge shapes

- **Pyramid:** the original 30-day progression, unchanged.
- **Build & Hold:** start with one habit on Day 1; add one every other day until the chosen maximum (3–20, default 5), then maintain the full set for 10 further days. For example, a five-habit challenge introduces habits on Days 1, 3, 5, 7 and 9, then holds all five from Days 10–19.

Challenge type and maximum habit count are included in JSON backups. Older backups remain compatible and are treated as Pyramid challenges.
