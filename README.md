# MediNest 🌷

A small family medicine planner that runs in your browser and installs like an app.

## Features
- Scan a medicine label, check the name, and search it on the web
- Plan doses by time and day for each family member
- Reminders while the app is open, or export them to your phone calendar
- Pill count with refill warnings, and expiry warnings
- PIN lock, with saved data encrypted on your device
- Backup and restore

## Install
- **Android or computer:** open the site in Chrome and choose **Install**.
- **iPhone or iPad:** tap **Share → Add to Home Screen**.

## Publish with GitHub Pages
1. Upload all files to the root of a public repository.
2. Go to **Settings → Pages → Deploy from a branch → main → / (root)**.

## Settings in `app.js`
- `WEB3_KEY`: access key from web3forms.com, needed for contact messages and ratings.
- `DONATE_URL`: your Ko-fi or other donation link. The Support button is hidden while empty.

After changing any file, update the version name in `sw.js` so saved copies are replaced.

## Privacy
- Medicines and names are stored only in your browser.
- Backup files are **not** encrypted. Keep them private.
- A web search sends the medicine name to your chosen search engine.
- Contact messages and ratings are sent through Web3Forms.
- The label reader and fonts are downloaded from the internet.

## Limits
- No sync between devices.
- No reminders while the app is closed, unless added to your calendar.
- Scanned text can be wrong. Always check the label.

## Disclaimer
MediNest is a reminder and record helper, not medical advice. Ask a pharmacist or doctor about your medicines.
