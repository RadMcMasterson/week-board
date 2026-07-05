# Week Board Deploy Kit

This folder is ready to upload to GitHub Pages.

Files:
- `index.html` — the Week Board app
- `manifest.json` — mobile/PWA metadata
- `service-worker.js` — simple offline cache
- `assets/` — app icons

## Manual GitHub Pages setup

1. Create a new GitHub repository named `week-board`.
2. Upload everything in this folder to the root of the repo.
3. Go to Settings → Pages.
4. Under “Build and deployment,” set:
   - Source: Deploy from a branch
   - Branch: main
   - Folder: /root
5. Save.
6. Open the GitHub Pages URL on your phone.
7. Add it to your home screen.

## Important

The app uses browser localStorage. Your data stays on the device/browser where you use it.
Use Export JSON from inside the app as a backup.
