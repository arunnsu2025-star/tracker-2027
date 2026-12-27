# Rebuild 2027 — Upgraded Life Planner & Multi-Device Guide

Your original tracker (`Rebuild 2027 (1).html`) used Claude's internal Artifact database (`window.claude.use("db")`), which silently fell back to device-only `localStorage` outside Claude.

This upgraded version keeps your obsidian + soft pink glass aesthetic while adding high-impact features **and** true multi-device sync with zero server maintenance.

---

## Files Included
- `index.html` — Complete self-contained tracker (works standalone or hosted)
- `manifest.webmanifest` — Lets you install it as an app on iOS, Android, Mac, and Windows
- `sw.js` — Offline caching (works on planes/spotty Wi-Fi, syncs when back online)
- `icon.svg` — App icon for home screen / desktop shortcut

---

## Best Way to Use From Multiple Devices (Free, 2-Minute Setup)

### Step 1: Host the App on a Private/Public Static URL (Free)
Pick **one** of these (no backend needed):
1. **GitHub Pages (Recommended)**
   - Create a GitHub repo (e.g. `rebuild-2027`), upload `index.html`, `manifest.webmanifest`, `sw.js`, and `icon.svg`.
   - Go to **Settings → Pages → Deploy from branch (`main` / root)**.
   - Your personal URL will be `https://<your-username>.github.io/rebuild-2027/`.
2. **Netlify Drop / Cloudflare Pages**
   - Drag this folder into [app.netlify.com/drop](https://app.netlify.com/drop) (free HTTPS URL in 10 seconds).

> **Tip:** Your data is **NOT** stored on the website — it stays privately in your browser + your private GitHub Gist or Firebase project.

### Step 2: Install on Phone & Laptop (Feels Native)
- **iPhone / iPad (Safari):** Open the URL → **Share** → **Add to Home Screen**.
- **Android (Chrome):** Open the URL → menu `⋮` → **Install app** / **Add to Home screen**.
- **Laptop (Chrome / Edge / Safari):** Click the install icon in the address bar (or File → Add to Dock on macOS).

### Step 3: Turn On Cloud Sync (Choose One)
Open **Sync & Settings** (bottom-left rail on desktop, top-right pill on mobile) → **Cloud Sync**:

1. **GitHub Gist Sync (Recommended — Private & Free)**
   - Create a token at [github.com/settings/tokens/new](https://github.com/settings/tokens/new) with **only** the `gist` scope.
   - Paste the token in **Rebuild 2027** and click **Save & Sync**. Leave Gist ID blank on your first device — it automatically creates a **private** Gist (`rebuild2027.json`).
   - Copy the generated **Gist ID**, then open the app on your phone and enter the same token + Gist ID.
   - Changes automatically merge per record (using timestamps + delete tombstones), so offline edits on phone and laptop combine cleanly without losing data!

2. **Firebase Firestore (Free Spark Tier — Near Real-Time)**
   - Create a free Firebase project → enable **Cloud Firestore**.
   - Paste your web app config JSON + a private Sync Key (6+ chars) on each device.
   - Auto-syncs on edit, tab focus, and every 30 seconds.

3. **Zero-Account Option (Manual Backup)**
   - Use **Backup → Export JSON** / **Import & Smart Merge** (or **Export CSV** for Google Sheets/Excel).

---

## Migrating Data From Your Old File
If you already saved entries in your original `Rebuild 2027 (1).html`:
- This upgraded app reads the exact same `localStorage` key (`rebuild2027`) automatically — nothing is lost!
- If opening from a new URL (e.g. GitHub Pages), copy your old data once from browser DevTools (`copy(localStorage.getItem('rebuild2027'))`) and paste/import it via **Sync & Settings → Backup → Import & Smart Merge**.
