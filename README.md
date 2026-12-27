# DAVILA SYSTEM 2.0

Personal fitness and workout progression tracker.

## Files
- `index.html` — main application (includes the interface, app logic, and embedded ARISE audio).
- `manifest.json` — installable web app metadata.
- `sw.js` — service worker for basic offline caching.
- `icon.svg` — app icon.

## Publish with GitHub Pages
1. Create a GitHub repository.
2. Upload all four files to the repository root (not inside another folder).
3. Open **Settings → Pages**.
4. Under **Build and deployment**, choose **Deploy from a branch**.
5. Select branch **main** and folder **/(root)**, then press **Save**.
6. Wait for the Pages URL to appear.

## Notes
- Player data and remembered login are stored locally in the browser on that device. They are not synced between devices or browsers.
- Clearing browser site data can remove saved progress and remembered login. Use the app's export feature for backups if available.
- The service worker may keep an older version cached briefly after an update. Refresh the site after deployment; if it still shows the old version, clear the site's browser cache/storage and reload.
