# FolioEdit — Installable Mobile App (PWA Package)

This package turns **FolioEdit** into an installable mobile app with its own home-screen icon, standalone full-screen mode (no browser address bar), Night Mode, and offline caching.

## Included Files
- `index.html` — Full FolioEdit app with mobile/iOS/Android app headers & service worker registration
- `manifest.json` — App name, colors, standalone launch mode, and icons
- `sw.js` — Offline caching service worker
- `icons/icon-192.png` & `icons/icon-512.png` — Home screen app icons

## Option 1: Install Directly on Your Phone (Fastest, Free)
Mobile browsers require `https://` to install a PWA. Unzip this folder and drag it onto a free static host such as **Netlify Drop** (https://app.netlify.com/drop) or **GitHub Pages** / **Cloudflare Pages**.

- **iPhone / iPad (Safari):** Open your hosted URL → tap the **Share** button → tap **Add to Home Screen** → tap **Add**.
- **Android (Chrome):** Open your hosted URL → tap the **⋮ menu** → tap **Install app** (or **Add to Home screen**).

FolioEdit will appear on your home screen just like a native app.

## Option 2: Package as a Native APK (Android) or IPA (iOS)
If you want an `.apk` file or App Store / Play Store listing:
- **No-code route:** Paste your hosted HTTPS URL into **PWABuilder** (https://www.pwabuilder.com/) to generate a signed Android `.apk`/`.aab` or iOS wrapper package.
- **Developer route (Capacitor):**
  ```bash
  npm init -y
  npm install @capacitor/core @capacitor/cli @capacitor/android @capacitor/ios
  npx cap init FolioEdit com.yourname.folioedit --web-dir .
  npx cap add android
  npx cap open android
  ```
