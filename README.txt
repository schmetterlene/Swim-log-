SWIM TRACKER — INSTALLATION

This is a small installable web app (PWA). It stores training entries in the browser on your device.

IMPORTANT:
- To install it as a Home Screen app on iPhone, it must be hosted on an HTTPS website.
- The ZIP is the app source. It is not an App Store app.
- Data is stored locally in Safari on that device. Use Progress > Export backup regularly.
- Do not clear Safari website data unless you have exported a backup.

EASIEST FREE HOSTING OPTION: GitHub Pages
1. On a computer, sign in to GitHub and create a new public repository, e.g. swim-tracker.
2. Upload all four files from this folder: index.html, manifest.json, sw.js, icon.svg.
3. In repository Settings > Pages, choose Deploy from a branch, select main and /(root), then Save.
4. Wait for GitHub to publish the site. Open the published https://...github.io/... URL in Safari on your iPhone.
5. Tap Share (square with arrow) > Add to Home Screen > Add.
6. Launch Swim Tracker from the new Home Screen icon.

The app caches its files after first visit, so the interface can work offline after it has loaded once. Export/import lets you move a backup between devices.
