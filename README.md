# ASU Shafa Badran — Campus 3D Model

3D model of the **ASU Shafa Badran campus** built for the **ASUnite** project — the final V7 "PBR Studio" build.

![ASU Shafa Badran campus hero render](preview/cycles_campus_hero.jpg)

## View it

- **Live viewer (GitHub Pages):** <https://khalilamustafa.github.io/campus/>
- **Browser viewer locally:** open [`viewer/index.html`](viewer/index.html) — an interactive three.js viewer with preset camera angles and labels. It loads three.js from a CDN, so it needs an internet connection.
- **Any 3D app:** open [`viewer/asu_campus.glb`](viewer/asu_campus.glb) — a self-contained glTF 2.0 binary with all textures embedded. Works in Blender, Windows 3D Viewer, three.js, glTF Viewer, Unity/Unreal, etc.
- **Blender source:** open [`ASUnite_Campus_V7.blend`](ASUnite_Campus_V7.blend) (Blender 4.5+). Keep the `viewer/` folder next to it — texture paths are relative (`//viewer/textures/...`).

## Files

| Path | What it is |
|---|---|
| `viewer/asu_campus.glb` | University campus model — glTF 2.0 binary, 14.8 MB, textures embedded |
| `viewer/index.html` | Interactive three.js viewer (presets, labels, lighting controls) |
| `viewer/textures/` | Source PBR texture maps used by the `.blend` (54 files) |
| `ASUnite_Campus_V7.blend` | Editable Blender scene (15.4 MB) — meshes, materials, lights, cameras, environment |
| `data/asu_osm_clean.json` | Campus map data (OpenStreetMap, cleaned) |
| `data/asu_dem.json` | Terrain elevation data |
| `preview/` | Quick preview renders |
| `README.txt` | Notes that shipped with the model |

## Model stats (from the GLB)

| | |
|---|---:|
| Format | glTF 2.0 binary (`glTF` 2.0) |
| Generator | Khronos glTF Blender I/O v4.5.49 |
| Scenes | 1 |
| Nodes | 285 |
| Meshes | 37 |
| Materials | 58 |
| Textures | 40 (38 embedded images) |
| Animations | 0 |
| Size | 15,504,912 bytes (~14.8 MB) |

Names in the scene include the main gate, faculty entrances (Engineering, FIT, Pharmacy, Dentistry, Nursing, Arts & Design, Sharia, Ibn Khaldoun, Al-Aqsa, Al-Alali), the plaza, the sports track, and campus terrain/roads/landscaping.

## Data attribution

Campus layout is derived from map data © **OpenStreetMap contributors**, available under the [Open Database License (ODbL)](https://www.openstreetmap.org/copyright).

## Notes

- This repo contains only the university 3D model (V7) — not the ASUnite videos or other project assets.
- The original scene file is `v7/ASUnite_Campus_V7.blend`; the GLB was exported from it with `export_glb.py`.
- This model is from the **ASUnite** project (ASU Shafa Badran campus).
