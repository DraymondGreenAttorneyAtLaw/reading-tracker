# SHITIREAD

A single-file reading tracker (vanilla HTML/CSS/JS PWA) hosted on GitHub Pages. No build step, no dependencies.

## Files
| File | Purpose |
|---|---|
| `index.html` | The whole app: markup, styles, script |
| `sw.js` | Offline cache (cache-first). **Bump `CACHE` on every release** or installed copies keep the old app |
| `manifest.json` | Install name and theme colors |
| `icon-192.png`, `icon-512.png` | App icons |

## Deploy
1. GitHub repo, **Add file, Upload files**, drop all changed files, **Commit changes**.
2. Pages updates in about a minute. Open the app twice to pick up the new service worker.
3. Name or color changes in `manifest.json` only show on installed copies after uninstall and reinstall.

## Data
Everything lives in `localStorage` key `rpt_v4`, saved as one JSON object (`ST`). Use **Export** to back it up and **Import** to restore.

| Key | Holds |
|---|---|
| `reads` | `id` to `true` / `'reading'` / `false` |
| `dates` | `id` to finish date (`YYYY-MM-DD`) |
| `custom`, `order`, `cardOrder` | Added books and card layout |
| `rereads` | `id` to `{d, nx}`: re-read entries (`d` first-read date, `nx` no extra first-read row) |
| `topTen`, `topTens`, `rnk` | Rankings |
| `canon` | Favorites by decade |
| `goals`, `base` | Yearly goals and starting counts |
| `flags` | One-time migrations and `nolink` ids |

## Rules the app enforces
- 98 / 100 style count: only books that start on SHITTOREAD count toward the yearly goal. Prize and Canon check marks do not.
- Each card holds at most 3 unread books. Only **The Short List** may exceed that.
- Books with the same title are linked to their Pulitzer / Booker entry, except ids in `flags.nolink` (re-read copies) and the locked prize ids in `LOCKED` (`pz_2019`, The Overstory).
- Re-read: search a finished book on SHITTOREAD and tap **Re-read**. A copy starts on The Short List and logs again when finished.

## Release checklist
1. Bump `CACHE` in `sw.js`.
2. Open the app, check the five tabs on desktop and phone width.
3. Export, then Import, and confirm the counts match.
4. Upload every changed file.
