# SYSTEM — Personal Command Centre

A static, installable Progressive Web App (PWA) for Notes, To-Do, Calendar, Profile and JSON backup.

## Deploy to GitHub Pages
1. Create a new GitHub repository (for example `system-app`).
2. Upload **all files in this folder** to the repository root.
3. Open repository **Settings → Pages**.
4. Under Build and deployment, choose **Deploy from a branch**.
5. Select `main` and `/ (root)`, then Save.
6. Wait for GitHub Pages to publish and open the provided HTTPS URL.

## Install on iPhone 13
1. Open the published HTTPS URL in Safari.
2. Tap Share → Add to Home Screen.
3. Name it SYSTEM and tap Add.
4. Launch SYSTEM from the Home Screen.

## Data & backups
- Data is saved in localStorage in the browser's origin on this device.
- The app shell is cached for offline use after the first successful online load.
- Use Backup → Export Backup regularly and save the JSON file in the iPhone Files app.
- Import replaces the current local data after confirmation.
- Do not clear Safari website data unless you have exported a backup.

## Notes
- No account, server, external library, paid service or cloud database is required.
- This is local browser storage, not encrypted storage. Anyone with access to the unlocked device/browser profile may be able to access it.
- A backup file is a portable copy of your data; keep it somewhere safe.

## Version 3.0 visual refresh
This release replaces the earlier muted all-dark card treatment with a stronger editorial monochrome system: charcoal canvas, bright ivory content cards, black folder tiles, more pronounced typography and higher-contrast controls. The data model and localStorage key remain unchanged.

If the installed PWA still shows an older cached appearance, close SYSTEM, open its GitHub Pages URL in Safari while online, refresh once, then relaunch from the Home Screen. Export a backup before any browser-data cleanup.
