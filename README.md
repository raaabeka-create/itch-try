# EVERY LAST SCRAP

A first-person 3D scrapyard collection game that runs in the browser. Built as a single HTML file using Three.js from a CDN—no build step or installation required.

## Play locally
1. Download or clone this repository.
2. Open `index.html` in a modern desktop browser with an internet connection (Three.js is loaded from jsDelivr).
3. Click **CLOCK IN**.
4. Use **WASD** to move, mouse to look, and hold the left mouse button to collect scrap piles.
5. Walk to the **WEIGH • SELL** station and press **E** to sell your backpack.
6. Spend cash on a bigger backpack, a better tool, and faster work boots.

Progress is saved in browser local storage on the same device and browser.

## itch.io upload
1. Create a new project on itch.io and set the project kind to **HTML**.
2. Enable **This file will be played in the browser**.
3. Upload a ZIP containing `index.html` at the ZIP root (not inside an extra folder).
4. Set the viewport to approximately **1280 × 800** and test the embedded game before publishing.

## Current build
- First-person 3D camera with mouse look and WASD movement
- Stylized low-poly scrapyard, fencing, distant hills and weigh station
- Scrap heaps made from varied junk meshes
- Hold-to-collect mechanic; piles visibly shrink and disappear
- Backpack capacity, cash, selling and three upgrades
- Collection particles, HUD feedback and local save
- Responsive HUD and basic touch buttons

## Notes
This is an original small-scope browser prototype inspired by the broad first-person collection/progression feel of games such as *Every Last Grain*. It does not use that game's code, models, textures or other assets. The scene is procedural and intentionally lightweight. Three.js is loaded from a public CDN, so the first launch requires an internet connection.
