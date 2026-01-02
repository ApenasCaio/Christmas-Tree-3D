<p align="center">
  <a href="https://contatocaiomenin.netlify.app">
    <img src="assets/menin-logo.png" alt="Menin Logo" width="100%" />
  </a>
</p>

---

# Personal Project — 3D Christmas Tree 🎄
### HTML • CSS • JavaScript • Three.js

<p align="center">
  <img alt="Status" src="https://img.shields.io/badge/status-completed-green">
  <img alt="Type" src="https://img.shields.io/badge/type-personal-blue">
</p>

---

## ℹ️ Project Overview

### 📝 Summary
This project renders a **3D Christmas tree** in the browser using **Three.js**. Decorative ornaments ("baubles") are loaded from a `bolinhas.json` file, where each item defines a 3D position (`x`, `y`, `z`).  
The scene also features a glowing star, snowfall effect, gift boxes placed under the tree, and a real-time countdown timer to Christmas.

### 🎯 Purpose
Personal project created to practice and demonstrate knowledge of **Three.js** and browser-based 3D graphics, including scene setup, lighting, materials, JSON data loading, animation, and visual effects.

### ✨ Keywords
Three.js, WebGL, JavaScript, 3D Graphics, JSON, Animation, Visual Effects

---

### 🕹️ Implemented Features
- Loading ornament positions from `bolinhas.json` and rendering them as spheres (`SphereGeometry` with radius `0.1`)
- Materials using `emissive` and `metalness`; ornaments pulse in brightness and subtly change color
- Top star with extruded geometry and additive glow sprite
- Snowfall effect with **400 particles** using radial canvas textures
- Gift boxes positioned **under the tree** (boxes with ribbons)
- Camera controls using `OrbitControls` with damping enabled
- Fully responsive viewport resizing
- Simple physics base system: gravity model and support for `physicsObjects`  
  *(ready for use, but no object uses physics by default)*

---

### ⚡️ Technologies & Version
- **Three.js** (via importmap) — version **0.152.2**
- WebGL (through Three.js)
- JavaScript (ES Modules)
- Main file: `index.html`

---

### 🔧 Development Environment
- Editor: Visual Studio Code
- Browser: OperaGX / Chrome / Firefox (any modern browser)
- The project must be served via HTTP for `fetch` to work correctly  
  (e.g. Live Server extension).

---

### 🎓 Technical Notes
- **Ornaments**
  - Geometry: `new THREE.SphereGeometry(0.1, 16, 16)`
  - Material: `MeshStandardMaterial` with `emissive`, `metalness`, and `roughness`
  - Initial colors are randomly selected from a predefined palette in `index.html`
  - Positions are read directly from `bolinhas.json`
- **Snow**
  - `snowCount = 400` particles
  - Smooth radial point texture generated using canvas
- **Countdown Timer**
  - Configured to count down to `2025-12-25T00:00:00`
- **Physics System**
  - Includes `physicsObjects`, gravity vector, and anchor/length constraints
  - To enable physics, objects must be added manually with:
    `mass`, `velocity`, `anchor`, and `length`

---

### 🚀 How to Run
1. Clone the repository or copy the project files.
2. Open the folder in Visual Studio Code.
3. Serve the files via HTTP (e.g. Live Server).
4. Open `http://localhost:5500` in your browser.

> 💡 To edit ornament positions, open `bolinhas.json` and update the objects in the array.  
Each item must contain numeric `x`, `y`, and `z` values. Save and reload the page.

---

## 📂 Repository Structure

```
projeto-natal/
├── assets/               # Images and static assets
│   └── menin-logo.png
├── index.html            # Main page (scene, animation, logic)
├── bolinhas.json         # Ornament coordinates { x, y, z }
├── README.md             # Project documentation (EN)
├── README-PT-BR.md       # Project documentation (PT-BR)
```


---

## 📋 License
Feel free to use this project for learning and experimentation.
