# Flora Blitz

A cozy botanical match-3 game that runs in your browser.

**[Play it here](https://chopsfalife.github.io/flora-blitz-play/)**

## What's in it
- Match-3 play with real flowers that helps you learn their botanical names
- Blitz Mode, Botanist Journey (12 levels), Name-Drop and Zen Garden
- Bloom Skills
- Daily contracts and seasonal events
- A 24-species Herbarium field guide and a "Living Herbarium" RPG layer

## How it's built
- The game ships as a single `index.html`, with styles (Tailwind CSS) and scripts inlined
- Progress is saved in your browser's `localStorage`
- A web app manifest and icons are included
- The code has hooks for native builds with Capacitor (Capgo updates, RevenueCat purchases). This repo holds the web build.

## Run it locally
    git clone https://github.com/ChopsFaLife/flora-blitz-play.git
    cd flora-blitz-play
    python -m http.server 8000

Then open http://localhost:8000.

## Troubleshooting
- **My progress is gone.** Saves live in the browser. Clearing site data removes them, and they don't follow you to another browser or device.
- **It doesn't work offline.** The service worker passes requests to the network and doesn't cache files yet.
