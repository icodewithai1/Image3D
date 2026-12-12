---
name: image3d
description: Generates precision all-quad 3D models with matched PBR textures and micro-details from an uploaded reference image. Analyzes image pixels, builds clean 100% quad topology in Blender, renders matched camera and orthographic views, compares pixel-by-pixel against the source image, and iteratively fixes geometry, UVs, lighting, and textures until accuracy thresholds pass. Use whenever a user uploads or references an image and asks for a 3D model, quad mesh, or textured 3D asset recreated from it.
license: MIT
compatibility: Requires Python 3.10+ (opencv-python, numpy, pillow) and Blender 3.6+ or 4.x CLI (blender) with shell execution.
allowed-tools: Bash Read Write Edit Glob
metadata:
  display_name: "Image3D"
  version: "1.0.0"
---

# Image3D — Pixel-Accurate All-Quad Image-to-3D Skill

Follow this closed-loop engineering pipeline whenever the user supplies a reference image (`<INPUT_IMAGE>`) to recreate as a 3D model. Do **not** guess proportions, skip pixel analysis, leave non-quad faces, or skip visual render verification. Every vertex coordinate, bevel width, color value, and surface detail must be derived from pixel measurements and verified against rendered output.

---

## Core Non-Negotiable Constraints

1. **100% Quad Topology Only**: Every polygon in the final mesh must have exactly 4 vertices (`tris == 0`, `ngons == 0`). Use grid-based primitives, extruded quad profiles, edge loops, even-segment bevels, and `bmesh` quad-grid caps. Never leave triangle fans, pole triangles, or n-gon caps.
2. **Pixel-Derived Geometry**: Proportions, aspect ratios, symmetry axes, bevel radii, curvature profiles, and surface reliefs must come from `analyze_image.py` measurements—not guesswork.
3. **Full PBR Texture Fidelity**: Always generate and assign matched texture maps (`albedo.png`, `normal.png`, `roughness.png`, `metallic.png`, `ao.png`) with clean, non-overlapping quad UV islands.
4. **Iterative Self-Correction Loop**: You must render the model from the matched camera angle, run `compare_render.py`, visually inspect `diff_silhouette.png`, `diff_heatmap.png`, and `ortho_*.png`, and patch `build_model.py` until all pass thresholds are met.

---

## Phase 0: Workspace & Tool Bootstrap

Create a workspace for the asset (e.g., `./image3d_work/<asset_name>/`):
- `scripts/` — runnable pipeline tools
- `analysis/` — pixel analysis JSON and diagnostic maps
- `textures/` — extracted and refined PBR texture maps
- `build_model.py` — your parametric Blender (`bpy`) generator script
- `renders/` — matched camera render, mask, ortho views, and diff heatmaps
- `export/` — final `.glb`, `.blend`, `.obj`+`.mtl`

Before Phase 1, check if `scripts/analyze_image.py`, `scripts/extract_textures.py`, `scripts/audit_and_render.py`, and `scripts/compare_render.py` already exist in the skill directory or workspace. If they do not exist on disk yet, write them verbatim from the **Embedded Tool Scripts** section at the bottom of this file into `./image3d_work/<asset_name>/scripts/` using your file-writing tool.

Verify dependencies once:
```bash
python3 -c "import cv2, numpy, PIL; print('Python CV stack OK')"
blender --version
```

---

## Phase 1: Deep Pixel Analysis

Run the pixel analyzer on the uploaded image:

```bash
python3 ./image3d_work/<asset_name>/scripts/analyze_image.py \
  --image "<INPUT_IMAGE>" \
  --out "./image3d_work/<asset_name>/analysis"
```

Read `./image3d_work/<asset_name>/analysis/analysis.json` and visually inspect:
- `analysis/diagnostic_overlay.png` (bounding box, approximated contour, 3x3 diagnostic grid)
- `analysis/mask.png` (foreground alpha silhouette)
- `analysis/edges.png` (structural Canny edges)
- `analysis/height_map.png` (shading/distance-derived relief cue)

Extract these concrete parameters:
- **Object aspect ratio & bounding box** (`object_aspect_ratio`, `object_bbox_px`)
- **Symmetry** (`horizontal_symmetry_iou`)
- **Normalized silhouette contour** (`normalized_contour_points`, scaled `[0..1]` in width/height)
- **Structural lines** (`hough_lines_normalized`) to locate crisp seams, rims, bevels, and hard edges
- **Dominant palette & 3x3 regional colors** (`palette`, `grid_3x3_colors`)
- **Key light direction cue** (`estimated_light_direction`)
- **Camera projection cue**: judge from edge convergence in `edges.png` whether the reference is near-orthographic (`ORTHO` or `85mm`–`135mm`) or wide perspective (`28mm`–`50mm`).

---

## Phase 2: PBR Texture & Micro-Detail Extraction

Generate initial pixel-derived PBR maps from the foreground region:

```bash
python3 ./image3d_work/<asset_name>/scripts/extract_textures.py \
  --image "<INPUT_IMAGE>" \
  --mask "./image3d_work/<asset_name>/analysis/mask.png" \
  --out "./image3d_work/<asset_name>/textures"
```

Outputs created:
- `albedo.png` — highlight-suppressed, shadow-flattened base color map (background border inpainted to prevent UV edge fringes)
- `normal.png` — multi-scale Sobel tangent-space normal map (`+Y` OpenGL convention) capturing surface grain, scratches, seams, and embossing
- `roughness.png` — specular/micro-variance roughness map
- `metallic.png` — heuristic metallic mask (refine per sub-object material in Blender as needed)
- `ao.png` — local crevice ambient occlusion map

**Multi-angle texture continuity rule:** Do not leave back or side faces untextured or smeared. Use camera-aligned / projected UVs on visible front panels where photographic detail lives, and cleanly unwrapped procedural/seamless matching PBR shader regions (or baked UV atlases) on side/back faces.

---

## Phase 3: Parametric All-Quad 3D Construction (`build_model.py`)

Write `./image3d_work/<asset_name>/build_model.py` so it runs cleanly inside `blender --background`. Put all tunable geometric dimensions, loop counts, bevel widths, depth profiles, material tweaks, and camera focal length/distance as named constants at the top of the script so later fix iterations are fast and surgical.

### Strict Quad-Modeling Rules

1. **Zero Triangles / Zero N-Gons**:
   - Build meshes with `bmesh` grid extrusions, quad-strip profiles, `bmesh.ops.spin` (with quad-grid end caps—never triangle fans), `Subdivision Surface` modifiers, or `bpy.ops.mesh.fill_grid()` on circular loops (always use an **even** vertex count like `16`, `24`, `32`, `48`, `64` on rings/cylinders so `fill_grid` produces 100% quads).
   - Never use `fill()` (which makes n-gons) or `poke()` (which makes triangles).
   - When beveling with `bmesh.ops.bevel` or a Bevel modifier, use `segments=2` (or `4`, `6`) and `clamp_overlap=True`, and verify no triangles or n-gons are created at corners.
2. **Real Geometry vs. Normal Map**:
   - Features larger than ~2% of object width (handles, buttons, bezels, rims, collars, vents, grooves, recessed screens, limbs) -> **model as real quad geometry with support loops**.
   - Fine grain, micro-scratches, stitching, surface texture, small decals -> **UV-mapped PBR albedo + normal + roughness + AO**.
3. **3D Depth & Side/Back Completeness**:
   - Never build a flat 2D card. Infer realistic `Y`-axis thickness, curvature, and back-side profiles from `height_map.png`, shading gradients, and physical structure.
4. **Blender 3.x / 4.x Safe Material Helper**:
   - When wiring `Principled BSDF` in `build_model.py`:
     - Set `Roughness` / `Metallic` by name; for `Specular`, check `"Specular IOR Level"` (Blender 4.x) falling back to `"Specular"` (Blender 3.x).
     - Set image colorspace to `"Non-Color"` on `normal.png`, `roughness.png`, `metallic.png`, and `ao.png`, and `"sRGB"` on `albedo.png`.
     - Multiply `albedo.png` by `ao.png` (`Mix` / `Multiply` node) before feeding `Base Color`.
5. **Matched Camera & Lighting**:
   - Name the primary matched camera **`Image3D_Cam`**.
   - Place the object centered at `(0, 0, 0)` with height normalized (e.g., `H = 2.0` Blender units, `W = 2.0 * object_aspect_ratio`) facing `-Y` (so camera looks along `+Y` toward the object).
   - Match focal length and distance so the object fills the exact same bounding box fraction `(bx, by, bw, bh)` in `Image3D_Cam` as in `<INPUT_IMAGE>`.
   - Add a key area/sun light matching `estimated_light_direction` plus soft fill and rim lights so shading matches the photo without crushing shadows.

---

## Phase 4: Audit, Render & Pixel-Compare Loop

Run the topology auditor and multi-view renderer in Blender:

```bash
blender --background --python ./image3d_work/<asset_name>/scripts/audit_and_render.py -- \
  --script "./image3d_work/<asset_name>/build_model.py" \
  --out "./image3d_work/<asset_name>/renders" \
  --width <IMG_W> --height <IMG_H>
```

Check `renders/audit.json` immediately:
- If `tris > 0` or `ngons > 0` or `non_manifold_edges > 0` or `uv_missing_objects` is non-empty -> **fix topology/UVs first** before judging visuals.

Next, run the pixel comparison engine:

```bash
python3 ./image3d_work/<asset_name>/scripts/compare_render.py \
  --ref "<INPUT_IMAGE>" \
  --ref-mask "./image3d_work/<asset_name>/analysis/mask.png" \
  --render "./image3d_work/<asset_name>/renders/render_preview.png" \
  --render-mask "./image3d_work/<asset_name>/renders/render_mask.png" \
  --out "./image3d_work/<asset_name>/renders"
```

Read `renders/compare_report.json` AND visually inspect:
- `renders/render_preview.png` vs `<INPUT_IMAGE>`
- `renders/diff_silhouette.png` (**Green** = match, **Red** = missing 3D geometry where reference exists, **Blue** = extra 3D geometry protruding outside reference)
- `renders/diff_heatmap.png` (bright hotspots = color, shading, edge, or surface detail error)
- `renders/ortho_front.png`, `ortho_right.png`, `ortho_top.png`, `ortho_back.png` (to verify 3D thickness and clean back/side surfaces)

### Diagnosis & Fix Decision Table

| Diagnostic Signal | Root Cause | Concrete Fix in `build_model.py` / Textures |
|---|---|---|
| `silhouette_iou < 0.95` or Red/Blue regions in `diff_silhouette.png` | Contour curve, sub-part placement, camera FOV, or scale mismatch | Update vertex coordinates / profile loops in the flagged `grid_diagnostics` cells (`top_left`..`bottom_right`), tune camera distance/focal length, or rescale sub-parts |
| `boundary_error_px > 4.0` | Bevel radius, corner roundness, or silhouette resolution too coarse | Refine bevel width, increase quad loop resolution along curves, tighten support loops |
| `mean_delta_e > 6.0` or large `lightness_bias_L` | Albedo color/brightness off, wrong roughness/metallic, or light direction mismatch | Adjust material RGB/HSV tint or `lightness_bias_L` compensation, tune key light strength/angle, adjust roughness/metallic |
| `ssim < 0.88` despite high `silhouette_iou` | Missing interior seams/grooves/parts or soft/misaligned UVs | Add quad-modeled recessed/raised details, increase normal map strength, tighten camera-projected UV alignment |
| Ortho views look flat or broken on back/side | Insufficient `Y`-depth or unmodeled back profile | Add depth taper, back bevels, extruded thickness, or symmetrical volume |

### Stopping Criteria

Iterate (up to 6 targeted refinement rounds) until **all** pass:
- `is_all_quad == true` (`tris == 0`, `ngons == 0`)
- `non_manifold_edges == 0` and `loose_verts == 0`
- `uv_missing_objects == []`
- `silhouette_iou >= 0.95`
- `ssim >= 0.88`
- `mean_delta_e <= 6.0`

---

## Phase 5: Final Export & Report

Once all checks pass, export production files:

```bash
blender --background --python ./image3d_work/<asset_name>/scripts/audit_and_render.py -- \
  --script "./image3d_work/<asset_name>/build_model.py" \
  --out "./image3d_work/<asset_name>/export" \
  --export
```

Provide the user with:
1. Exported file paths (`export/model.glb`, `export/model.blend`, `export/model.obj`, `textures/`).
2. Final topology audit (`quads`, `tris=0`, `ngons=0`, manifold status, UVs verified).
3. Accuracy progression across iterations (initial -> final Silhouette IoU, Boundary Error, SSIM, Mean Delta-E).
4. Any inferred 3D depth or back-side geometry choices made beyond the visible camera angle.

---

## Embedded Tool Scripts

Write these 4 scripts into `./image3d_work/<asset_name>/scripts/` if they are not already present on disk.

### Script 1: `scripts/analyze_image.py`

```python
#!/usr/bin/env python3
"""
Image3D Pixel Analyzer
Extracts foreground mask, normalized contours, aspect ratio, symmetry,
dominant K-means color palette, 3x3 grid colors, Canny edges, Hough lines,
light direction cue, and shading-derived relative height map.
"""

import argparse
import json
from pathlib import Path
import cv2
import numpy as np


def clean_mask(mask: np.ndarray) -> np.ndarray:
    kernel = cv2.getStructuringElement(cv2.MORPH_ELLIPSE, (5, 5))
    mask = cv2.morphologyEx(mask, cv2.MORPH_CLOSE, kernel)
    mask = cv2.morphologyEx(mask, cv2.MORPH_OPEN, kernel)
    num_labels, labels, stats, _ = cv2.connectedComponentsWithStats(mask)
    if num_labels > 1:
        largest = 1 + int(np.argmax(stats[1:, cv2.CC_STAT_AREA]))
        mask = np.where(labels == largest, 255, 0).astype(np.uint8)
    return mask


def extract_foreground_mask(img_bgra: np.ndarray) -> np.ndarray:
    h, w = img_bgra.shape[:2]
    if img_bgra.shape[2] == 4:
        alpha = img_bgra[:, :, 3]
        if alpha.min() < 245 and (alpha > 128).sum() > 0.01 * h * w:
            mask = (alpha > 128).astype(np.uint8) * 255
            return clean_mask(mask)

    bgr = img_bgra[:, :, :3]
    border = np.concatenate([
        bgr[0, :], bgr[-1, :], bgr[:, 0], bgr[:, -1]
    ], axis=0).astype(np.float32)
    bg_median = np.median(border, axis=0)
    bg_std = np.std(border, axis=0).mean()

    if bg_std < 18.0:
        dist = np.linalg.norm(bgr.astype(np.float32) - bg_median, axis=2)
        thresh = max(22.0, bg_std * 2.5)
        init_mask = np.where(dist > thresh, cv2.GC_PR_FGD, cv2.GC_PR_BGD).astype(np.uint8)
        init_mask[0, :] = cv2.GC_BGD
        init_mask[-1, :] = cv2.GC_BGD
        init_mask[:, 0] = cv2.GC_BGD
        init_mask[:, -1] = cv2.GC_BGD
        bgd_model = np.zeros((1, 65), np.float64)
        fgd_model = np.zeros((1, 65), np.float64)
        try:
            cv2.grabCut(bgr, init_mask, None, bgd_model, fgd_model, 4, cv2.GC_INIT_WITH_MASK)
            mask = np.where((init_mask == cv2.GC_FGD) | (init_mask == cv2.GC_PR_FGD), 255, 0).astype(np.uint8)
        except cv2.error:
            mask = np.where(init_mask == cv2.GC_PR_FGD, 255, 0).astype(np.uint8)
        return clean_mask(mask)
    else:
        init_mask = np.zeros((h, w), np.uint8)
        rect = (int(w * 0.06), int(h * 0.06), int(w * 0.88), int(h * 0.88))
        bgd_model = np.zeros((1, 65), np.float64)
        fgd_model = np.zeros((1, 65), np.float64)
        cv2.grabCut(bgr, init_mask, rect, bgd_model, fgd_model, 5, cv2.GC_INIT_WITH_RECT)
        mask = np.where((init_mask == cv2.GC_FGD) | (init_mask == cv2.GC_PR_FGD), 255, 0).astype(np.uint8)
        return clean_mask(mask)


def compute_palette(bgr: np.ndarray, mask: np.ndarray, k: int = 8) -> list:
    pixels = bgr[mask > 128].reshape(-1, 3)
    if len(pixels) < k:
        return []
    if len(pixels) > 25000:
        idx = np.random.default_rng(42).choice(len(pixels), 25000, replace=False)
        pixels = pixels[idx]
    pixels_f = np.float32(pixels)
    criteria = (cv2.TERM_CRITERIA_EPS + cv2.TERM_CRITERIA_MAX_ITER, 25, 1.0)
    _, labels, centers = cv2.kmeans(pixels_f, k, None, criteria, 5, cv2.KMEANS_PP_CENTERS)
    counts = np.bincount(labels.flatten(), minlength=k)
    order = np.argsort(-counts)
    palette = []
    for idx in order:
        b, g, r = [int(round(c)) for c in centers[idx]]
        palette.append({
            "rgb": [r, g, b],
            "hex": f"#{r:02X}{g:02X}{b:02X}",
            "ratio": round(float(counts[idx] / counts.sum()), 4)
        })
    return palette


def main():
    parser = argparse.ArgumentParser(description="Analyze reference image pixels for Image3D.")
    parser.add_argument("--image", required=True, help="Path to reference image")
    parser.add_argument("--out", required=True, help="Output directory")
    args = parser.parse_args()

    out_dir = Path(args.out)
    out_dir.mkdir(parents=True, exist_ok=True)

    img_raw = cv2.imread(args.image, cv2.IMREAD_UNCHANGED)
    if img_raw is None:
        raise FileNotFoundError(f"Could not read image: {args.image}")
    if img_raw.ndim == 2:
        img_raw = cv2.cvtColor(img_raw, cv2.COLOR_GRAY2BGRA)
    elif img_raw.shape[2] == 3:
        img_raw = cv2.cvtColor(img_raw, cv2.COLOR_BGR2BGRA)

    h, w = img_raw.shape[:2]
    bgr = img_raw[:, :, :3]
    mask = extract_foreground_mask(img_raw)
    cv2.imwrite(str(out_dir / "mask.png"), mask)

    contours, _ = cv2.findContours(mask, cv2.RETR_EXTERNAL, cv2.CHAIN_APPROX_NONE)
    if not contours:
        raise RuntimeError("No foreground object detected in mask.")
    main_cnt = max(contours, key=cv2.contourArea)
    bx, by, bw, bh = cv2.boundingRect(main_cnt)

    eps = 0.004 * cv2.arcLength(main_cnt, True)
    approx = cv2.approxPolyDP(main_cnt, eps, True).reshape(-1, 2)
    norm_contour = [
        [round((px - bx) / max(bw, 1), 4), round((py - by) / max(bh, 1), 4)]
        for px, py in approx
    ]

    crop_mask = mask[by:by + bh, bx:bx + bw]
    flipped_mask = cv2.flip(crop_mask, 1)
    inter = np.logical_and(crop_mask > 128, flipped_mask > 128).sum()
    union = np.logical_or(crop_mask > 128, flipped_mask > 128).sum()
    sym_score = round(float(inter / max(union, 1)), 4)

    gray = cv2.cvtColor(bgr, cv2.COLOR_BGR2GRAY)
    blurred = cv2.GaussianBlur(gray, (5, 5), 1.0)
    med = np.median(blurred[mask > 128]) if (mask > 128).any() else 128
    edges = cv2.Canny(blurred, int(max(10, 0.5 * med)), int(min(255, 1.5 * med)))
    edges = cv2.bitwise_and(edges, mask)
    cv2.imwrite(str(out_dir / "edges.png"), edges)

    lines = cv2.HoughLinesP(edges, 1, np.pi / 180, threshold=max(25, min(bw, bh) // 10),
                            minLineLength=max(15, min(bw, bh) // 12), maxLineGap=8)
    hough_lines = []
    if lines is not None:
        for l in lines[:40]:
            x1, y1, x2, y2 = l[0]
            hough_lines.append([
                round((x1 - bx) / max(bw, 1), 4), round((y1 - by) / max(bh, 1), 4),
                round((x2 - bx) / max(bw, 1), 4), round((y2 - by) / max(bh, 1), 4)
            ])

    gray_f = gray.astype(np.float32) * (mask > 128)
    ys, xs = np.mgrid[0:h, 0:w]
    fg_weights = gray_f + 1e-4
    fg_bool = mask > 128
    bright_cx = float((xs[fg_bool] * fg_weights[fg_bool]).sum() / fg_weights[fg_bool].sum())
    bright_cy = float((ys[fg_bool] * fg_weights[fg_bool]).sum() / fg_weights[fg_bool].sum())
    light_dx = round((bright_cx - (bx + bw * 0.5)) / max(bw * 0.5, 1), 3)
    light_dy = round(((by + bh * 0.5) - bright_cy) / max(bh * 0.5, 1), 3)

    dist_norm = cv2.distanceTransform(mask, cv2.DIST_L2, 5)
    if dist_norm.max() > 0:
        dist_norm = dist_norm / dist_norm.max()
    lum_norm = (gray.astype(np.float32) / 255.0) * (mask > 128)
    height_map = np.clip(0.65 * dist_norm + 0.35 * lum_norm, 0.0, 1.0)
    cv2.imwrite(str(out_dir / "height_map.png"), (height_map * 255).astype(np.uint8))

    grid_colors = {}
    labels_y = ["top", "mid", "bottom"]
    labels_x = ["left", "center", "right"]
    for gy in range(3):
        for gx in range(3):
            y0, y1 = by + int(gy * bh / 3), by + int((gy + 1) * bh / 3)
            x0, x1 = bx + int(gx * bw / 3), bx + int((gx + 1) * bw / 3)
            cell_mask = mask[y0:y1, x0:x1] > 128
            cell_bgr = bgr[y0:y1, x0:x1]
            key = f"{labels_y[gy]}_{labels_x[gx]}"
            if cell_mask.any():
                mean_bgr = cell_bgr[cell_mask].mean(axis=0)
                r, g, b = [int(round(v)) for v in mean_bgr[::-1]]
                grid_colors[key] = {"rgb": [r, g, b], "hex": f"#{r:02X}{g:02X}{b:02X}", "coverage": round(float(cell_mask.mean()), 3)}
            else:
                grid_colors[key] = None

    overlay = bgr.copy()
    cv2.rectangle(overlay, (bx, by), (bx + bw, by + bh), (0, 255, 0), 2)
    cv2.drawContours(overlay, [approx], -1, (0, 180, 255), 2)
    for gy in (1, 2):
        cv2.line(overlay, (bx, by + gy * bh // 3), (bx + bw, by + gy * bh // 3), (255, 255, 0), 1)
        cv2.line(overlay, (bx + gy * bw // 3, by), (bx + gy * bw // 3, by + bh), (255, 255, 0), 1)
    cv2.imwrite(str(out_dir / "diagnostic_overlay.png"), overlay)

    analysis = {
        "image_size": {"width": w, "height": h},
        "object_bbox_px": {"x": int(bx), "y": int(by), "width": int(bw), "height": int(bh)},
        "object_bbox_normalized_frame": {
            "x_center": round((bx + bw * 0.5) / w, 4),
            "y_center": round((by + bh * 0.5) / h, 4),
            "width_ratio": round(bw / w, 4),
            "height_ratio": round(bh / h, 4),
        },
        "object_aspect_ratio": round(float(bw / max(bh, 1)), 4),
        "horizontal_symmetry_iou": sym_score,
        "estimated_light_direction": {"x_right": light_dx, "y_up": light_dy},
        "palette": compute_palette(bgr, mask, k=8),
        "grid_3x3_colors": grid_colors,
        "normalized_contour_points": norm_contour,
        "hough_lines_normalized": hough_lines,
    }

    with open(out_dir / "analysis.json", "w", encoding="utf-8") as f:
        json.dump(analysis, f, indent=2)

    print(json.dumps({
        "status": "ok",
        "bbox": analysis["object_bbox_px"],
        "aspect_ratio": analysis["object_aspect_ratio"],
        "symmetry": sym_score,
        "contour_points": len(norm_contour),
        "out_dir": str(out_dir)
    }, indent=2))


if __name__ == "__main__":
    main()
```

### Script 2: `scripts/extract_textures.py`

```python
#!/usr/bin/env python3
"""
Image3D PBR Texture Extractor
Synthesizes de-lit Albedo, Tangent-Space Normal, Roughness, Metallic, and AO maps
from the reference image and foreground mask.
"""

import argparse
from pathlib import Path
import cv2
import numpy as np


def delit_albedo(bgr: np.ndarray, mask: np.ndarray) -> np.ndarray:
    lab = cv2.cvtColor(bgr, cv2.COLOR_BGR2LAB).astype(np.float32)
    L, a, b = cv2.split(lab)
    fg = mask > 128
    if fg.any():
        low_freq_L = cv2.GaussianBlur(L, (0, 0), sigmaX=max(15, min(bgr.shape[:2]) * 0.08))
        med_L = float(np.median(L[fg]))
        L_flat = np.clip(L - (low_freq_L - med_L) * 0.65, 8.0, 245.0)
        p95 = float(np.percentile(L_flat[fg], 95))
        L_flat = np.where(L_flat > p95, p95 + (L_flat - p95) * 0.25, L_flat)
        lab_flat = cv2.merge([L_flat.astype(np.uint8), a.astype(np.uint8), b.astype(np.uint8)])
        return cv2.cvtColor(lab_flat, cv2.COLOR_LAB2BGR)
    return bgr.copy()


def generate_normal_map(gray: np.ndarray, strength: float = 2.4) -> np.ndarray:
    g = gray.astype(np.float32) / 255.0
    fine = cv2.GaussianBlur(g, (3, 3), 0.7)
    med = cv2.GaussianBlur(g, (9, 9), 2.5)
    height = 0.65 * fine + 0.35 * med

    dx = cv2.Sobel(height, cv2.CV_32F, 1, 0, ksize=3) * strength
    dy = cv2.Sobel(height, cv2.CV_32F, 0, 1, ksize=3) * strength

    nx = -dx
    ny = dy
    nz = np.ones_like(nx)
    norm = np.sqrt(nx ** 2 + ny ** 2 + nz ** 2) + 1e-8
    nx, ny, nz = nx / norm, ny / norm, nz / norm

    normal_rgb = np.stack([(nx * 0.5 + 0.5), (ny * 0.5 + 0.5), (nz * 0.5 + 0.5)], axis=-1)
    return (np.clip(normal_rgb[:, :, ::-1], 0.0, 1.0) * 255.0).astype(np.uint8)


def generate_roughness_and_metallic(bgr: np.ndarray, mask: np.ndarray) -> tuple:
    hsv = cv2.cvtColor(bgr, cv2.COLOR_BGR2HSV).astype(np.float32)
    S = hsv[:, :, 1] / 255.0
    V = hsv[:, :, 2] / 255.0
    gray = cv2.cvtColor(bgr, cv2.COLOR_BGR2GRAY).astype(np.float32) / 255.0

    local_mean = cv2.GaussianBlur(gray, (7, 7), 1.5)
    micro_var = cv2.GaussianBlur(np.abs(gray - local_mean), (9, 9), 2.0)
    micro_norm = np.clip(micro_var * 8.0, 0.0, 1.0)

    spec_cue = np.clip((V - 0.72) * 3.0 * (1.0 - S), 0.0, 1.0)
    roughness = np.clip(0.55 + 0.30 * micro_norm - 0.40 * spec_cue, 0.08, 0.96)

    metallic = np.clip((0.28 - S) * 2.5 * np.clip(V * 1.2, 0.0, 1.0), 0.0, 1.0)
    metallic = np.where(metallic > 0.65, metallic, 0.0)

    rough_u8 = (roughness * 255.0).astype(np.uint8)
    metal_u8 = (metallic * 255.0).astype(np.uint8)
    rough_u8[mask <= 128] = 180
    metal_u8[mask <= 128] = 0
    return rough_u8, metal_u8


def generate_ao(gray: np.ndarray, mask: np.ndarray) -> np.ndarray:
    g = gray.astype(np.float32) / 255.0
    broad = cv2.GaussianBlur(g, (25, 25), 7.0)
    cavity = np.clip(1.0 - np.maximum(broad - g, 0.0) * 3.5, 0.35, 1.0)
    ao = (cavity * 255.0).astype(np.uint8)
    ao[mask <= 128] = 255
    return ao


def main():
    parser = argparse.ArgumentParser(description="Extract PBR texture maps from reference image.")
    parser.add_argument("--image", required=True)
    parser.add_argument("--mask", required=True)
    parser.add_argument("--out", required=True)
    parser.add_argument("--normal-strength", type=float, default=2.4)
    args = parser.parse_args()

    out_dir = Path(args.out)
    out_dir.mkdir(parents=True, exist_ok=True)

    bgr = cv2.imread(args.image, cv2.IMREAD_COLOR)
    mask = cv2.imread(args.mask, cv2.IMREAD_GRAYSCALE)
    if bgr is None or mask is None:
        raise FileNotFoundError("Missing input image or mask.")

    inv_mask = cv2.bitwise_not(mask)
    bgr_bleed = cv2.inpaint(bgr, inv_mask, 7, cv2.INPAINT_TELEA)

    albedo = delit_albedo(bgr_bleed, mask)
    gray = cv2.cvtColor(bgr_bleed, cv2.COLOR_BGR2GRAY)
    normal = generate_normal_map(gray, strength=args.normal_strength)
    roughness, metallic = generate_roughness_and_metallic(bgr_bleed, mask)
    ao = generate_ao(gray, mask)

    cv2.imwrite(str(out_dir / "albedo.png"), albedo)
    cv2.imwrite(str(out_dir / "normal.png"), normal)
    cv2.imwrite(str(out_dir / "roughness.png"), roughness)
    cv2.imwrite(str(out_dir / "metallic.png"), metallic)
    cv2.imwrite(str(out_dir / "ao.png"), ao)

    print(f"Extracted PBR textures to {out_dir}")


if __name__ == "__main__":
    main()
```

### Script 3: `scripts/audit_and_render.py`

```python
#!/usr/bin/env python3
"""
Image3D Blender Auditor & Multi-View Renderer
Runs inside Blender (`blender --background --python audit_and_render.py -- ...`).
1. Executes build_model.py.
2. Audits all mesh objects for strict 100% quad topology, manifoldness, and UVs.
3. Renders matched camera preview + silhouette mask + 4-view orthographic sheet.
4. Optionally exports .glb, .blend, and .obj/.mtl files.
"""

import argparse
import json
import math
import runpy
import sys
from pathlib import Path

import bpy
import bmesh
from mathutils import Vector


def parse_args():
    argv = sys.argv[sys.argv.index("--") + 1:] if "--" in sys.argv else []
    parser = argparse.ArgumentParser()
    parser.add_argument("--script", required=True, help="Path to build_model.py")
    parser.add_argument("--out", required=True, help="Output directory")
    parser.add_argument("--width", type=int, default=1024)
    parser.add_argument("--height", type=int, default=1024)
    parser.add_argument("--export", action="store_true")
    return parser.parse_args(argv)


def configure_render_engine(scene, samples=32):
    if bpy.app.version >= (4, 2, 0):
        scene.render.engine = "BLENDER_EEVEE_NEXT"
        scene.eevee.taa_render_samples = samples
    else:
        scene.render.engine = "BLENDER_EEVEE"
        scene.eevee.taa_render_samples = samples
    scene.render.film_transparent = True
    scene.view_settings.view_transform = "Standard"


def audit_meshes() -> dict:
    total_verts = 0
    total_faces = 0
    tris = 0
    quads = 0
    ngons = 0
    non_manifold_edges = 0
    loose_verts = 0
    uv_missing_objects = []
    per_object = []

    depsgraph = bpy.context.evaluated_depsgraph_get()
    for obj in bpy.data.objects:
        if obj.type != "MESH":
            continue
        eval_obj = obj.evaluated_get(depsgraph)
        eval_mesh = eval_obj.to_mesh()
        bm = bmesh.new()
        bm.from_mesh(eval_mesh)
        bm.verts.ensure_lookup_table()
        bm.edges.ensure_lookup_table()
        bm.faces.ensure_lookup_table()

        o_tris = sum(1 for f in bm.faces if len(f.verts) == 3)
        o_quads = sum(1 for f in bm.faces if len(f.verts) == 4)
        o_ngons = sum(1 for f in bm.faces if len(f.verts) > 4)
        o_non_man = sum(1 for e in bm.edges if not e.is_manifold)
        o_loose = sum(1 for v in bm.verts if len(v.link_edges) == 0)

        has_uv = len(eval_mesh.uv_layers) > 0
        if not has_uv:
            uv_missing_objects.append(obj.name)

        total_verts += len(bm.verts)
        total_faces += len(bm.faces)
        tris += o_tris
        quads += o_quads
        ngons += o_ngons
        non_manifold_edges += o_non_man
        loose_verts += o_loose

        per_object.append({
            "name": obj.name,
            "verts": len(bm.verts),
            "faces": len(bm.faces),
            "tris": o_tris,
            "quads": o_quads,
            "ngons": o_ngons,
            "non_manifold_edges": o_non_man,
            "has_uv": has_uv,
        })
        bm.free()
        eval_obj.to_mesh_clear()

    quad_ratio = round(quads / max(total_faces, 1), 6)
    return {
        "total_verts": total_verts,
        "total_faces": total_faces,
        "tris": tris,
        "quads": quads,
        "ngons": ngons,
        "quad_ratio": quad_ratio,
        "is_all_quad": (tris == 0 and ngons == 0 and total_faces > 0),
        "non_manifold_edges": non_manifold_edges,
        "loose_verts": loose_verts,
        "uv_missing_objects": uv_missing_objects,
        "objects": per_object,
    }


def get_scene_bounds():
    coords = []
    for obj in bpy.data.objects:
        if obj.type == "MESH":
            for corner in obj.bound_box:
                coords.append(obj.matrix_world @ Vector(corner))
    if not coords:
        return Vector((0, 0, 0)), Vector((1, 1, 1))
    xs, ys, zs = [c.x for c in coords], [c.y for c in coords], [c.z for c in coords]
    center = Vector(((min(xs) + max(xs)) / 2, (min(ys) + max(ys)) / 2, (min(zs) + max(zs)) / 2))
    size = Vector((max(xs) - min(xs), max(ys) - min(ys), max(zs) - min(zs)))
    return center, size


def render_matched_and_mask(scene, out_dir: Path, width: int, height: int):
    cam = bpy.data.objects.get("Image3D_Cam") or scene.camera
    if cam is None:
        raise RuntimeError("No camera found. Name matched camera 'Image3D_Cam' or set scene.camera.")
    scene.camera = cam
    scene.render.resolution_x = width
    scene.render.resolution_y = height
    scene.render.resolution_percentage = 100
    scene.render.image_settings.file_format = "PNG"
    scene.render.image_settings.color_mode = "RGBA"

    preview_path = out_dir / "render_preview.png"
    scene.render.filepath = str(preview_path)
    bpy.ops.render.render(write_still=True)

    img = bpy.data.images.load(str(preview_path))
    pixels = list(img.pixels)
    mask_img = bpy.data.images.new("temp_mask", width=width, height=height)
    mask_pixels = []
    for i in range(0, len(pixels), 4):
        a = 1.0 if pixels[i + 3] > 0.5 else 0.0
        mask_pixels.extend([a, a, a, 1.0])
    mask_img.pixels = mask_pixels
    mask_img.filepath_raw = str(out_dir / "render_mask.png")
    mask_img.file_format = "PNG"
    mask_img.save()
    bpy.data.images.remove(img)
    bpy.data.images.remove(mask_img)


def render_ortho_sheet(scene, out_dir: Path):
    center, size = get_scene_bounds()
    ortho_scale = max(size.x, size.y, size.z, 0.1) * 1.35
    dist = ortho_scale * 2.5

    cam_data = bpy.data.cameras.new("OrthoAuditCam")
    cam_data.type = "ORTHO"
    cam_data.ortho_scale = ortho_scale
    cam_obj = bpy.data.objects.new("OrthoAuditCam", cam_data)
    scene.collection.objects.link(cam_obj)

    orig_cam = scene.camera
    scene.camera = cam_obj
    scene.render.resolution_x = 512
    scene.render.resolution_y = 512

    views = {
        "ortho_front": (Vector((0, -dist, 0)), (math.radians(90), 0, 0)),
        "ortho_right": (Vector((dist, 0, 0)), (math.radians(90), 0, math.radians(90))),
        "ortho_top": (Vector((0, 0, dist)), (0, 0, 0)),
        "ortho_back": (Vector((0, dist, 0)), (math.radians(90), 0, math.radians(180))),
    }

    for name, (offset, rot) in views.items():
        cam_obj.location = center + offset
        cam_obj.rotation_euler = rot
        scene.render.filepath = str(out_dir / f"{name}.png")
        bpy.ops.render.render(write_still=True)

    scene.camera = orig_cam
    bpy.data.objects.remove(cam_obj, do_unlink=True)
    bpy.data.cameras.remove(cam_data)


def main():
    args = parse_args()
    out_dir = Path(args.out)
    out_dir.mkdir(parents=True, exist_ok=True)

    bpy.ops.wm.read_factory_settings(use_empty=True)
    runpy.run_path(args.script, run_name="__main__")

    scene = bpy.context.scene
    configure_render_engine(scene)

    audit = audit_meshes()
    with open(out_dir / "audit.json", "w", encoding="utf-8") as f:
        json.dump(audit, f, indent=2)

    if args.export:
        bpy.ops.file.pack_all()
        bpy.ops.wm.save_as_mainfile(filepath=str(out_dir / "model.blend"))
        bpy.ops.export_scene.gltf(
            filepath=str(out_dir / "model.glb"),
            export_format="GLB",
            export_texcoords=True,
            export_normals=True,
            export_materials="EXPORT",
        )
        if hasattr(bpy.ops.wm, "obj_export"):
            bpy.ops.wm.obj_export(filepath=str(out_dir / "model.obj"))
        else:
            bpy.ops.export_scene.obj(filepath=str(out_dir / "model.obj"))
    else:
        render_matched_and_mask(scene, out_dir, args.width, args.height)
        render_ortho_sheet(scene, out_dir)

    print(json.dumps({
        "is_all_quad": audit["is_all_quad"],
        "quads": audit["quads"],
        "tris": audit["tris"],
        "ngons": audit["ngons"],
        "non_manifold_edges": audit["non_manifold_edges"],
    }, indent=2))


if __name__ == "__main__":
    main()
```

### Script 4: `scripts/compare_render.py`

```python
#!/usr/bin/env python3
"""
Image3D Pixel Comparison & Diagnostic Engine
Compares rendered 3D model against the reference image using:
- Silhouette IoU & Boundary pixel distance
- Structural Similarity (SSIM)
- CIELAB Delta-E color accuracy
- 3x3 spatial region diagnostic breakdown
"""

import argparse
import json
from pathlib import Path
import cv2
import numpy as np


def compute_ssim(img1: np.ndarray, img2: np.ndarray, mask: np.ndarray) -> float:
    g1 = cv2.cvtColor(img1, cv2.COLOR_BGR2GRAY).astype(np.float64)
    g2 = cv2.cvtColor(img2, cv2.COLOR_BGR2GRAY).astype(np.float64)
    c1, c2 = (0.01 * 255) ** 2, (0.03 * 255) ** 2
    mu1 = cv2.GaussianBlur(g1, (11, 11), 1.5)
    mu2 = cv2.GaussianBlur(g2, (11, 11), 1.5)
    mu1_sq, mu2_sq, mu1_mu2 = mu1 ** 2, mu2 ** 2, mu1 * mu2
    sigma1_sq = cv2.GaussianBlur(g1 ** 2, (11, 11), 1.5) - mu1_sq
    sigma2_sq = cv2.GaussianBlur(g2 ** 2, (11, 11), 1.5) - mu2_sq
    sigma12 = cv2.GaussianBlur(g1 * g2, (11, 11), 1.5) - mu1_mu2
    ssim_map = ((2 * mu1_mu2 + c1) * (2 * sigma12 + c2)) / ((mu1_sq + mu2_sq + c1) * (sigma1_sq + sigma2_sq + c2))
    fg = mask > 128
    return float(ssim_map[fg].mean()) if fg.any() else float(ssim_map.mean())


def bgr_to_cie_lab(bgr: np.ndarray) -> np.ndarray:
    lab = cv2.cvtColor(bgr, cv2.COLOR_BGR2LAB).astype(np.float32)
    lab[:, :, 0] = lab[:, :, 0] * (100.0 / 255.0)
    lab[:, :, 1] = lab[:, :, 1] - 128.0
    lab[:, :, 2] = lab[:, :, 2] - 128.0
    return lab


def boundary_error_px(mask_a: np.ndarray, mask_b: np.ndarray) -> float:
    edge_a = cv2.Canny(mask_a, 50, 150) > 0
    edge_b = cv2.Canny(mask_b, 50, 150) > 0
    if not edge_a.any() or not edge_b.any():
        return 999.0
    dist_to_b = cv2.distanceTransform((~edge_b).astype(np.uint8), cv2.DIST_L2, 5)
    dist_to_a = cv2.distanceTransform((~edge_a).astype(np.uint8), cv2.DIST_L2, 5)
    return float(0.5 * (dist_to_b[edge_a].mean() + dist_to_a[edge_b].mean()))


def main():
    parser = argparse.ArgumentParser(description="Compare rendered 3D preview to reference image.")
    parser.add_argument("--ref", required=True)
    parser.add_argument("--ref-mask", required=True)
    parser.add_argument("--render", required=True)
    parser.add_argument("--render-mask", required=True)
    parser.add_argument("--out", required=True)
    args = parser.parse_args()

    out_dir = Path(args.out)
    out_dir.mkdir(parents=True, exist_ok=True)

    ref_bgr = cv2.imread(args.ref, cv2.IMREAD_COLOR)
    ref_mask = cv2.imread(args.ref_mask, cv2.IMREAD_GRAYSCALE)
    ren_bgr = cv2.imread(args.render, cv2.IMREAD_COLOR)
    ren_mask = cv2.imread(args.render_mask, cv2.IMREAD_GRAYSCALE)

    h, w = ref_bgr.shape[:2]
    ren_bgr = cv2.resize(ren_bgr, (w, h), interpolation=cv2.INTER_AREA)
    ren_mask = cv2.resize(ren_mask, (w, h), interpolation=cv2.INTER_NEAREST)

    ref_fg = ref_mask > 128
    ren_fg = ren_mask > 128
    inter = np.logical_and(ref_fg, ren_fg)
    union = np.logical_or(ref_fg, ren_fg)

    iou = float(inter.sum() / max(union.sum(), 1))
    b_err = boundary_error_px(ref_mask, ren_mask)
    ssim = compute_ssim(ref_bgr, ren_bgr, union.astype(np.uint8) * 255)

    lab_ref = bgr_to_cie_lab(ref_bgr)
    lab_ren = bgr_to_cie_lab(ren_bgr)
    delta_e_map = np.linalg.norm(lab_ref - lab_ren, axis=2)
    mean_de = float(delta_e_map[inter].mean()) if inter.any() else 999.0

    sil_diff = np.zeros((h, w, 3), dtype=np.uint8)
    sil_diff[inter] = (0, 200, 0)
    sil_diff[np.logical_and(ref_fg, ~ren_fg)] = (0, 0, 230)
    sil_diff[np.logical_and(~ref_fg, ren_fg)] = (230, 80, 0)
    cv2.imwrite(str(out_dir / "diff_silhouette.png"), sil_diff)

    de_vis = np.clip(delta_e_map * 5.0, 0, 255).astype(np.uint8)
    de_vis[~union] = 0
    heatmap = cv2.applyColorMap(de_vis, cv2.COLORMAP_JET)
    cv2.imwrite(str(out_dir / "diff_heatmap.png"), heatmap)

    ys, xs = np.where(union)
    bx0, bx1 = int(xs.min()), int(xs.max())
    by0, by1 = int(ys.min()), int(ys.max())
    bw, bh = max(bx1 - bx0, 1), max(by1 - by0, 1)

    grid_diag = {}
    y_names, x_names = ["top", "mid", "bottom"], ["left", "center", "right"]
    for gy in range(3):
        for gx in range(3):
            y0, y1 = by0 + gy * bh // 3, by0 + (gy + 1) * bh // 3
            x0, x1 = bx0 + gx * bw // 3, bx0 + (gx + 1) * bw // 3
            c_ref = ref_fg[y0:y1, x0:x1]
            c_ren = ren_fg[y0:y1, x0:x1]
            c_inter = np.logical_and(c_ref, c_ren)
            c_union = np.logical_or(c_ref, c_ren)
            c_iou = float(c_inter.sum() / max(c_union.sum(), 1)) if c_union.any() else 1.0
            c_de = float(delta_e_map[y0:y1, x0:x1][c_inter].mean()) if c_inter.any() else 0.0
            missing_px = int(np.logical_and(c_ref, ~c_ren).sum())
            extra_px = int(np.logical_and(~c_ref, c_ren).sum())
            c_l_diff = float((lab_ren[y0:y1, x0:x1, 0] - lab_ref[y0:y1, x0:x1, 0])[c_inter].mean()) if c_inter.any() else 0.0

            grid_diag[f"{y_names[gy]}_{x_names[gx]}"] = {
                "iou": round(c_iou, 3),
                "mean_delta_e": round(c_de, 2),
                "lightness_bias_L": round(c_l_diff, 2),
                "missing_3d_px": missing_px,
                "extra_3d_px": extra_px,
            }

    passed = (iou >= 0.95) and (ssim >= 0.88) and (mean_de <= 6.0)
    report = {
        "passed": passed,
        "metrics": {
            "silhouette_iou": round(iou, 4),
            "boundary_error_px": round(b_err, 2),
            "ssim": round(ssim, 4),
            "mean_delta_e": round(mean_de, 2),
        },
        "thresholds": {"silhouette_iou": 0.95, "ssim": 0.88, "mean_delta_e": 6.0},
        "grid_diagnostics": grid_diag,
    }

    with open(out_dir / "compare_report.json", "w", encoding="utf-8") as f:
        json.dump(report, f, indent=2)

    print(json.dumps(report["metrics"], indent=2))
    print("PASSED:" if passed else "NEEDS_FIX:", passed)


if __name__ == "__main__":
    main()
```
