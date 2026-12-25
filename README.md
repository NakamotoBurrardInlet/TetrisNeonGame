# Neon Tetris Elite

A modern, single-file neon arcade Tetris web game built with **HTML5 Canvas**, **CSS3**, **Tailwind CSS**, and **vanilla JavaScript**. Designed to run smoothly on any modern desktop or mobile browser with zero build steps or external asset dependencies.

---

## Features

* **Single-File Architecture:** All markup, styles, rendering, audio synthesis, and game logic live inside a single `neon-tetris-elite.html` file.
* **Vibrant Neon Graphics:** Glowing tetrominoes with glossy bevel highlights, inner cores, ghost-piece projection, micro screen shake, and particle burst animations on line clears.
* **Elite Mechanics:**
  * **7-Bag Randomizer** for fair, balanced piece distribution.
  * **Simplified SRS Wall Kicks** for smooth rotations near walls and stacks.
  * **Hold Piece** (`C` / `Shift`) and **3-Piece Next Queue**.
  * **Ghost Piece** preview showing exact landing placement.
* **Synthesized Web Audio SFX:** Built-in procedural sound effects for moving, rotating, dropping, holding, line clears, Tetrises, level-ups, and game over—plus a quick Mute toggle.
* **Persistent High Scores:** Automatically saves your best score in `localStorage`.
* **Fit-to-Screen Responsive Layout:** Adapts seamlessly to desktop widescreens, tablets, and mobile viewports (`100dvh`).
* **Dual Control Support:** Full keyboard controls for desktop plus on-screen arcade touch buttons and direct swipe/tap gestures on mobile.

---

## How to Run

1. Download or save `neon-tetris-elite.html`.
2. Double-click the file to open it in any modern web browser (Chrome, Firefox, Safari, Edge).
3. Click **PLAY NOW** to start.

No local server, npm packages, or audio files are required.

---

## Controls

### Desktop (Keyboard)

| Action | Key(s) |
| --- | --- |
| Move Left / Right | `←` / `→` or `A` / `D` |
| Rotate Clockwise | `↑`, `W`, or `X` |
| Rotate Counter-Clockwise | `Z` |
| Soft Drop | `↓` or `S` |
| Hard Drop | `Space` |
| Hold Piece | `C` or `Shift` |
| Pause / Resume | `P` or `Esc` |
| Quick Restart | `R` |

### Mobile & Touch Devices

* **On-Screen Arcade Pad:** Use the dedicated buttons below the board for **Hold**, **Left**, **Soft Drop**, **Right**, **Rotate**, and **Hard Drop**.
* **Board Gestures:**
  * **Swipe Left / Right:** Shift piece horizontally
  * **Swipe Down:** Soft Drop
  * **Swipe Up:** Hard Drop
  * **Tap Board:** Rotate clockwise

---

## Scoring System

| Clear Type | Base Points |
| --- | --- |
| **Single** (1 line) | `100 × Level` |
| **Double** (2 lines) | `300 × Level` |
| **Triple** (3 lines) | `500 × Level` |
| **Tetris** (4 lines) | `800 × Level` |

* **Back-to-Back Tetris:** `1.5×` multiplier on consecutive Tetrises.
* **Combo Bonus:** `+50 × combo × Level` for consecutive line clears.
* **Soft Drop:** `+1` point per row.
* **Hard Drop:** `+2` points per row dropped.
* **Level Progression:** Advances every **10 lines cleared**, increasing gravity speed.

---

## Tech Stack

* **HTML5 & Canvas API** — Game loop, rendering, particle effects, and mini-canvases for Hold/Next previews.
* **CSS3 & Tailwind CSS** — Cyberpunk glassmorphism UI, neon glow shadows, animations, and responsive grid layout.
* **JavaScript (ES6+)** — 7-bag randomizer, collision detection, wall-kick rotation, touch gesture recognition, and `localStorage` persistence.
* **Web Audio API** — Real-time synthesized sound effects with zero external audio assets.

---

## Browser Compatibility

Works on all modern desktop and mobile browsers that support HTML5 Canvas, CSS `dvh` units, Web Audio API, and `localStorage` (Chrome, Edge, Firefox, Safari).

---

## License

Free to use, customize, and share for personal or educational projects.
