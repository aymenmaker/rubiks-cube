# Rubik's Cube

A 3D Rubik's Cube that runs in the browser, built with HTML, CSS, JavaScript and Three.js.

## How to run
Double-click `index.html`. You need an internet connection the first time, because Three.js loads from a CDN.

## Controls
- **Drag a sticker** to turn that layer
- **Drag the background** to rotate the view, and **scroll** to zoom
- **Keys:** `U D L R F B` turn faces and `M E S` turn the middle slices. Hold **Shift** to turn counter-clockwise.
- **Ctrl+Z** undoes the last move

## Files
- `index.html`: the page and all of the game code (see the numbered sections in the script)
- `style.css`: the styles

## Ideas for next steps
- Best-times list saved in `localStorage`
- Online leaderboard (Supabase or Firebase)
- Multiplayer races (Node.js + Socket.IO)
- 2×2 and 4×4 cube sizes
