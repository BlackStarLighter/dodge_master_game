## Dodge Master

Dodge Master is a simple browser-based HTML5 game where the player controls a character to avoid incoming obstacles and survive for as long as possible. This repository contains multiple versions of the game; the primary playable file for this version is `dodge_master_game_ver_1_8.html`.

### Features

- Single-player dodge/avoidance gameplay
- Increasing difficulty over time
- Keyboard controls
- Minimal, fast-loading HTML5 implementation (no external dependencies)

### Controls

- Arrow keys or WASD to move the player character
- Press R to restart (if implemented in the game file)

### Mobile controls

The game can be played on mobile devices. Typical control methods include:

- Touch / on-screen controls: tap or drag on the screen to move the player. Some builds may provide left/right/up/down buttons.
- Tilt controls (accelerometer): if implemented, tilting the device moves the player horizontally. This requires permission to access motion sensors on some browsers.
- Touch-and-drag: place a finger on the screen and drag to steer the player smoothly.

Notes:

- Behavior may vary by version — check the specific HTML file (`dodge_master_game_ver_1_8.html`) for implemented mobile controls.
- If controls feel unresponsive on mobile, try a different browser (Chrome, Firefox, or Edge on Android; Safari on iOS) and ensure the page was loaded via HTTPS or from a local server when testing sensor features.
- To add or customize mobile controls in the game, open the HTML file and look for touchstart/touchmove or DeviceMotion event handlers.

### How to run

1. Open `dodge_master_game_ver_1_8.html` in a modern web browser (Chrome, Firefox, Edge).
2. The game should run without any server; double-click the file or use your browser's "Open File" option.

If you serve the folder from a local HTTP server (optional):

Windows (PowerShell):

```powershell
# from the repository root
python -m http.server 8000
# then open http://localhost:8000/dodge_master_game_ver_1_8.html
```

### Files of interest

- `dodge_master_game_ver_1_8.html` — main game file for this release
