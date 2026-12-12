# 🐦 Budgie

A free, cute and simple budgeting app that runs in your browser and installs like an app. No account, no server, no tracking. Your data stays on your own device.

## Features
- Dashboard with spending, savings, bills and net cashflow
- Monthly view with bill schedule, savings goal and all entries
- Budget limits per category, plus your own categories (name, emoji, limit)
- Receipts: log money in or out, and attach a photo that is saved to your computer
- Annual totals by category and month
- Print or save as PDF (monthly or annual)
- Backup and restore your data as a file
- Works offline once opened

## Put it online with GitHub Pages (free)
1. Create a GitHub account and a new **public** repository named `budgie`.
2. Click **Add file → Upload files** and upload everything in this folder (`index.html`, `manifest.webmanifest`, `sw.js`, the icons, `LICENSE`, `README.md`). Commit.
3. Go to **Settings → Pages**. Under **Build and deployment**, choose **Deploy from a branch**, pick `main` and `/ (root)`, then **Save**.
4. After a minute your app is live at `https://YOUR-USERNAME.github.io/budgie/`. Share that link.
5. Edit `LICENSE` and replace `YOUR NAME` with your name.

## How people install it
- **Android (Chrome):** open the link, tap the menu, then **Install app** or **Add to Home screen**.
- **iPhone/iPad (Safari):** open the link, tap **Share**, then **Add to Home Screen**.
- **Windows/Mac (Chrome or Edge):** click the install icon in the address bar.

## Good to know
- Data is stored in each person's browser (localStorage). Clearing browser data erases it, so use **Budgets → Save backup** regularly.
- Photos are not stored inside the app. They download to the device when you save an entry; only a small preview is kept.
- The cute heading font loads from Google Fonts when online. Offline, the app uses a fallback font.
- To publish on the Apple App Store or Google Play you would wrap this app with a tool such as Capacitor. Stores have their own fees and review rules.
- To release an update, change `const C='budgie-v1'` in `sw.js` to a new name (for example `budgie-v2`) so installed copies refresh.

## License
MIT. Free to use, share and change.
