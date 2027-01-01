# 49 B Sur 4717 — 3D House Model & LiDAR Scan Reconstruction

3D architectural reconstruction of **49 B Sur 4717** built from Polycam textured LiDAR scans (`.glb`) and parametric RoomPlan exports (`.obj`) in **Blender 5.3.1**.

## Folder Structure

- `1 Assets/` — Original Polycam exports per floor section:
  - `49BSur4717-bottom-floor-1/` — Bottom floor (patio, kitchen, living room, bathroom, lower stairs)
  - `49BSur4717-bottom-floor-2/` — Garage
  - `49BSur4717-top-floor-1/` — Top floor
- `2 Production Files/`
  - `49BSur4717-comparison.blend` — Main unified scene containing all 3 LiDAR scans (17 packed 4K textures), original RoomPlan models, fixed collections, and diagnostic cameras
  - `49BSur4717-bottom-floor-1.blend` — Original untouched single-floor file
  - `49BSur4717-renovation.blend` — Proposed Airbnb renovation, one collection per phase (see `Renovation Plan.md`)
  - `49BSur4717-style-variations.blend` — 10-scene style library in Blender 5.3.1 (`00_Claude_Talavera` baseline + 3 sets × 3 new styles = 9 distinct variations, 97 packed textures; see `Style Variations.md`)
- `3 Renders/` — Diagnostic top-down plan overlays, 3/4 isometric cutaway renders, renovation renders (`07_*`/`08_*`), and `09_styles/` (36 Cycles + 27 Nano Banana renders + 11 comparison boards)
- `4 Hand off/` — Standalone lightweight hand-off deliverable:
  - `49BSur4717-whole-house.blend` — Clean 2-story architectural model (158 objects, ~1.3 MB, including 22 embedded Ducky 3D Realtime Materials + lighting)

## Progress

- [x] **Diagnostic Comparison Scene** — Paired all 3 LiDAR `.glb` scans against their matching RoomPlan `.obj` models with BVH discrepancy metrics and diagnostic renders (`01_*`, `02_*`, `03_*`).
- [x] **Step 1: Fix `01_Bottom_Floor`** — Rebuilt cleanly under `01_Bottom_Floor_Fixed` (closed patio↔living room gap, straightened kitchen south wall, unified floors at `Z = -0.92 m` and ceilings at `Z = +1.34 m`, de-duplicated walls/openings, rebuilt 7-step lower stair flight + mid-landing).
- [x] **Step 2: Stitch All Three Floors** — Aligned all three floor anchors into one unified house coordinate system (`04_whole_house_*`).
- [x] **Step 3: Clean Up Garage & Top Floor & Align All Structural Axes** — Rebuilt the complete duplicate-free 2-story model under `00_Unified_House_Model` with all 9 shared perimeter and interior structural wall axes stacked flush (`0.000 m`), closed the north stairwell gap, added the garage overhang beam/column and entry porch steps, completed the U-turn staircase (`-0.92 → +1.56 m`), verified renders (`05_unified_house_*`), and exported `4 Hand off/49BSur4717-whole-house.blend`.
- [x] **Step 4: Existing-Home Ducky 3D Textured Baseline** — Applied **22 asset-marked Ducky 3D Realtime Materials** (`MAT_*`) with metric box-projected UVs (`1.0 UV = 1.0 m`) and per-face shared-wall assignments matching the LiDAR scan photos, plus archviz daylight and interior fill lights (`06_textured_house_*`). Ready for 2027 renovation swaps.
- [x] **Step 5: Renovation Proposal** — Five-phase, MXN $500,000 Airbnb design with HDRI lighting, room cameras, renders (`07_renovation_*`) and same-camera before/after pairs (`08_before_after_*`).
- [x] **Step 6: Three Sets of Style Variations (9 Styles)** — Built `2 Production Files/49BSur4717-style-variations.blend` (`36.59 MB`, Blender 5.3.1, 10 selectable scenes + 36 custom tile/floor/art textures), 36 native Cycles renders, 27 Nano Banana architectural enhancements, 11 comparison/overview boards (`3 Renders/09_styles/`), and `Style Variations.md`.

## Applied Floor Anchor Transforms (`49BSur4717-comparison.blend`)

| Anchor | Location `(X, Y, Z)` | Rotation Z |
|---|---|---|
| `Anchor_01_Bottom_Floor` | `(0.00, 0.00, 0.00) m` | `0.0°` |
| `Anchor_02_Bottom_Floor_Garage` | `(6.85, 0.20, 0.30) m` | `180.0°` |
| `Anchor_03_Top_Floor` | `(3.02, 0.05, 0.50) m` | `-90.0°` |

## Notes

- Blender auto-backup files (`*.blend1`, etc.) and `.DS_Store` are excluded via `.gitignore`.
- Every tracked file is under 50 MB (`49BSur4717-comparison.blend` is ~40 MB).
