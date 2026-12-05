# LifeOS — Offline personal tracker

A static, installable PWA for nutrition, personal finance, fitness, study and tasks.

## Files

- `index.html` — the complete application (HTML, CSS and JavaScript).
- `manifest.webmanifest` — install metadata.
- `sw.js` — offline app-shell cache. It does not store tracker records.
- `icon-192.png`, `icon-512.png` — app icons.

## Publish on GitHub Pages

1. Create a GitHub repository.
2. Upload all app files to the repository root (keep their names and relative paths).
3. In **Settings → Pages**, choose the branch and `/ (root)` folder, then save.
4. Open the published HTTPS URL once while online. The service worker installs and caches the app shell.
5. Open the app again; it can then load offline. Use the browser's **Install app** option when available.

GitHub Pages supports HTTPS, which is required for service workers outside localhost.

## Data workflow

1. When entering, choose **Restore a backup** and upload your most recent LifeOS JSON file, or choose **Create empty workspace** for a new start.
2. Use the app during the session. Tracker data is held in JavaScript memory only.
3. Before leaving, press **Export JSON** and keep the downloaded file somewhere safe.
4. Next time, restore that JSON file at the entry screen.

A browser leave/refresh warning appears when you have made changes since the last export. Browsers do not let a web app force a JSON download automatically during tab close, so you must export manually.

## Privacy and storage

The app contains no remote scripts, third-party libraries, APIs, authentication, database, localStorage or IndexedDB. The service worker caches only the static app files. GitHub Pages, as the hosting provider, still processes ordinary website request logs; see GitHub's privacy documentation for its hosting practices.

Nutrition figures are manual user entries. Currency transactions are manual. No bank connection or online food database is included.
