21-Day Strong — phone-only PWA

Files:
- index.html: app
- manifest.webmanifest: install metadata
- sw.js: offline cache
- icon-192.png and icon-512.png: app icons

To install on Android without a computer:
1. Upload these files to a static HTTPS host (for example, a GitHub Pages repository).
2. Open the published HTTPS page in Chrome on your TECNO.
3. Open Chrome menu (⋮) > Install app (or Add to Home screen) > Install.
4. Open 21-Day Strong from the home screen once. After the first successful load, the service worker caches the app shell for offline use.

Progress and weight entries are saved in this browser's local storage. Do not clear Chrome site data if you want to preserve progress. This is a web app, not an APK.
