# FREEWING

A standalone, offline-first writing PWA. It has no AI features, analytics, advertising, external fonts, remote scripts, or network APIs.

## Run locally
For a quick preview, open `index.html` in a modern browser. Core writing and local saving work in the browser. PWA installation and offline caching require serving it over HTTPS or localhost.

## Install as an app
1. Upload the contents of this folder to any static HTTPS host (or run on localhost).
2. Open the site in Chrome or Edge.
3. Use the browser's Install app / Add to Home Screen option.

## Privacy and storage
- Writing is stored in this browser's localStorage on this device.
- No account or server is used by the app.
- Clearing browser site data can erase writing. Use **Backup** regularly and keep the JSON file somewhere safe.
- The app does not encrypt local browser storage. Use device encryption and a secure device login for physical privacy.

## Backup
Use **Backup** to export all pages as JSON. Use **Restore** to import a backup. Individual pages can also be exported.

## Files
- `index.html` — complete application
- `manifest.webmanifest` — installable app metadata
- `sw.js` — offline application shell cache
- `icon.svg` — application icon

FREEWING is a personal writing tool. It does not generate, suggest, or rewrite creative content.
