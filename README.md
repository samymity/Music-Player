# My Music

A simple, ad-free music player for your own MP3s. It runs as a PWA (Progressive Web App), so you can install it on your phone from the browser.

## Features
- Add MP3s (and other audio files) from your phone. They're saved inside the app (IndexedDB), so you add them once.
- Groups: make playlists like "Bhajans" or "Workout" and put songs into them.
- Search, shuffle, repeat, and a seek bar.
- Lock-screen and notification controls (Media Session API).
- Works offline after the first load.

## Install on your phone
1. Open the GitHub Pages link in Chrome (Android) or Safari (iPhone).
2. Android: tap the ⋮ menu, then **Add to Home screen** / **Install app**. iPhone: tap Share, then **Add to Home Screen**.

## Files
- `index.html`: the whole app (UI, storage, player)
- `manifest.json`: app name, icons, colors
- `sw.js`: service worker for offline use
- `icons/`: app icons

Your songs never go to GitHub. They stay on your phone.
