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


Version 2 upgrades:
- Smart daily study planner with checkable tasks
- Weekly analytics comparing the latest 7 days with the previous 7 days
- Topic mastery indicator based on learned chapters, question completion and revision steps
- Five-step spaced revision intervals (1, 3, 7, 14 and 30 days)
- Full-mock score comparison and personal benchmark tracker
- XP and achievement badges
- Existing study data key is preserved: acca-journey-v1

The mastery and rank-preparation indicators are personal planning tools, not ACCA score or rank predictions.
