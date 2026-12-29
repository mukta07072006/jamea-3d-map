# Jamea Ahmadia — Interactive 3D Map

By Moshud Muktadir

An interactive 3D web map of Jamea Ahmadia, Sholashahar, Chattogram — built
from campus photos and an annotated satellite diagram.

## Features

- Drag to rotate, scroll/pinch to zoom, pan; mobile touch supported
- Academic Buildings 1–4 in their real positions, with the green-domed
  Academic Building 2 complex
- Main Gate, Gate 2 and Gate 3, central courtyard with two 8-point star
  medallions, dirt field, Nazirpara Rd and the west/south road
- Floating labels with show/hide toggle; tap a building or gate for an info
  card with camera fly-to
- Top View, Reset View, Auto-Rotate, Fullscreen, north compass, and a
  High/Low quality toggle

## Rendering

Three.js scene using displacement (field/lawns/paver relief), procedural
canvas textures with normal + roughness maps, alpha-cut foliage, instancing
(2,700+ instances), PCF soft shadows, subsurface-scattering approximation
(wrap diffuse + backlight transmission), planar reflection on the courtyard
pavers, and selective emissive bloom (UnrealBloomPass).

## Run locally

Open `index.html` in a browser, or serve the folder:

```bash
npx serve .
```

The whole app is the single self-contained `index.html`.
