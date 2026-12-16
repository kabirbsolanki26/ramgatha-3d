# रामगाथा 3D – Publishing package

This package contains the original single-file game prepared for HTTPS web hosting and PWA installation.

## Files
- `index.html` – game
- `manifest.webmanifest` – installable app metadata
- `sw.js` – caches the app shell for repeat visits / basic offline shell support
- `icons/` – 192px and 512px app icons
- `privacy-policy.html` – current privacy information (update contact details before ad approval)

## Publish free with GitHub Pages
1. Sign in at https://github.com/ and create a **Public** repository, for example `ramgatha-3d`.
2. Upload every file and folder in this package to the repository root. Keep `index.html` at the root.
3. Open **Settings → Pages**.
4. Under Build and deployment, choose **Deploy from a branch**, select `main` and `/(root)`, then Save.
5. Wait for the deployment and open the Pages URL shown in Settings → Pages.
6. Test the URL on Android Chrome and desktop. Use HTTPS; PWA installation and service workers require HTTPS (localhost is the development exception).

## Publish on itch.io
1. Create a new project and choose **HTML** as the project type.
2. Upload a ZIP containing the contents of this package (the `index.html` must be at the ZIP root).
3. Enable the option to run the game in the browser, save, and test the page.
4. itch.io supports donations for HTML games; do not expect automatic ad revenue from itch.io.

## Important limitations
- Three.js and Google Fonts are loaded from external services, so the game still needs internet access to load those resources. The service worker caches the app shell, not those third-party files.
- Progress remains local to each browser/device. There is no cloud save, account, leaderboard, ad SDK, analytics or payment feature in this version.
- This package does not submit the game to GitHub, itch.io or Google Play automatically; you must sign in and upload it.
- Before adding AdSense/AdMob, update the privacy policy and follow the ad network's approval and implementation rules. Never click your own ads or encourage others to click them.
