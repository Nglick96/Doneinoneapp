# Done In One® Patient App — Capacitor Project

## Project Structure
```
doneinone-capacitor/
├── www/
│   └── index.html        ← Your app (edit this!)
├── capacitor.config.json ← App config
├── package.json
└── README.md
```

## Quick Start

### 1. Install dependencies
```bash
npm install
```

### 2. Add platforms
```bash
npx cap add ios
npx cap add android
```

### 3. Sync web files to native projects
```bash
npx cap sync
```

### 4. Open in Xcode or Android Studio
```bash
npx cap open ios
npx cap open android
```

---

## Editing the App

**To make changes:**
1. Edit `www/index.html` (HTML, CSS, JS all in one file)
2. Run `npx cap sync` to push changes to iOS/Android
3. Rebuild in Xcode/Android Studio

That's it — no framework, no build step, just edit and sync.

---

## App Details
- **App ID:** com.doneinone.patientapp
- **App Name:** Done In One
- **Web Directory:** www/
- **Background Color:** #0a1628 (navy)
- **Accent Color:** #84cc16 (lime)

## Requirements
- Node.js 16+
- For iOS: Xcode 14+, macOS, Apple Developer account
- For Android: Android Studio, JDK 17+

## App Store Info
- **iOS Bundle ID:** com.doneinone.patientapp
- **Android Package:** com.doneinone.patientapp
