# Wilewicz Cards

The Wilewicz family card game: a rummy-style game with two decks and four jokers, where you need 51 points and a sequence to put down. Play against a bot, pass one device around, or play online with family in real time.

## Files
- `index.html`: the whole game (including sign-in and online play through Firebase)
- `manifest.webmanifest`, `sw.js`: let it install as an app and work offline
- `icon-*.png`, `apple-touch-icon.png`: app icons
- `firestore.rules`: the security rules to paste into Firebase (Firestore Database → Rules)

## Updating
Replace `index.html` with a new version and commit. Installed copies pick up the change the next time they're opened online (it may take one extra open to appear).
