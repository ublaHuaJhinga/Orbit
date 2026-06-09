# Orbit Tracker — PWA

A cross-device interest rotation tracker that works offline and installs like a native app.

## How to use (no hosting needed — open locally)

Just open `index.html` in any browser. That's it. Your data saves automatically in the browser.

## Install as an app (recommended)

### On Android (Chrome):
1. Open the folder, tap `index.html`
2. Tap the three-dot menu → "Add to Home screen"
3. It installs like a real app with its own icon

### On desktop (Chrome/Edge):
1. Open `index.html` in Chrome or Edge
2. Look for the install icon (⊕) in the address bar → click it
3. It opens as a standalone window with no browser chrome

### On iPhone (Safari):
1. Open `index.html` in Safari
2. Tap Share → "Add to Home Screen"

## Cross-device sync (optional)

To sync across devices:
1. Go to **jsonbin.io** → create a free account
2. Create a new Bin → copy the Bin ID
3. Go to API Keys → copy your Master Key
4. In the app, tap **Sync** tab → paste both → Save

On any new device, open the app and enter the same Bin ID + Master Key — your data loads instantly.

## File structure

- `index.html` — the entire app
- `manifest.json` — makes it installable as a PWA
- `sw.js` — service worker for offline support
- `icon-192.svg`, `icon-512.svg` — app icons
