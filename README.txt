ACCA COMMAND CENTRE — iPHONE PWA

PACKAGE CONTENTS
- index.html: dashboard
- manifest.webmanifest: install metadata
- sw.js: offline app-shell cache
- icons/: iPhone and PWA icons

INSTALL ON IPHONE
1. Upload the contents of this folder to an HTTPS static host (for example GitHub Pages or Netlify).
2. Open the deployed HTTPS URL in Safari on your iPhone.
3. Tap Share > Add to Home Screen.
4. Leave Open as Web App enabled if offered, then tap Add.

OFFLINE AND SAVED DATA
- The service worker caches the app shell after the first successful online visit.
- Study data is stored in local browser storage on that device.
- Your PC and iPhone do not automatically sync.
- Use Backup & restore > Export backup on one device, then Import backup on the other.
- Export backups regularly.

IMPORTANT
A service worker requires HTTPS (or localhost). Opening index.html as a file:// document will not install offline PWA support.
