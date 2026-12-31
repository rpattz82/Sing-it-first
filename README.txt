# Sing It First — Build 06

**Beat the buzz. Own the song.**

## Files
- `index.html` — the game
- `manifest.webmanifest` — installable web app metadata
- `sw.js` — service worker and cache version `sing-it-first-v06`
- `icon.svg` — app icon

## Publish on GitHub Pages
Upload all four files to the root of the `main` branch of the `Sing-it-first` repository, replacing the previous versions. Keep the filenames exactly as shown.

## Build 06 changes
- Smart leaderboard: no crown is shown before anyone has scored.
- The highest scorer is highlighted; tied highest scorers are marked as joint leaders.
- Winner screen highlights the winner (or joint winners).
- Preserves the 3-second automatic next challenge after a correct answer.
- Updates the service-worker cache name to v06 so devices can refresh to the new version.

## Important
This remains a single-device prototype. Players take turns using the same device; live multi-phone multiplayer, accounts, payments and server-side buzzer arbitration are not included.
