# EVERY LAST SCRAP

A browser-first salvage and scrapyard progression game prototype. Built with plain HTML, CSS and Canvas JavaScript: no engine, build step, external libraries or art assets required.

## Play locally
1. Download or clone this repository.
2. Open `index.html` in a modern browser.
3. Move with **WASD** or arrow keys; hold **Shift** to sprint.
4. Press **E** near scrap to collect it. Click a visible scrap item to move to it and collect it.
5. Sell your haul with **SELL ALL**. Spend cash on upgrades and unlock the north lot.

Progress is saved in browser local storage on the same device/browser.

## itch.io upload
1. Create a new project and choose **HTML**.
2. Set it to **Play in browser**.
3. Upload a ZIP containing `index.html` at the ZIP root (not inside an extra folder).
4. Suggested viewport: **1280 × 800**. Test the embedded game before publishing.

## Prototype features
- Isometric-style 2D Canvas presentation
- Movement, sprinting and click-to-collect
- Scrap collection, backpack and selling
- Backpack, speed and detector upgrades
- Hidden cache and unlockable north lot
- Local save using `localStorage`

This is an early prototype; the north lot expands the same map rather than loading a separate level. Art is procedural and no third-party assets are included.
