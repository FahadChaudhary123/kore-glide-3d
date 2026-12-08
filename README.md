# Kore Glide — Cinematic 3D Product Reveal

[![Live site](https://img.shields.io/badge/Live%20site-fahad--taj--portfolio.vercel.app%2Fkore-2aa7ff?style=for-the-badge&logo=vercel&logoColor=white)](https://fahad-taj-portfolio.vercel.app/kore)

### 👉 [Open the live site](https://fahad-taj-portfolio.vercel.app/kore)

A scroll-driven 3D product page for **Kore Glide 1**, a fictional running shoe. In a dark studio with a glossy floor, scrolling flies the camera around a real-time 3D sneaker. Changing colourway bursts the shoe into glowing particles that reform in the new colour.

[![Kore Glide hero — click to open the live site](docs/hero.jpg)](https://fahad-taj-portfolio.vercel.app/kore)

## Features

- **Scroll-driven camera**: the page stays pinned while scrolling moves the camera through four shots: a close-up of the knit upper, a low pass along the foam midsole, the shoe lifting and flipping to show the outsole, and a wide final shot.
- **Particle colourway change**: about 30,000 points are sampled from the shoe's surface (`MeshSurfaceSampler`) and coloured from each colourway's texture. A switch bursts them outward, swirls and recolours them in a custom shader, then reforms the shoe.
- **Studio stage**: a mirrored reflection under a glossy floor, a soft light beam, floating dust, and a background glow that follows the colourway.
- **Particle intro**: the shoe assembles from particles on load.
- **Works anywhere**: the textures are decoded in code without `blob:` URLs, so the page also runs in sandboxed viewers. `standalone.html` has the model built in and opens with a double-click.
- **Responsive and accessible**: a separate mobile framing, `prefers-reduced-motion` support, and real buttons with focus states.

| Knit close-up | Outsole |
|---|---|
| ![Knit](docs/knit.jpg) | ![Sole](docs/sole.jpg) |
| **Particle burst** | **New colourway** |
| ![Burst](docs/burst.jpg) | ![Colourway](docs/colourway.jpg) |

![Mobile](docs/mobile.jpg)

## Run it

- **Quickest:** download `standalone.html` and open it in your browser.
- **Website version** (`index.html` loads `assets/runner.glb`): serve the folder with any static server:

```bash
npx serve .
# or
python -m http.server 8000
```

## Tech

- [three.js](https://threejs.org/) r169: `GLTFLoader`, `MeshSurfaceSampler`, `RoomEnvironment` through PMREM, custom `ShaderMaterial` for the particles and the light beam
- Scroll keyframes for the camera, target, shoe rotation and view offset, eased and smoothed every frame
- Fonts: Big Shoulders Display and Manrope (Google Fonts)

## Credits

- 3D shoe model: “Materials Variants Shoe” © 2021 Shopify, from the [Khronos glTF Sample Assets](https://github.com/KhronosGroup/glTF-Sample-Assets), licensed [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Changes: the tongue logo was painted out, and the textures were recompressed.
- Kore is a concept brand made for a design portfolio. It is not a real product, and the product details are sample copy.

---

Designed and built by [Fahad Taj](https://fahad-taj-portfolio.vercel.app/).
