# My Caravan Companion

A free, personal, offline-first caravan campsite logbook.

## What it does
- Stores campsite visits in the browser on this device.
- Records pitch number/type, dates, TV/Freesat, Wi-Fi, mobile network/signal, speed test, rating, return decision and notes.
- Search, edit and delete visits.
- Export a JSON backup and save it to Google Drive manually.
- Restore a previous JSON backup.

## Important privacy and backup notes
Your records stay in this browser on this device. They are not automatically uploaded or synchronised to Google Drive. Use **Export backup** regularly, then upload the downloaded JSON file to your Google Drive. To restore, download the backup from Drive and use **Restore backup** in the app.

Do not clear Chrome's site data unless you have a backup. Private/incognito browsing is not suitable for storing your logbook.

## Install as an Android app (free hosting route)
This is a Progressive Web App. For the install prompt and offline app shell, it must be served over HTTPS. One free option is GitHub Pages:
1. Create a GitHub account (if you don't already have one).
2. Create a new repository. If you want the app source private, note that GitHub Pages availability for private repositories depends on your plan; a public repository makes the app files publicly visible.
3. Upload `index.html`, `manifest.json`, and `sw.js` to the repository.
4. In repository Settings → Pages, enable deployment from the main branch/root.
5. Open the published HTTPS address in Chrome on Android, then Chrome menu → **Add to Home screen** or **Install app**.

The app's personal visit records are stored locally in your browser, not in the GitHub repository. Anyone who can access the public app URL can open a blank copy, but cannot see your local records unless you share your backup file.

This project has no paid services or subscription requirement. Free hosting provider terms and availability can change; the local data format remains exportable.
