# 3D Earth Viewer

A single-page app showing a rotatable, zoomable 3D Earth, built with [Three.js](https://threejs.org/) (loaded from CDN, no build step required).

## Controls

- **Drag** (mouse or touch) to rotate the globe.
- **Scroll / pinch** to zoom in and out (zoom is clamped to a sensible range).

## Running it

Browsers block ES module imports over `file://`, so serve the folder locally instead of double-clicking `index.html`:

```bash
# Python
python3 -m http.server 8000

# or Node
npx serve .
```

Then open http://localhost:8000 in your browser.

### Or use GitHub Pages

Enable GitHub Pages for this repo (Settings → Pages → Deploy from branch `main` / root), and it will be served automatically at `https://<username>.github.io/3d-earth-viewer/`.

## How it works

- A textured sphere (day-map + specular map) represents the Earth, tilted 23.4° to mimic its real axial tilt.
- A second, slightly larger transparent sphere with a cloud texture rotates independently on top.
- A third, even larger back-facing sphere gives a soft blue atmosphere glow.
- `OrbitControls` from `three/examples/jsm` handles drag-to-rotate and scroll-to-zoom.
- A `requestAnimationFrame` loop slowly spins the Earth and clouds even when idle.
