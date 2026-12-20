# SmartCalc Dukaan — Android App Starter Pack

## Folder Contents
- `www/index.html` — Complete mobile-first Dukaan Gram, EMI, GST & Discount Calculator web app.
- `privacy-policy.html` — Ready-to-host Privacy Policy (replace `your-email@example.com` with your email).
- `package.json` & `capacitor.config.json` — Ready Capacitor config for Android packaging.

## Quick Steps to Build Android App (.aab / .apk)
1. Install **Node.js** and **Android Studio** on your PC.
2. Open a terminal inside this folder and run:
   ```bash
   npm install
   npx cap add android
   npx cap open android
   ```
3. In Android Studio, wait for Gradle sync, add your **512x512 App Icon**, and optionally install `@capacitor-community/admob` to replace the bottom banner placeholder with your real AdMob Banner Unit ID.
4. Go to **Build → Generate Signed Bundle / APK → Android App Bundle (.aab)** to upload to Google Play Console.
