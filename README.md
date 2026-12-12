# JSD Advanced Secret Calculator — PWA

## Upload these files to the ROOT of your existing GitHub repository
- `index.html`
- `manifest.webmanifest`
- `service-worker.js`
- `icons/icon-192.png`
- `icons/icon-512.png`
- `icons/icon-maskable-512.png`

Keep the `icons` folder structure exactly as shown.

## GitHub Pages
Repository → Settings → Pages → Deploy from a branch → `main` → `/(root)`.
Wait for deployment to finish.

## Install on Android
1. Open the real GitHub Pages HTTPS URL in Chrome.
2. Open Chrome menu (⋮).
3. Choose `Install app` or `Add to Home screen`.
4. Confirm installation.

## APK
A PWA install creates an Android app-like install, not a standalone APK file. To produce an APK, use PWABuilder after the real HTTPS site is live, and complete Android package/signing steps. Do not share signing keystores or passwords.
