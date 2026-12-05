# LAST ZONE — Browser Game

A static HTML/CSS/JavaScript arcade game packaged as an installable Progressive Web App (PWA).

## Files
- `index.html` — game, responsive layout, audio synthesis and fullscreen control
- `manifest.webmanifest` — install name, icon, orientation and splash/background colors
- `sw.js` — offline cache for the game and app icons
- `icons/` — app icons for browser tabs, Android-style install prompts and iOS home screen

## Test locally
A service worker needs HTTPS or localhost. From this folder, run a local static server, for example:
```bash
python -m http.server 8000
```
Then open `http://localhost:8000` in your browser.

## Publish with GitHub Pages
1. Create a GitHub repository named `last-zone-game`.
2. Upload the contents of this folder to the repository root. Make sure `index.html` is at the top level.
3. Open repository **Settings → Pages**.
4. Under **Build and deployment**, choose **Deploy from a branch**.
5. Choose branch `main` and folder `/ (root)`, then Save.
6. Wait for the Pages deployment and open the URL shown in the Pages settings.

## Install on a phone
- Open the published HTTPS website in a supported mobile browser.
- Android/Chrome: use the browser's **Install app** or **Add to Home screen** option. The in-game Install button appears when the browser offers the install prompt.
- iPhone/iPad Safari: use **Share → Add to Home Screen**.
- The app icon and manifest provide the install branding. The first game screen is the in-app splash/start screen.

## Audio and controls
- Sound and music are synthesized by the browser using Web Audio; no external audio files are required.
- Tap **SOUND ON/OFF** to control audio. Browsers only allow audio after a user gesture, so music starts after Start Game.
- Use **FULL SCREEN** for an immersive view where supported.
- Desktop: WASD/arrow keys, mouse aim, click or Space to launch arcade pulses.
- Touch devices: direction pad to move, tap/drag arena to aim and launch a pulse, or use the PULSE button.

## Notes
- Publish the full folder, not just `index.html`; the manifest, icons and service worker are needed for PWA features.
- GitHub Pages sites are public. Do not upload private information.
