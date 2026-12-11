# ORB Trading Journal

**Created by Abhijeet Goingade**

3-Minute ORB + Orderflow (Delta & Imbalance) trading journal for NIFTY & SENSEX weekly options.
Works as a mobile app (PWA) and can also be built as an Android APK.

- 60 trades, each with checklist, entry/exit, 3 charts and notes
- Summary after every 5 trades + all-trades summary
- No-trade days log
- Real PDF export (charts in full quality) — files named by date and trade number
- Works offline; data stays on your phone

## 1. Put it on GitHub
1. Create a free account at github.com, then **New repository** → name it `orb-trading-journal` → Public → Create.
2. Click **uploading an existing file**, drag in everything from this folder (including the `www`, `assets` and `.github` folders), then **Commit changes**.
   (On a phone it is easier from a laptop/PC browser. Tip: unzip first.)

## 2. Turn it into a mobile app (PWA) — easiest
1. In the repo go to **Settings → Pages → Source: GitHub Actions**.
2. Open the **Actions** tab, wait until "Deploy app to GitHub Pages" is green (1–2 min).
3. Your app address is `https://YOUR-USERNAME.github.io/orb-trading-journal/`
4. Open it in **Chrome on your phone** → menu (⋮) → **Install app** / **Add to Home screen**.
   The ORB logo appears as the app icon.

## 3. Optional: build an Android APK
1. Repo → **Actions → Build Android APK → Run workflow**.
2. When finished, open the run and download **ORB-Journal-APK** (contains `app-debug.apk`).
3. Install it on your phone (allow "install unknown apps").

## Folder guide
- `www/` — the app (index.html, icons, manifest, offline worker)
- `assets/` — logo used to generate the Android icon
- `.github/workflows/` — automatic publishing + APK build

## माहिती (मराठी)
1. GitHub वर नवीन repository बनवा आणि या फोल्डरमधल्या सर्व फाईल्स upload करा.
2. Settings → Pages → Source: **GitHub Actions** निवडा.
3. Actions टॅबमध्ये हिरवा टिक आल्यावर तुमची लिंक मिळेल. Chrome मध्ये उघडून **Install app** दाबा.
4. APK हवा असेल तर Actions → **Build Android APK** → Run workflow.

Created by Abhijeet Goingade
