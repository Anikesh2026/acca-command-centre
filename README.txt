ACCA Command Centre V6

This package fixes a V5 dashboard bug where the Rank Preparation renderer targeted the entire card instead of its inner results panel, removing the benchmark controls from the page. The rank card and its controls now remain in place.

To publish: replace index.html and sw.js in the root of your existing GitHub Pages repository. Keep manifest.webmanifest and the icons/ folder. Commit the changes and wait for GitHub Pages to deploy.

The app keeps the existing localStorage key: acca-journey-v1. Export a JSON backup before updating as a precaution. Study data remains local to each browser/device; it does not automatically sync between devices.
