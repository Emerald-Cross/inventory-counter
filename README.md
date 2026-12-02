# Inventory Counter

A mobile-friendly directory of photo-based inventory counters for GitHub Pages.

## Existing shelf
- **03B3**: [shelf_03B3_inventory_counter.html](./shelf_03B3_inventory_counter.html) — 12 bins, embedded image, direct entry, +/- counting, CSV export.

## Add another shelf
1. Photograph the shelf straight-on and upload it in ChatGPT.
2. Ask to add the photo to this repository as another inventory counter.
3. Identify each bin, set marker positions and labels, and create a new self-contained `shelf_<ID>_inventory_counter.html`.
4. Add a card in `index.html` pointing to the new page.
5. Test on mobile and desktop, then merge/deploy.

Each shelf should use its own localStorage key (for example `inventory-shelf-03B4`) to prevent counts colliding.

## Deployment
GitHub Pages: Settings → Pages → Deploy from a branch → main / (root). Once merged to main, the directory is at `https://emerald-cross.github.io/inventory-counter/`.

## Data and privacy
The site is public if published with GitHub Pages. Counts are browser-local, not centrally synced. Use CSV exports as backups. Avoid publishing sensitive shelf labels or photographs.
