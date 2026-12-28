# Linden House in the Browser: Blender-Baked Render and Procedural three.js

The same house shown twice in the browser: once rendered in Blender Cycles with the lighting baked into lightmaps, once generated entirely from three.js code in under 1 MB. On both pages, scrolling walks the camera through the house room by room.

**[Live demo: Blender-baked render](https://seofessionals-3js.github.io/seofessionals-3d-demo/)** · **[Live demo: procedural three.js](https://seofessionals-3js.github.io/seofessionals-3d-demo/three/)**

![Living room of the baked render version with a marble fireplace, burning flames and garden view, next to the info card on reflections](docs/preview.jpg)

**Tech:** three.js 0.169.0, vanilla JavaScript as ES modules via an import map, no build step; glTF models, GLSL shader patches (onBeforeCompile), post-processing with bloom (plus GTAO on the three.js page)

**Highlights**
- Render version: light paths computed in Blender Cycles and stored in lightmaps, so the browser only reads the lighting back; reflections use box-projected environment maps per room.
- Three quality tiers (SD, HD, Max) recommended from device memory, GPU and screen size; lower tiers scale textures down before they reach the GPU, and the resolution drops if the first frames run slow.
- three.js version: the same house built from code, with surface textures generated on the GPU at load time from GLSL recipes instead of downloaded.
- Both pages respect `prefers-reduced-motion`.

Built with AI-assisted coding (Claude Code). The detailed notes below are in German.

---

## Ausführliche Beschreibung (Deutsch)

- **3D Render** (`/`): das Linden-Haus, in Blender Cycles gerendert und für den Browser gebacken.
- **three.js** (`/three/`): dasselbe Haus, komplett im Browser aus three.js-Code erzeugt, unter 1 MB.

Die Seiten werden über GitHub Pages aus diesem Ordner ausgeliefert.
