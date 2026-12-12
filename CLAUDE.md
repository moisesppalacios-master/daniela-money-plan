# Daniela's money plan

A one-page personal budget website for Daniela, a young person with her first paycheque. Hosted on GitHub Pages, opened on her iPhone from the Home Screen.

## How it works
- Everything is in `index.html` (HTML, CSS and JavaScript in one file). No build step, no framework.
- Money in is split into three jars: University savings (`uni`), Emergency fund (`emerg`), Spending money (`spend`). Default split 50/20/30, changeable in Settings.
- Money out is logged against a jar with a category. Money can also be moved between jars.
- Data is saved only in her browser (localStorage key `money-plan-v1`). Nothing is sent to any server. Backups are a JSON file she downloads and restores.
- Amounts are stored as whole cents. Currency is Canadian dollars (en-CA).
- `sw.js` makes the page work offline. `manifest.webmanifest` and the `icon-*.png` files are for "Add to Home Screen".

## Rules when changing things
- Never change the localStorage key or the shape of saved entries without converting old data, so her saved budget keeps loading.
- After any change to `index.html`, bump the version name at the top of `sw.js` (e.g. `money-plan-v4` → `money-plan-v5`) so her phone picks up the update.
- Keep it one file and mobile-first: it must work at 375px wide on an iPhone.
- Colours: a soft light pink look. Background `#FFE9EF`, panels `#FFDDE6`, buttons and accent `#FFC2D1`, jars `#FFB3C6` / `#FFC9D6` / `#FFDDE6`, dark text `#4A1A2A`. Keep text dark enough to read on the pinks.
- Keep the language friendly and simple; she is new to budgeting.
- After changes, commit with a short message describing what changed and push to `main` so GitHub Pages updates.
