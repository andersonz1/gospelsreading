# 📱 Gospels 2027 App — iOS & Android Setup Guide

This project is configured as a cross-platform application that can run directly on **Apple (iOS / iPadOS / macOS)** and **Android** using two approaches:
1. **Instant Web App / PWA (No compile needed, offline ready)**
2. **Native iOS & Android App using Capacitor (Xcode & Android Studio)**

---

## 🚀 Option 1: Instant PWA Install on Apple & Android (Easiest)

The application includes an offline Service Worker (`sw.js`) and Web Manifest (`manifest.json`).

### 🍏 On Apple iPhone & iPad (Safari):
1. Open [`index.html`](index.html) or host it on your local network / GitHub Pages / Vercel / Netlify.
2. In Safari, tap the **Share** button (box with an arrow pointing up at the bottom).
3. Scroll down and tap **"Add to Home Screen"** (`+`).
4. Tap **Add**.
5. The **Gospels 2027** app icon will appear on your Home Screen and run as a standalone app with safe-area support, offline caching, and persistent progress tracking.

### 🤖 On Android (Chrome / Brave):
1. Open the URL in Chrome.
2. Tap the **"Install App"** prompt that appears at the top banner (or tap the 3 dots menu &rarr; **"Add to Home screen" / "Install app"**).
3. The app is installed as a native web APK with offline support.

---

## 🛠️ Option 2: Native Build via Capacitor (Xcode / Android Studio)

If you want native `.ipa` or `.apk` binaries for the App Store / Google Play:

### Prerequisites
* Node.js (v18+)
* **For iOS:** macOS with Xcode installed + CocoaPods
* **For Android:** Android Studio + Android SDK

### Steps to build:

1. **Install Capacitor dependencies:**
   ```bash
   npm install
   ```

2. **Add iOS platform:**
   ```bash
   npm run cap:add:ios
   npm run cap:open:ios
   ```
   * This will open the native project in **Xcode**.
   * Select your simulator or plugged-in iPhone and click **Run** (or Archive for App Store).

3. **Add Android platform:**
   ```bash
   npm run cap:add:android
   npm run cap:open:android
   ```
   * This will open the project in **Android Studio**.
   * Click **Run** on your connected Android device or build a signed `.apk` / `.aab`.

4. **Syncing changes:**
   Whenever you make edits to `index.html`, sync them with:
   ```bash
   npx cap copy
   ```

---

## 📁 Project Structure

```
├── index.html                 # Main cross-platform app interface & offline logic
├── manifest.json              # Web App Manifest for mobile launchers
├── sw.js                      # Service Worker for offline asset caching
├── capacitor.config.json      # Capacitor native bundle configuration
├── package.json               # Node & Capacitor project scripts
├── icons/
│   └── icon.svg              # App Icon (vector)
├── gospels_reading_plan_niv_2027.md   # Markdown reading plan
└── gospels_reading_calendar_2027.md   # Monthly calendar grid (markdown)
```
