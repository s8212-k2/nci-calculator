# NICU Meds — PWA Deployment Guide
© 2026 HK24X7. All Rights Reserved.

## Files in this package
```
nicu-pwa/
├── index.html      ← Main app (all logic + UI)
├── manifest.json   ← PWA identity (name, icons, colors)
├── sw.js           ← Service Worker (offline caching)
├── icon-192.png    ← App icon (Android home screen)
├── icon-512.png    ← App icon (splash screen)
└── README.md       ← This file
```

---

## Step 1 — Host on a server (HTTPS required for PWA)

Upload ALL files to your web server keeping the same folder structure.
The app MUST be served over **HTTPS** for the service worker to activate.

### Option A — Apache / Nginx (simplest)
Just drop all files into your web root:
```
/var/www/html/nicu-meds/
```
Then access via: `https://yourdomain.com/nicu-meds/`

### Option B — Free hosting (no server needed)
- **Netlify**: Drag & drop the folder at netlify.com/drop → instant HTTPS URL
- **GitHub Pages**: Push to a repo → enable Pages in Settings → free HTTPS
- **Vercel**: `npx vercel` in the folder → free HTTPS URL in 60 seconds

---

## Step 2 — Install on Android

1. Open **Chrome** on Android
2. Navigate to your URL (e.g. `https://yourdomain.com/nicu-meds/`)
3. A green **"Install NICU Meds App"** banner will appear at the bottom
4. Tap **Install** → app icon appears on home screen
5. Tap the icon — launches fullscreen like a native app ✅

### Manual install (if banner doesn't appear):
- Chrome menu (⋮) → **"Add to Home screen"**

---

## Step 3 — Install on iPhone / iPad

1. Open **Safari** (must be Safari, not Chrome)
2. Navigate to your URL
3. Tap the **Share** button (box with arrow)
4. Scroll down → tap **"Add to Home Screen"**
5. Tap **Add** → icon appears on home screen ✅

---

## Offline behaviour
After first visit, the app caches everything locally.
Users can open and use the calculator with **zero internet connection**.
Exports (Excel, HTML, Print) all work offline too.

---

## Updating the app
When you update `index.html`, change the cache version in `sw.js`:
```js
const CACHE_NAME = 'nicu-meds-v2';  // bump version number
```
Users will automatically get the update on next online visit.

---

## Technical notes
- Service Worker strategy: **Cache-first with background refresh**
- All calculations run 100% client-side (no data sent to server)
- Patient data never leaves the device
- Compatible: Chrome 67+, Safari 11.3+, Firefox 79+, Samsung Internet 8+
