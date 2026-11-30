# Hat Game

A phone-friendly, offline-first hat game. Round 1: describe it. Round 2: one word. Round 3: act it out.

## Put it online (GitHub Pages, free)
1. Create a new public repository on GitHub (e.g. `hat-game`).
2. Click **Add file > Upload files** and drag in everything from this folder (including `.nojekyll` if your computer shows hidden files; it is optional). Commit.
3. Go to **Settings > Pages**. Under "Build and deployment", choose **Deploy from a branch**, branch `main`, folder `/ (root)`, then Save.
4. After a minute your game is live at `https://<your-username>.github.io/hat-game/`.

## Play offline
1. Open that link on your phone while you have signal or wifi.
2. Wait for the page to load fully once. The game files are now saved on the phone.
3. Add it to your home screen (iPhone: Share > Add to Home Screen. Android: menu > Install app / Add to Home screen).
4. Switch on airplane mode and open it from the home screen to check it works.

## Updating later
After editing any file, change the cache name at the top of `sw.js` (`hatgame-v3` to `hatgame-v4`, and so on) so phones download the new version. Open the game once online to pick it up.

## Files
- `index.html` - the whole game
- `sw.js` - service worker that makes it work offline
- `manifest.webmanifest` - lets it install like an app
- `icon.svg`, `icon-192.png`, `icon-512.png`, `apple-touch-icon.png` - app icons
