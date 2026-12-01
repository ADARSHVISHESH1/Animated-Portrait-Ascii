# Animated ASCII Portrait

Turn any photo into a living, breathing portrait made of glowing ASCII characters on an HTML5 `<canvas>`.

**Live Demo:** https://adarshvishesh1.github.io/Animated-Portrait-Ascii/

## Features
- Interactive character reveal, breathing motion, and wind-blown hair strands
- Blinking eyes that follow your cursor
- Cursor spotlight, hover ripples, and click ripples
- Dark and Paper themes, plus film grain and bloom

## How to Use
1. Open the page and click **Choose a photo** (or drag and drop any image).
2. Press **C** and click the left eye, right eye, and bottom of the chin to enable blinking and eye-tracking.

## Controls
- **Move mouse:** Cursor spotlight, ripples, and eye-tracking
- **Click / tap:** Expanding character ripple
- **C:** Calibrate eyes and face
- **D:** Toggle debug overlay
- **T:** Switch between Dark and Paper themes
- **R:** Replay the reveal animation
- **S:** Save current frame as PNG

## Files
- `index.html` — Page structure and photo picker
- `style.css` — Full-window canvas layout and themes
- `portrait.js` — Face, eye, and wind settings
- `animation.js` — Pixel-to-ASCII conversion and animation loop