# PITCH/SLIP — Android & iOS App Package

## What this is (read this first)

I can't compile a real `.apk` (Android) or `.ipa` (iOS) in this environment —
iOS builds require Xcode, which only runs on macOS, and a distributable
Android build needs the Android SDK, neither of which is available here.

What I've built instead is a **Progressive Web App (PWA)** — the same tool,
packaged so it installs like a real app on both platforms: home-screen icon,
full-screen (no browser bar), works offline once loaded. This is the standard
way to ship one tool to Android + iOS without maintaining two native codebases,
and it needs zero app-store review to use immediately.

If you later want an actual Play Store / App Store listing, this same code can
be wrapped with a tool like Capacitor — happy to scaffold that project if you
want to go that route.

## Files in this package

```
index.html                    — the app (opens as a normal webpage too)
manifest.json                 — tells the browser it's installable
sw.js                          — service worker, enables offline use
icons/icon-192.png             — Android icon
icons/icon-512.png             — Android icon
icons/icon-maskable-512.png    — Android adaptive icon
icons/apple-touch-icon.png     — iOS home screen icon
```

## Step 1 — Host it somewhere with HTTPS

Browsers only allow installing PWAs (and only allow the camera/motion sensor
features) from an HTTPS address — not from a file opened directly off your
phone. Pick any of these free options:

**GitHub Pages (recommended, free, keeps a stable URL)**
1. Create a new GitHub repo, upload all the files in this package keeping the
   folder structure (`icons/` stays a subfolder).
2. Repo Settings → Pages → set source to the `main` branch, root folder.
3. Wait ~1 minute — you'll get a URL like `https://yourname.github.io/repo/`.

**Netlify Drop (fastest, no account needed for a quick test)**
1. Go to https://app.netlify.com/drop
2. Drag the whole folder in. You'll get a live HTTPS URL instantly.

**Vercel, Cloudflare Pages, or any static host** work the same way — just
make sure `icons/` stays alongside `index.html` in the same folder.

## Step 2 — Install it on Android

1. Open the hosted URL in **Chrome**.
2. Tap the **⋮** menu → **Install app** (or you'll see an automatic install banner).
3. It now sits on your home screen and opens full-screen, like any other app.

## Step 3 — Install it on iOS

1. Open the hosted URL in **Safari** (must be Safari, not Chrome — iOS only
   allows installing from Safari).
2. Tap the **Share** icon → **Add to Home Screen** → **Add**.
3. It now sits on your home screen with the app icon and opens full-screen.

## Notes on device features

- **Motion sensor (pitch gauge)** and **camera (Photo AI, Ruler)** both need
  HTTPS to work — another reason Step 1 matters, this won't work opening the
  file locally.
- On iOS, camera/motion permission prompts appear the first time you tap the
  relevant button inside the installed app, same as in Safari.
- Offline: once you've opened the app once while online, the app shell (UI,
  layout, calculators) keeps working with no signal. The Photo AI assessment
  needs a live connection since it calls Claude's API.
