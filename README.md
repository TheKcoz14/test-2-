# Testing all features  — Installable Web App (PWA)

## What is this?

This is a **Progressive Web App** that wraps **https://marchwoodseniorschool.vercel.app/** into a native-feeling mobile app.
Users can install it directly from their browser — no app store needed!

## How to deploy & use:

### Option 1: Deploy to Netlify (easiest, free)
1. Go to [app.netlify.com/drop](https://app.netlify.com/drop)
2. Drag and drop this entire folder
3. Your app is live! Share the URL with anyone

### Option 2: Deploy to Vercel
1. Push these files to a GitHub repository
2. Connect the repo to [vercel.com](https://vercel.com)
3. Deploy with default settings

### Option 3: Deploy to GitHub Pages
1. Push files to a GitHub repository
2. Enable GitHub Pages in Settings → Pages → Source: main branch

## How users install the app:

1. Open your deployed URL on a phone (Chrome on Android, Safari on iOS)
2. **Android**: An install banner will appear automatically, or tap ⋮ → "Add to Home Screen"
3. **iOS**: Tap the Share button → "Add to Home Screen"
4. The app now appears as a native icon — fullscreen, no browser UI!

## Configuration:
- Package: `com.example.all features`
- Version: 10
- Target URL: https://marchwoodseniorschool.vercel.app/
- Theme: #000000
- Orientation: sensor
- Full-screen: Yes
