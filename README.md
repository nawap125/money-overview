# Money Overview Private

A simple money overview built for weekly pay: what's left each month,
which bills are due before your next settlement and whether your bank
balance covers them, Personal/Family/Business bills, settlement median
and trend, tax set-aside per settlement, buffer runway in weeks of
bills, deductions, account balances, truck lease/funds, and a
zero-based Budget tab that reconciles against your real bills and
income (spent resets monthly, planned carries over).

This repository is the **public app shell**. It ships completely blank:
no names, no bills, no balances, no accounts. Everything you enter is
yours and stays on your device.

## Privacy

- Entries save only in your phone/browser storage (`localStorage`).
  Nothing is sent to a server. Optional Google sign-in in Settings
  reads only your own Drive backup file (read-only) to restore it.
- The only way data leaves the device is when **you** tap
  "Back up to Google Drive" and choose where the backup file goes.
- Backup is manual, not automatic sync. Restore reads that file back
  and asks before replacing what is on the phone.
- Clearing browser/site data deletes the on-device copy, so keep a
  Drive backup.
- Do not commit your real numbers, backup files, or screenshots with
  balances to this public repository.

## Use it

Open the GitHub Pages site for this repository in Safari (iPhone) or
Chrome (Android), then:

- **iPhone:** Share button → **Add to Home Screen** → Add.
- **Android:** menu (⋮) → **Add to Home screen** / **Install app**.

It then opens full-screen like an app and works offline after the
first load.

First steps inside the app:

1. Add your bills in Personal, Family, and Business.
2. Tap **+ Money in** when income lands.
3. Set your buffer goal and tax percentage on the Overview page.
4. In Settings (gear, top right), tap **Back up to Google Drive**
   after setup, and again after big changes.

## Host your own copy (GitHub Pages)

1. Create a new **public** GitHub repository (for example
   `money-overview`).
2. Upload every file in this folder to the repository root:
   `index.html`, `manifest.webmanifest`, `sw.js`, `icon.svg`,
   `README.md`, and `.nojekyll`.
3. In the repository, go to **Settings → Pages**.
4. Under **Build and deployment**, choose **Deploy from a branch**,
   branch `main`, folder `/ (root)`, then **Save**.
5. Wait a minute, refresh the Pages settings, and open the site URL
   shown there (`https://<username>.github.io/<repository>/`).
6. Open that URL on your phone and Add to Home Screen as above.

Note: GitHub Pages sites are public. That is safe here only because
this shell contains no personal data. Your entries never go to GitHub;
they live on your phone and in your own Drive backup.

## Files

- `index.html` — the whole app (structure, styles, logic).
- `manifest.webmanifest` — install/home-screen metadata.
- `sw.js` — offline cache (service worker).
- `icon.svg` — app icon.
- `.nojekyll` — serve files exactly as-is on GitHub Pages.
