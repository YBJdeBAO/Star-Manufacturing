# Star Manufacturing

🌐 **Language:** English | [中文](README.zh-CN.md)

An interactive browser artwork built with HTML5 Canvas and MediaPipe Hands. The page turns a pinch gesture into falling stars: pinch your thumb and index finger to create a star, watch it splash into a soft water surface, and move your fingertip to stir the growing pile.

Mouse input is also supported, so the page remains usable even when camera access is unavailable.

## 🚀 Live Demo

https://ybjdebao.github.io/Star-Manufacturing/

## ✨ Features

- Hand tracking with MediaPipe Hands.
- Pinch-to-create interaction using thumb and index fingertip distance.
- Canvas-rendered hand-drawn stars with randomized size, velocity, rotation, and color.
- Animated water surface with splash particles.
- Lightweight physics for falling, sinking, damping, collision, settling, and pile formation.
- Fingertip stirring that pushes nearby stars through the water.
- Mouse fallback: click to create stars and move the cursor to stir them.
- Star color picker with multiple soft color presets.

## 🖐️ How to Use

1. Open the live demo.
2. Allow camera access when the browser asks for permission.
3. Wait for the hand-tracking environment to load.
4. Pinch your thumb and index finger together to create a star.
5. Move your index finger near the stars to stir them.
6. Use the top-left star button to choose a different star color.

Mouse controls:

| Action | Input |
| --- | --- |
| Create a star | Click on the canvas |
| Stir stars | Move the mouse near the stars |
| Change color | Use the top-left color panel |

## 🛠️ Local Development

Camera access normally requires a secure context. `localhost` is treated as secure by modern browsers, so serving the page locally is recommended.

```bash
python3 -m http.server 8000
```

Then open:

```text
http://localhost:8000
```

## 📁 Project Structure

```text
.
├── .github/
│   └── workflows/
│       └── static.yml
├── index.html
├── README.md
└── README.zh-CN.md
```

## 🧩 Technical Notes

- MediaPipe Hands and Camera Utils are loaded from jsDelivr.
- Canvas 2D handles all visual rendering.
- The app tracks index fingertip position, fingertip velocity, pinch state, star particles, splash particles, and water animation state.
- No backend, database, package manager, or build process is required.

## 🌐 Browser Requirements

- A recent version of Chrome, Edge, or Safari is recommended.
- Camera interaction requires browser camera permission.
- The page needs internet access to load MediaPipe scripts from the CDN.
- Mouse fallback works without a camera.
