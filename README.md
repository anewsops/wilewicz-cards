# Wilewicz Cards

The Wilewicz family card game: a rummy-style game with two decks and four jokers, where you need 51 points and a sequence to put down. Play against a bot or pass one device around the family.

## Files
- `index.html`: the whole game
- `manifest.webmanifest`, `sw.js`: let it install as an app and work offline
- `icon-*.png`, `apple-touch-icon.png`: app icons

## Updating
Replace `index.html` with a new version and commit. Installed copies pick up the change the next time they're opened online (it may take one extra open to appear).

Games, scores and hand order are saved on each device.
