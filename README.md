# Daniela's money plan

A one-page budget: money in (split into University savings, Emergency fund and Spending money), money out, moving money between jars, a monthly summary and history.

Everything she types is saved **only on her own phone or computer** (in the browser). The website files hold no money information at all.

## Put it online with GitHub Pages

1. On GitHub, create a new repository, for example `money-plan`.
2. Upload these six files to it: `index.html`, `sw.js`, `manifest.webmanifest`, `icon-180.png`, `icon-192.png`, `icon-512.png`.
   (Or from the terminal: `git init`, `git add .`, `git commit -m "First version"`, then push to the new repo.)
3. Go to **Settings → Pages**. Under "Build and deployment", choose **Deploy from a branch**, pick `main` and `/ (root)`, and save.
4. After a minute the address appears at the top of that page, like `https://YOUR-USERNAME.github.io/money-plan/`.

Note: on a free GitHub account the repository needs to be public for Pages to work. The site address is not listed anywhere and the page asks search engines not to index it, but anyone with the link could open the empty page. Her entries are never sent anywhere, so they stay private on her device.

## On her iPhone

1. Open the link in **Safari**.
2. Tap the **Share** button, then **Add to Home Screen**.
3. Open it from the new pink jar icon from now on. (Opening it from the Home Screen also keeps Safari from clearing the saved data.)

## Keeping her data safe

- Every few weeks: **Settings and backup → Download backup file**, and keep the file in Files, iCloud Drive or an email to herself.
- New phone or cleared browser? Open the site, choose **Open a backup file**, then **Restore from backup**.
- Each device keeps its own copy. Entries added on her phone won't appear on a laptop unless she restores a backup there.

## Updating the page later

Replace `index.html` in the repository with a new version, and change the version name at the top of `sw.js` (for example `money-plan-v4`) so her phone picks up the update. Her saved entries stay on her device and keep working.

`sw.js` lets the page open even when she has no internet connection.
