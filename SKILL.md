---
name: image3d
description: Generates precision smooth 3D models with matched PBR textures and micro-details from an uploaded reference image using a Voxel-First -> 3D Gaussian Density Smoothing -> Surface Nets pipeline. Analyzes image pixels, sculpts a 3D voxel volume from silhouette/depth/primitives, extracts a smooth cube-free manifold mesh, maps pixel-aligned PBR textures in Blender, renders matched views, and iteratively compares against the source image until accuracy passes. Use whenever a user uploads or references an image and asks for a 3D model or textured 3D asset recreated from it.
license: MIT
compatibility: Requires Python 3.10+ (opencv-python, numpy, pillow) and Blender 3.6+ or 4.x CLI (blender) with shell execution.
allowed-tools: Bash Read Write Edit Glob
metadata:
  display_name: "Image3D"
  version: "3.0.0"
---

# Image3D — Voxel-First Smooth Image-to-3D Skill

Follow this closed-loop engineering pipeline whenever the user supplies a reference image (`<INPUT_IMAGE>`) to recreate as a 3D model.

**How the Voxel-First Smooth Pipeline Works:**
1. Build the 3D volume in **voxel space** (`scripts/voxel_builder.py`) using pixel-derived silhouette/depth relief + 3D sculpting primitives (`add_sphere`, `add_cylinder`, `add_box`, `add_capsule`, `add_cone`, `add_torus`, `carve_*`, `mirror_x`, `intersect_mask`).
2. Blur the voxel occupancy grid with a **3D Gaussian density filter** (`blur_sigma=0.8..1.6`), repair any diagonal pinches, and extract the smooth sub-voxel surface using **Surface Nets + Taubin polish** so **zero cubes or staircase ridges remain**.
3. Load the resulting smooth manifold mesh (`voxel_mesh.npz`) into Blender, apply smooth shading, bind pixel-aligned PBR maps (`albedo`, `normal`, `roughness`, `metallic`, `ao`), render matched + orthographic views, and iterate via `compare_render.py` until accuracy thresholds pass.

---

## Core Non-Negotiable Constraints

1. **Clean Manifold Topology**: Zero non-manifold edges (`non_manifold_edges == 0`), zero n-gons (`ngons == 0`), zero loose vertices (`loose_verts == 0`). Triangles and/or quads are both welcome—Surface Nets outputs clean watertight triangles with smooth sub-voxel vertex placement.
2. **Zero Visible Cubes**: Always tune `blur_sigma` (`0.8`–`1.0` for crisp hard-surface bevels, `1.1`–`1.6` for silky organic shapes) and `polish_iters` (`6`–`12`) so voxel stepping is completely gone.
3. **Full PBR Texture Fidelity**: Generate and assign `albedo.png`, `normal.png`, `roughness.png`, `metallic.png`, and `ao.png` with pixel-aligned UVs.
4. **Iterative Self-Correction Loop**: Render from the matched camera + 4 orthographic views, run `compare_render.py`, inspect `diff_silhouette.png`, `diff_heatmap.png`, and `ortho_*.png`, and refine voxels/materials/lighting until every threshold passes.

---

## Phase 0: Workspace & Tool Bootstrap

Create a workspace `./image3d_work/<asset_name>/`:
- `scripts/` — pipeline scripts
- `analysis/` — pixel analysis JSON & diagnostic maps
- `textures/` — PBR texture maps
- `sculpt_voxels.py` — your parametric voxel sculpting script
- `build_model.py` — your Blender scene/material/camera script
- `renders/` — matched render, mask, ortho views, and diff heatmaps
- `export/` — final `.glb`, `.blend`, `.obj`+`.mtl`

Before Phase 1, check if `scripts/analyze_image.py`, `scripts/extract_textures.py`, `scripts/voxel_builder.py`, `scripts/audit_and_render.py`, and `scripts/compare_render.py` exist on disk. If not, write all 5 verbatim from the **Embedded Tool Scripts** section at the bottom of this file into `./image3d_work/<asset_name>/scripts/`.

Verify dependencies once:
```bash
python3 -c "import cv2, numpy, PIL; print('Python CV stack OK')"
blender --version
```

---

## Phase 1: Deep Pixel Analysis

Run the pixel analyzer on the reference image:

```bash
python3 ./image3d_work/<asset_name>/scripts/analyze_image.py \
  --image "<INPUT_IMAGE>" \
  --out "./image3d_work/<asset_name>/analysis"
```

Read `analysis/analysis.json` and visually inspect `analysis/diagnostic_overlay.png`, `analysis/mask.png`, `analysis/edges.png`, and `analysis/height_map.png`. Decide:
- **Base Voxel Mode**:
  - `"revolve"`: radially symmetric objects (cups, vases, bottles, lamps, cans, chess pieces, wheels).
  - `"ellipsoid"`: organic/rounded objects, characters, creatures, pillows, handles, shoes, helmets.
  - `"extrude_bevel"`: flat-faced mechanical/hard-surface objects, phones, badges, signs, slabs.
- **3D Sculpting Additions / Carvings**: inspect `edges.png` and `height_map.png` for handles, hollow openings, legs, arms, recessed screens, bezels, rims, or protruding parts that need `add_*` / `carve_*` calls on top of the base voxel shape.
- **Material Zones (`mat_id`)**: assign `mat_id=0` (primary), `mat_id=1` (metal/trim), `mat_id=2` (glossy/glass/screen), etc., so parts get accurate roughness and metallic behavior.

---

## Phase 2: PBR Texture & Micro-Detail Extraction

Generate initial pixel-derived PBR maps:

```bash
python3 ./image3d_work/<asset_name>/scripts/extract_textures.py \
  --image "<INPUT_IMAGE>" \
  --mask "./image3d_work/<asset_name>/analysis/mask.png" \
  --out "./image3d_work/<asset_name>/textures"
```

Outputs: `albedo.png`, `normal.png`, `roughness.png`, `metallic.png`, `ao.png`.

---

## Phase 3: Voxel Sculpting & Smooth Surface Nets (`sculpt_voxels.py`)

Write `./image3d_work/<asset_name>/sculpt_voxels.py` importing `VoxelGrid` from `./scripts/voxel_builder.py`.

### Example `sculpt_voxels.py` Pattern

```python
import sys
from pathlib import Path
sys.path.insert(0, str(Path(__file__).parent / "scripts"))
from voxel_builder import VoxelGrid

WORK = Path(__file__).parent

# 1. Initialize base 3D voxel volume from image mask + height relief
#    mode: "ellipsoid" | "revolve" | "extrude_bevel"
vg = VoxelGrid.from_image_relief(
    mask_path=WORK / "analysis/mask.png",
    height_path=WORK / "analysis/height_map.png",
    res=104,                 # 80..136 (higher = sharper details)
    depth_scale=0.55,        # front-to-back depth relative to max(width, height)
    mode="ellipsoid",
)

# 2. Sculpt/refine 3D features in normalized [-1..1] object space
#    X: [-1 left .. +1 right], Y: [-1 front .. +1 back], Z: [-1 bottom .. +1 top]
# Examples:
# vg.add_cylinder(center=(0.0, 0.0, 0.2), radius_2d=(0.72, 0.72), span=(-0.5, 1.05), axis="z", carve=True)
# vg.add_torus(center=(0.75, 0.0, 0.0), major_r=0.35, minor_r=0.10, axis="y", mat_id=1)
# vg.add_sphere(center=(0.0, -0.35, 0.4), radius_xyz=(0.2, 0.2, 0.2), mat_id=1)
# vg.add_box(center=(0.0, 0.0, -0.8), size_xyz=(1.4, 0.8, 0.2), mat_id=0)
# vg.intersect_mask(WORK / "analysis/mask.png")  # optional: clamp front silhouette strictly to mask
# vg.mirror_x()                                   # optional if horizontal_symmetry_iou >= 0.90

# 3. Gaussian-blur voxel density + Surface Nets + Taubin polish (zero cubes!)
vg.save_smooth_surface_npz(
    out_path=WORK / "voxel_mesh.npz",
    blur_sigma=1.15,         # 0.8..1.0 crisp hard-surface, 1.1..1.6 smooth organic
    polish_iters=8,          # light Taubin polish after Surface Nets
)
```

Run it:
```bash
python3 ./image3d_work/<asset_name>/sculpt_voxels.py
```

---

## Phase 4: Blender Assembly (`build_model.py`)

Write `./image3d_work/<asset_name>/build_model.py` using this deterministic template:

```python
import json
import math
from pathlib import Path
import numpy as np
import bpy
from mathutils import Vector

WORK = Path(__file__).parent
ANALYSIS = json.loads((WORK / "analysis/analysis.json").read_text(encoding="utf-8"))
DATA = np.load(WORK / "voxel_mesh.npz")

# Tunable parameters
CORRECTIVE_SMOOTH_ITERS = 2  # 0..4 subtle extra smoothing in Blender
CAM_TYPE = "PERSP"           # "PERSP" or "ORTHO"
LENS_MM = 65.0               # 35-50mm wide, 65-85mm natural product, or CAM_TYPE="ORTHO"
DEPTH_FRAME_COMP = 1.00      # Tune 0.95..1.05 if silhouette slightly too small/large
KEY_POWER = 3.5
FILL_POWER = 1.4
MAT_OVERRIDES = {
    0: {"roughness_mult": 1.0, "metallic_add": 0.0, "tint": (1.0, 1.0, 1.0)},
}


def load_tex(path: Path, colorspace: str):
    img = bpy.data.images.load(str(path), check_existing=True)
    img.colorspace_settings.name = colorspace
    return img


def make_pbr_material(mat_id: int):
    mat = bpy.data.materials.new(name=f"Image3D_Mat_{mat_id}")
    mat.use_nodes = True
    nt = mat.node_tree
    nt.nodes.clear()

    out = nt.nodes.new("ShaderNodeOutputMaterial")
    bsdf = nt.nodes.new("ShaderNodeBsdfPrincipled")
    nt.links.new(bsdf.outputs["BSDF"], out.inputs["Surface"])

    spec_in = bsdf.inputs.get("Specular IOR Level") or bsdf.inputs.get("Specular")
    if spec_in:
        spec_in.default_value = 0.5

    uv_node = nt.nodes.new("ShaderNodeTexCoord")

    tex_alb = nt.nodes.new("ShaderNodeTexImage")
    tex_alb.image = load_tex(WORK / "textures/albedo.png", "sRGB")
    nt.links.new(uv_node.outputs["UV"], tex_alb.inputs["Vector"])

    tex_ao = nt.nodes.new("ShaderNodeTexImage")
    tex_ao.image = load_tex(WORK / "textures/ao.png", "Non-Color")
    nt.links.new(uv_node.outputs["UV"], tex_ao.inputs["Vector"])

    ov = MAT_OVERRIDES.get(mat_id, MAT_OVERRIDES[0])
    mix_ao = nt.nodes.new("ShaderNodeMix")
    mix_ao.data_type = "RGBA"
    mix_ao.blend_type = "MULTIPLY"
    mix_ao.inputs["Factor"].default_value = 0.75
    nt.links.new(tex_alb.outputs["Color"], mix_ao.inputs[6])
    nt.links.new(tex_ao.outputs["Color"], mix_ao.inputs[7])

    mix_tint = nt.nodes.new("ShaderNodeMix")
    mix_tint.data_type = "RGBA"
    mix_tint.blend_type = "MULTIPLY"
    mix_tint.inputs["Factor"].default_value = 1.0
    mix_tint.inputs[7].default_value = (*ov["tint"], 1.0)
    nt.links.new(mix_ao.outputs[2], mix_tint.inputs[6])
    nt.links.new(mix_tint.outputs[2], bsdf.inputs["Base Color"])

    tex_rough = nt.nodes.new("ShaderNodeTexImage")
    tex_rough.image = load_tex(WORK / "textures/roughness.png", "Non-Color")
    nt.links.new(uv_node.outputs["UV"], tex_rough.inputs["Vector"])
    rough_math = nt.nodes.new("ShaderNodeMath")
    rough_math.operation = "MULTIPLY"
    rough_math.use_clamp = True
    rough_math.inputs[1].default_value = ov["roughness_mult"]
    nt.links.new(tex_rough.outputs["Color"], rough_math.inputs[0])
    nt.links.new(rough_math.outputs["Value"], bsdf.inputs["Roughness"])

    tex_met = nt.nodes.new("ShaderNodeTexImage")
    tex_met.image = load_tex(WORK / "textures/metallic.png", "Non-Color")
    nt.links.new(uv_node.outputs["UV"], tex_met.inputs["Vector"])
    met_math = nt.nodes.new("ShaderNodeMath")
    met_math.operation = "ADD"
    met_math.use_clamp = True
    met_math.inputs[1].default_value = ov["metallic_add"]
    nt.links.new(tex_met.outputs["Color"], met_math.inputs[0])
    nt.links.new(met_math.outputs["Value"], bsdf.inputs["Metallic"])

    tex_norm = nt.nodes.new("ShaderNodeTexImage")
    tex_norm.image = load_tex(WORK / "textures/normal.png", "Non-Color")
    nt.links.new(uv_node.outputs["UV"], tex_norm.inputs["Vector"])
    norm_map = nt.nodes.new("ShaderNodeNormalMap")
    norm_map.inputs["Strength"].default_value = 0.85
    nt.links.new(tex_norm.outputs["Color"], norm_map.inputs["Color"])
    nt.links.new(norm_map.outputs["Normal"], bsdf.inputs["Normal"])

    return mat


def build():
    verts = DATA["verts"].tolist()
    faces = DATA["faces"].tolist()
    uvs = DATA["uvs"]
    mat_ids = DATA["mat_ids"].tolist()

    mesh = bpy.data.meshes.new("Image3D_Mesh")
    mesh.from_pydata(verts, [], faces)
    mesh.update()

    unique_mats = sorted(set(mat_ids))
    mat_slot_map = {}
    for idx, mid in enumerate(unique_mats):
        mesh.materials.append(make_pbr_material(mid))
        mat_slot_map[mid] = idx
    for f, mid in zip(mesh.polygons, mat_ids):
        f.material_index = mat_slot_map[mid]
        f.use_smooth = True

    uv_layer = mesh.uv_layers.new(name="UVMap")
    for poly in mesh.polygons:
        for loop_idx in poly.loop_indices:
            v_idx = mesh.loops[loop_idx].vertex_index
            uv_layer.data[loop_idx].uv = (float(uvs[v_idx, 0]), float(uvs[v_idx, 1]))

    obj = bpy.data.objects.new("Image3D_Model", mesh)
    bpy.context.scene.collection.objects.link(obj)

    if CORRECTIVE_SMOOTH_ITERS > 0:
        cs = obj.modifiers.new(name="PolishSmooth", type="CORRECTIVE_SMOOTH")
        cs.factor = 0.5
        cs.iterations = CORRECTIVE_SMOOTH_ITERS
        cs.use_only_smooth = True

    scene = bpy.context.scene
    img_w = ANALYSIS["image_size"]["width"]
    img_h = ANALYSIS["image_size"]["height"]
    bf = ANALYSIS["object_bbox_normalized_frame"]
    h_ratio = max(bf["height_ratio"], 0.05)
    x_center = bf["x_center"]
    y_center = bf["y_center"]

    cam_data = bpy.data.cameras.new("Image3D_Cam")
    cam_data.sensor_fit = "VERTICAL"
    cam_data.sensor_height = 24.0
    cam_data.type = CAM_TYPE
    cam_obj = bpy.data.objects.new("Image3D_Cam", cam_data)
    scene.collection.objects.link(cam_obj)
    scene.camera = cam_obj

    h_obj = 2.0
    vis_h = (h_obj / h_ratio) * DEPTH_FRAME_COMP
    vis_w = vis_h * (img_w / max(img_h, 1))
    shift_x = (0.5 - x_center) * vis_w
    shift_z = (y_center - 0.5) * vis_h

    if CAM_TYPE == "ORTHO":
        cam_data.ortho_scale = vis_h
        cam_obj.location = Vector((shift_x, -6.0, shift_z))
    else:
        cam_data.lens = LENS_MM
        dist = (LENS_MM / cam_data.sensor_height) * vis_h
        cam_obj.location = Vector((shift_x, -dist, shift_z))
    cam_obj.rotation_euler = (math.radians(90), 0.0, 0.0)

    ld = ANALYSIS["estimated_light_direction"]
    kx = ld["x_right"] * 4.5
    kz = max(1.0, ld["y_up"] * 4.5 + 2.5)

    def add_light(name, ltype, loc, energy, size=3.0):
        ldata = bpy.data.lights.new(name=name, type=ltype)
        ldata.energy = energy
        if ltype == "AREA":
            ldata.size = size
        lobj = bpy.data.objects.new(name, ldata)
        lobj.location = Vector(loc)
        direction = Vector((0, 0, 0)) - lobj.location
        lobj.rotation_euler = direction.to_track_quat("-Z", "Y").to_euler()
        scene.collection.objects.link(lobj)

    add_light("KeyLight", "AREA", (kx, -4.5, kz), KEY_POWER * 100.0, size=4.0)
    add_light("FillLight", "AREA", (-kx * 0.8 - 2.0, -4.0, -0.5), FILL_POWER * 75.0, size=5.0)
    add_light("RimLight", "AREA", (0.0, 4.5, 3.0), 120.0, size=4.5)

    world = bpy.data.worlds.new("Image3D_World")
    scene.world = world
    world.use_nodes = True
    bg = world.node_tree.nodes.get("Background")
    if bg:
        bg.inputs["Color"].default_value = (0.45, 0.45, 0.45, 1.0)
        bg.inputs["Strength"].default_value = 0.6


build()
```

---

## Phase 5: Audit, Render & Self-Correction Loop

1. **Audit Topology & Render Views**:
```bash
blender --background --python ./image3d_work/<asset_name>/scripts/audit_and_render.py -- \
  --script "./image3d_work/<asset_name>/build_model.py" \
  --out "./image3d_work/<asset_name>/renders" \
  --width <IMG_W> --height <IMG_H>
```

2. **Compare Against Reference Image**:
```bash
python3 ./image3d_work/<asset_name>/scripts/compare_render.py \
  --ref "<INPUT_IMAGE>" \
  --ref-mask "./image3d_work/<asset_name>/analysis/mask.png" \
  --render "./image3d_work/<asset_name>/renders/render_preview.png" \
  --render-mask "./image3d_work/<asset_name>/renders/render_mask.png" \
  --out "./image3d_work/<asset_name>/renders"
```

3. **Inspect & Fix**:
Read `renders/audit.json` and `renders/compare_report.json`. Visually inspect `renders/render_preview.png`, `diff_silhouette.png`, `diff_heatmap.png`, and `ortho_right.png` / `ortho_top.png` / `ortho_back.png`:
- **Red in `diff_silhouette.png` (missing 3D geometry)**: Add voxels (`add_box`, `add_sphere`, `add_cylinder`, `add_torus`), widen `depth_scale`, or decrease `DEPTH_FRAME_COMP` if globally undersized.
- **Blue in `diff_silhouette.png` (extra protruding 3D geometry)**: Carve voxels (`carve=True`), call `vg.intersect_mask(...)`, or increase `DEPTH_FRAME_COMP` slightly.
- **Any residual stepping or lumpiness**: Increase `blur_sigma` (`1.15 -> 1.45`) or `polish_iters` (`8 -> 16`) in `sculpt_voxels.py`, or increase `res` (`96 -> 128`) for finer voxel detail.
- **`lightness_bias_L` off or `mean_delta_e > 6.0`**: Adjust `KEY_POWER`, `FILL_POWER`, `MAT_OVERRIDES[id]["tint"]`, or `roughness_mult`.
- **Flat or strange side/back in `ortho_right.png` / `ortho_top.png`**: Switch `mode="revolve"` (for symmetric radial objects) or sculpt real 3D depth with `add_cylinder` / `add_sphere` / `carve=True` in `sculpt_voxels.py`.

4. **Stopping Criteria**:
Iterate until **all** pass (or up to 6 rounds):
- `non_manifold_edges == 0`, `ngons == 0`, `loose_verts == 0`
- `uv_missing_objects == []`
- `silhouette_iou >= 0.95`
- `ssim >= 0.88`
- `mean_delta_e <= 6.0`

5. **Final Export**:
```bash
blender --background --python ./image3d_work/<asset_name>/scripts/audit_and_render.py -- \
  --script "./image3d_work/<asset_name>/build_model.py" \
  --out "./image3d_work/<asset_name>/export" \
  --export
```

---

## Embedded Tool Scripts

Write these 5 scripts into `./image3d_work/<asset_name>/scripts/` if not already present.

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

### Script 3: `scripts/voxel_builder.py`

```python
#!/usr/bin/env python3
"""
Image3D Voxel-First Sculptor & Smooth Surface Nets Mesh Builder
1. Builds 3D voxels from image mask + height relief (ellipsoid / revolve / extrude_bevel).
2. Provides 3D sculpting primitives (add/carve boxes, spheres, cylinders, capsules, cones, torus, mirror, intersect_mask).
3. Blurs the binary voxel grid with a 3D Gaussian density filter so cubes vanish completely.
4. Repairs diagonal pinches for 100% manifoldness and extracts the smooth sub-voxel surface via Surface Nets + Taubin polish.
5. Exports voxel_mesh.npz with verts, smooth manifold triangle faces, pixel-aligned UVs, and per-face mat_ids.
"""

import argparse
from pathlib import Path
import cv2
import numpy as np


def fast_gaussian_blur_3d(vol: np.ndarray, sigma: float = 1.15) -> np.ndarray:
    if sigma <= 0:
        return vol.astype(np.float32)
    radius = max(1, int(np.ceil(2.5 * sigma)))
    x = np.arange(-radius, radius + 1, dtype=np.float32)
    k = np.exp(-0.5 * (x / sigma) ** 2)
    k /= k.sum()
    out = vol.astype(np.float32)
    for axis in range(3):
        padded = np.pad(out, [(radius, radius) if i == axis else (0, 0) for i in range(3)], mode="constant")
        res = np.zeros_like(out)
        for i, w in enumerate(k):
            sl = [slice(None)] * 3
            sl[axis] = slice(i, i + out.shape[axis])
            res += w * padded[tuple(sl)]
        out = res
    return out


def fix_field_manifold(field: np.ndarray) -> np.ndarray:
    f = field.copy()
    for _ in range(12):
        changed = False
        for axis in range(3):
            fp = np.moveaxis(f, axis, 0)
            s = fp >= 0
            a, b, c_, d = s[:, :-1, :-1], s[:, 1:, :-1], s[:, :-1, 1:], s[:, 1:, 1:]
            p1 = a & d & (~b) & (~c_)
            p2 = b & c_ & (~a) & (~d)
            if p1.any():
                fp[:, 1:, :-1][p1] = 1e-4
                changed = True
            if p2.any():
                fp[:, :-1, :-1][p2] = 1e-4
                changed = True
            f = np.moveaxis(fp, 0, axis)
        if not changed:
            break
    return f


class VoxelGrid:
    def __init__(self, shape, bbox_norm=None, image_size=None, aspect_ratio=1.0, pad=4):
        self.occ = np.zeros(shape, dtype=bool)
        self.mat = np.zeros(shape, dtype=np.uint8)
        self.bbox_norm = bbox_norm or {"x": 0.0, "y": 0.0, "w": 1.0, "h": 1.0}
        self.image_size = image_size or {"width": 1024, "height": 1024}
        self.aspect_ratio = float(aspect_ratio)
        self.pad = pad

    @classmethod
    def from_image_relief(cls, mask_path, height_path=None, res=96, depth_scale=0.55, mode="ellipsoid"):
        mask = cv2.imread(str(mask_path), cv2.IMREAD_GRAYSCALE)
        if mask is None:
            raise FileNotFoundError(f"Mask not found: {mask_path}")
        H_img, W_img = mask.shape[:2]
        ys, xs = np.where(mask > 128)
        if len(xs) == 0:
            raise RuntimeError("Empty foreground mask.")
        x0, x1, y0, y1 = int(xs.min()), int(xs.max()), int(ys.min()), int(ys.max())
        bw, bh = x1 - x0 + 1, y1 - y0 + 1
        aspect = bw / max(bh, 1)

        pad = 4
        span = max(16, res - 2 * pad)
        if aspect >= 1.0:
            nx = span
            nz = max(8, int(round(span / aspect)))
        else:
            nz = span
            nx = max(8, int(round(span * aspect)))
        ny = max(12, int(round(max(nx, nz) * depth_scale)))
        if mode == "revolve":
            ny = nx

        vg = cls(
            shape=(nx + 2 * pad, ny + 2 * pad, nz + 2 * pad),
            bbox_norm={"x": x0 / W_img, "y": y0 / H_img, "w": bw / W_img, "h": bh / H_img},
            image_size={"width": W_img, "height": H_img},
            aspect_ratio=aspect,
            pad=pad,
        )

        crop_m = cv2.resize(mask[y0:y1 + 1, x0:x1 + 1], (nx, nz), interpolation=cv2.INTER_AREA) > 128
        if height_path and Path(height_path).exists():
            h_img = cv2.imread(str(height_path), cv2.IMREAD_GRAYSCALE)
            crop_h = cv2.resize(h_img[y0:y1 + 1, x0:x1 + 1], (nx, nz), interpolation=cv2.INTER_AREA).astype(np.float32) / 255.0
        else:
            crop_h = crop_m.astype(np.float32)

        dist = cv2.distanceTransform(crop_m.astype(np.uint8) * 255, cv2.DIST_L2, 5)
        if dist.max() > 0:
            dist /= dist.max()

        cy = vg.occ.shape[1] // 2
        if mode == "revolve":
            cx = nx / 2.0
            yy = np.arange(vg.occ.shape[1]) - cy
            xx = np.arange(vg.occ.shape[0]) - (pad + cx - 0.5)
            r_grid = np.sqrt(xx[:, None] ** 2 + yy[None, :] ** 2)
            for iz in range(nz):
                row = nz - 1 - iz
                fg_cols = np.where(crop_m[row])[0]
                if len(fg_cols) > 0:
                    rad = 0.5 * (fg_cols.max() - fg_cols.min() + 1)
                    vg.occ[:, :, iz + pad] |= (r_grid <= rad)
        elif mode == "extrude_bevel":
            half_t = max(2, int(round(ny * 0.42)))
            for iz in range(nz):
                row = nz - 1 - iz
                cols = crop_m[row]
                if cols.any():
                    bevel = np.clip(dist[row] * 4.0, 0.35, 1.0)
                    for ix in np.where(cols)[0]:
                        ht = max(1, int(round(half_t * bevel[ix])))
                        vg.occ[ix + pad, max(1, cy - ht):min(vg.occ.shape[1] - 1, cy + ht + 1), iz + pad] = True
        else:  # ellipsoid
            relief = np.sqrt(np.clip(0.75 * dist + 0.25 * crop_h, 0.0, 1.0))
            half_thick = relief * (ny * 0.46)
            for iz in range(nz):
                row = nz - 1 - iz
                for ix in np.where(crop_m[row])[0]:
                    ht = max(1, int(round(half_thick[row, ix])))
                    y_lo = max(1, cy - ht)
                    y_hi = min(vg.occ.shape[1] - 1, cy + ht + 1)
                    vg.occ[ix + pad, y_lo:y_hi, iz + pad] = True

        return vg

    def _inner_dims(self):
        return (
            self.occ.shape[0] - 2 * self.pad,
            self.occ.shape[1] - 2 * self.pad,
            self.occ.shape[2] - 2 * self.pad,
        )

    def _norm_to_grid(self, x, y, z):
        sx, sy, sz = self._inner_dims()
        return (
            (x * 0.5 + 0.5) * sx + self.pad,
            (y * 0.5 + 0.5) * sy + self.pad,
            (z * 0.5 + 0.5) * sz + self.pad,
        )

    def _apply_mask(self, m, mat_id=0, carve=False):
        if carve:
            self.occ[m] = False
        else:
            self.occ[m] = True
            self.mat[m] = mat_id

    def add_box(self, center, size_xyz, mat_id=0, carve=False):
        cx, cy, cz = self._norm_to_grid(*center)
        sx, sy, sz = self._inner_dims()
        hx = max(0.5, size_xyz[0] * 0.25 * sx)
        hy = max(0.5, size_xyz[1] * 0.25 * sy)
        hz = max(0.5, size_xyz[2] * 0.25 * sz)
        x, y, z = np.ogrid[:self.occ.shape[0], :self.occ.shape[1], :self.occ.shape[2]]
        m = (np.abs(x - cx) <= hx) & (np.abs(y - cy) <= hy) & (np.abs(z - cz) <= hz)
        self._apply_mask(m, mat_id, carve)

    def add_sphere(self, center, radius_xyz, mat_id=0, carve=False):
        cx, cy, cz = self._norm_to_grid(*center)
        sx, sy, sz = self._inner_dims()
        rx = max(1.0, radius_xyz[0] * 0.5 * sx)
        ry = max(1.0, radius_xyz[1] * 0.5 * sy)
        rz = max(1.0, radius_xyz[2] * 0.5 * sz)
        x, y, z = np.ogrid[:self.occ.shape[0], :self.occ.shape[1], :self.occ.shape[2]]
        m = ((x - cx) / rx) ** 2 + ((y - cy) / ry) ** 2 + ((z - cz) / rz) ** 2 <= 1.0
        self._apply_mask(m, mat_id, carve)

    def add_cylinder(self, center, radius_2d, span, axis="z", mat_id=0, carve=False):
        cx, cy, cz = self._norm_to_grid(*center)
        sx, sy, sz = self._inner_dims()
        x, y, z = np.ogrid[:self.occ.shape[0], :self.occ.shape[1], :self.occ.shape[2]]
        lo, hi = (span[0] * 0.5 + 0.5), (span[1] * 0.5 + 0.5)
        if axis == "z":
            rx, ry = max(1.0, radius_2d[0] * 0.5 * sx), max(1.0, radius_2d[1] * 0.5 * sy)
            m = (((x - cx) / rx) ** 2 + ((y - cy) / ry) ** 2 <= 1.0) & (z >= lo * sz + self.pad) & (z <= hi * sz + self.pad)
        elif axis == "y":
            rx, rz = max(1.0, radius_2d[0] * 0.5 * sx), max(1.0, radius_2d[1] * 0.5 * sz)
            m = (((x - cx) / rx) ** 2 + ((z - cz) / rz) ** 2 <= 1.0) & (y >= lo * sy + self.pad) & (y <= hi * sy + self.pad)
        else:
            ry, rz = max(1.0, radius_2d[0] * 0.5 * sy), max(1.0, radius_2d[1] * 0.5 * sz)
            m = (((y - cy) / ry) ** 2 + ((z - cz) / rz) ** 2 <= 1.0) & (x >= lo * sx + self.pad) & (x <= hi * sx + self.pad)
        self._apply_mask(m, mat_id, carve)

    def add_torus(self, center, major_r, minor_r, axis="y", mat_id=0, carve=False):
        cx, cy, cz = self._norm_to_grid(*center)
        sx, sy, sz = self._inner_dims()
        s = 0.5 * max(sx, sy, sz)
        R, r = max(1.0, major_r * s), max(0.8, minor_r * s)
        x, y, z = np.ogrid[:self.occ.shape[0], :self.occ.shape[1], :self.occ.shape[2]]
        dx, dy, dz = x - cx, y - cy, z - cz
        if axis == "z":
            q = np.sqrt(dx ** 2 + dy ** 2) - R
            m = (q ** 2 + dz ** 2) <= r ** 2
        elif axis == "y":
            q = np.sqrt(dx ** 2 + dz ** 2) - R
            m = (q ** 2 + dy ** 2) <= r ** 2
        else:
            q = np.sqrt(dy ** 2 + dz ** 2) - R
            m = (q ** 2 + dx ** 2) <= r ** 2
        self._apply_mask(m, mat_id, carve)

    def add_capsule(self, p1, p2, radius, mat_id=0, carve=False):
        a = np.array(self._norm_to_grid(*p1), dtype=np.float32)
        b = np.array(self._norm_to_grid(*p2), dtype=np.float32)
        sx, sy, sz = self._inner_dims()
        rad = max(1.0, radius * 0.5 * max(sx, sy, sz))
        x, y, z = np.meshgrid(
            np.arange(self.occ.shape[0], dtype=np.float32),
            np.arange(self.occ.shape[1], dtype=np.float32),
            np.arange(self.occ.shape[2], dtype=np.float32),
            indexing="ij",
        )
        ab = b - a
        ab_len2 = max(float(np.dot(ab, ab)), 1e-6)
        t = np.clip(((x - a[0]) * ab[0] + (y - a[1]) * ab[1] + (z - a[2]) * ab[2]) / ab_len2, 0.0, 1.0)
        m = ((x - (a[0] + t * ab[0])) ** 2 + (y - (a[1] + t * ab[1])) ** 2 + (z - (a[2] + t * ab[2])) ** 2) <= rad ** 2
        self._apply_mask(m, mat_id, carve)

    def add_cone(self, base_center, r_bottom, r_top, z_span, mat_id=0, carve=False):
        cx, cy, _ = self._norm_to_grid(*base_center)
        sx, sy, sz = self._inner_dims()
        zlo = (z_span[0] * 0.5 + 0.5) * sz + self.pad
        zhi = (z_span[1] * 0.5 + 0.5) * sz + self.pad
        x, y, z = np.ogrid[:self.occ.shape[0], :self.occ.shape[1], :self.occ.shape[2]]
        t = np.clip((z - zlo) / max(zhi - zlo, 1e-6), 0.0, 1.0)
        rx = np.maximum(0.5, ((1.0 - t) * r_bottom + t * r_top) * 0.5 * sx)
        ry = np.maximum(0.5, ((1.0 - t) * r_bottom + t * r_top) * 0.5 * sy)
        m = (((x - cx) / rx) ** 2 + ((y - cy) / ry) ** 2 <= 1.0) & (z >= zlo) & (z <= zhi)
        self._apply_mask(m, mat_id, carve)

    def intersect_mask(self, mask_path):
        mask = cv2.imread(str(mask_path), cv2.IMREAD_GRAYSCALE)
        ys, xs = np.where(mask > 128)
        x0, x1, y0, y1 = int(xs.min()), int(xs.max()), int(ys.min()), int(ys.max())
        sx, _, sz = self._inner_dims()
        crop_m = cv2.resize(mask[y0:y1 + 1, x0:x1 + 1], (sx, sz), interpolation=cv2.INTER_AREA) > 128
        sil_xz = np.flipud(crop_m).T
        sil_3d = np.zeros_like(self.occ)
        sil_3d[self.pad:self.pad + sx, :, self.pad:self.pad + sz] = sil_xz[:, None, :]
        self.occ &= sil_3d

    def mirror_x(self):
        rev = self.occ[::-1, :, :]
        rev_m = self.mat[::-1, :, :]
        take = rev & (~self.occ)
        self.occ |= rev
        self.mat[take] = rev_m[take]

    def to_smooth_surface_mesh(self, blur_sigma=1.15, polish_iters=8):
        v_pad = np.pad(self.occ, 4, mode="constant", constant_values=False)
        m_pad = np.pad(self.mat, 4, mode="constant", constant_values=0)

        # 3D Gaussian density smoothing turns cubic voxels into a smooth continuous surface
        field = fast_gaussian_blur_3d(v_pad.astype(np.float32), sigma=blur_sigma) - 0.5
        field = fix_field_manifold(field)

        c000 = field[:-1, :-1, :-1]; c100 = field[1:, :-1, :-1]
        c010 = field[:-1, 1:, :-1]; c110 = field[1:, 1:, :-1]
        c001 = field[:-1, :-1, 1:]; c101 = field[1:, :-1, 1:]
        c011 = field[:-1, 1:, 1:]; c111 = field[1:, 1:, 1:]
        corners = np.stack([c000, c100, c010, c110, c001, c101, c011, c111], axis=-1)
        inside = corners >= 0
        active = np.any(inside, axis=-1) & (~np.all(inside, axis=-1))

        edge_pairs = [(0, 1), (2, 3), (4, 5), (6, 7), (0, 2), (1, 3), (4, 6), (5, 7), (0, 4), (1, 5), (2, 6), (3, 7)]
        corner_offsets = np.array([[0, 0, 0], [1, 0, 0], [0, 1, 0], [1, 1, 0], [0, 0, 1], [1, 0, 1], [0, 1, 1], [1, 1, 1]], dtype=np.float32)

        ax, ay, az = np.where(active)
        cell_vals = corners[ax, ay, az]
        pos_sum = np.zeros((len(ax), 3), dtype=np.float32)
        cnt = np.zeros((len(ax), 1), dtype=np.float32)
        for a, b in edge_pairs:
            va, vb = cell_vals[:, a], cell_vals[:, b]
            cross = (va >= 0) != (vb >= 0)
            t = np.zeros_like(va)
            denom = va[cross] - vb[cross]
            t[cross] = np.where(np.abs(denom) > 1e-8, va[cross] / denom, 0.5)
            p = corner_offsets[a] + t[:, None] * (corner_offsets[b] - corner_offsets[a])
            pos_sum[cross] += p[cross]
            cnt[cross] += 1.0

        verts = np.stack([ax, ay, az], axis=-1).astype(np.float64) + (pos_sum / np.maximum(cnt, 1.0)).astype(np.float64)
        cell_to_v = np.full(active.shape, -1, dtype=np.int32)
        cell_to_v[ax, ay, az] = np.arange(len(ax), dtype=np.int32)

        tris, tri_mats = [], []

        def emit_quads(v0, v1, v2, v3, flip, mids):
            for i in range(len(v0)):
                q = [v0[i], v3[i], v2[i], v1[i]] if flip[i] else [v0[i], v1[i], v2[i], v3[i]]
                d02 = np.sum((verts[q[0]] - verts[q[2]]) ** 2)
                d13 = np.sum((verts[q[1]] - verts[q[3]]) ** 2)
                if d02 <= d13:
                    tris.append([q[0], q[1], q[2]])
                    tris.append([q[0], q[2], q[3]])
                else:
                    tris.append([q[1], q[2], q[3]])
                    tris.append([q[1], q[3], q[0]])
                tri_mats.append(int(mids[i]))
                tri_mats.append(int(mids[i]))

        mask_x = (field[:-1, 1:-1, 1:-1] >= 0) != (field[1:, 1:-1, 1:-1] >= 0)
        ex, ey, ez = np.where(mask_x); ey += 1; ez += 1
        flip = field[ex, ey, ez] < 0
        mids = np.where(flip, m_pad[ex + 1, ey, ez], m_pad[ex, ey, ez])
        emit_quads(cell_to_v[ex, ey - 1, ez - 1], cell_to_v[ex, ey, ez - 1], cell_to_v[ex, ey, ez], cell_to_v[ex, ey - 1, ez], flip, mids)

        mask_y = (field[1:-1, :-1, 1:-1] >= 0) != (field[1:-1, 1:, 1:-1] >= 0)
        ex, ey, ez = np.where(mask_y); ex += 1; ez += 1
        flip = field[ex, ey, ez] < 0
        mids = np.where(flip, m_pad[ex, ey + 1, ez], m_pad[ex, ey, ez])
        emit_quads(cell_to_v[ex - 1, ey, ez - 1], cell_to_v[ex - 1, ey, ez], cell_to_v[ex, ey, ez], cell_to_v[ex, ey, ez - 1], flip, mids)

        mask_z = (field[1:-1, 1:-1, :-1] >= 0) != (field[1:-1, 1:-1, 1:] >= 0)
        ex, ey, ez = np.where(mask_z); ex += 1; ey += 1
        flip = field[ex, ey, ez] < 0
        mids = np.where(flip, m_pad[ex, ey, ez + 1], m_pad[ex, ey, ez])
        emit_quads(cell_to_v[ex - 1, ey - 1, ez], cell_to_v[ex, ey - 1, ez], cell_to_v[ex, ey, ez], cell_to_v[ex - 1, ey, ez], flip, mids)

        faces = np.array(tris, dtype=np.int32)
        mat_ids = np.array(tri_mats, dtype=np.int32)

        # Light Taubin volume-preserving polish
        if polish_iters > 0 and len(faces) > 0:
            edges = np.vstack([faces[:, [0, 1]], faces[:, [1, 2]], faces[:, [2, 0]]])
            edges_u = np.unique(np.sort(edges, axis=1), axis=0)
            u, w = edges_u[:, 0], edges_u[:, 1]
            deg = np.bincount(np.concatenate([u, w]), minlength=len(verts)).astype(np.float64)
            for _ in range(polish_iters):
                for factor in (0.45, -0.47):
                    nsum = np.zeros_like(verts)
                    np.add.at(nsum, u, verts[w])
                    np.add.at(nsum, w, verts[u])
                    avg = nsum / np.maximum(deg[:, None], 1.0)
                    verts = verts + factor * (avg - verts)

        # Center at origin & normalize height = 2.0 Blender units
        vmin, vmax = verts.min(axis=0), verts.max(axis=0)
        verts -= 0.5 * (vmin + vmax)
        z_span = max(vmax[2] - vmin[2], 1e-6)
        verts *= (2.0 / z_span)

        # Exact pixel-projected UVs mapped onto object's reference image bbox
        vmin2, vmax2 = verts.min(axis=0), verts.max(axis=0)
        u_rel = np.clip((verts[:, 0] - vmin2[0]) / max(vmax2[0] - vmin2[0], 1e-6), 0.0, 1.0)
        v_rel = np.clip((verts[:, 2] - vmin2[2]) / max(vmax2[2] - vmin2[2], 1e-6), 0.0, 1.0)
        bx, by, bw, bh = self.bbox_norm["x"], self.bbox_norm["y"], self.bbox_norm["w"], self.bbox_norm["h"]
        u_uv = bx + u_rel * bw
        v_uv = 1.0 - (by + (1.0 - v_rel) * bh)
        uvs = np.stack([u_uv, v_uv], axis=-1).astype(np.float32)

        return verts.astype(np.float32), faces, uvs, mat_ids

    def save_smooth_surface_npz(self, out_path, blur_sigma=1.15, polish_iters=8):
        verts, faces, uvs, mat_ids = self.to_smooth_surface_mesh(blur_sigma=blur_sigma, polish_iters=polish_iters)
        np.savez_compressed(str(out_path), verts=verts, faces=faces, uvs=uvs, mat_ids=mat_ids)
        print(f"Saved smooth voxel surface: {len(verts)} verts, {len(faces)} tris -> {out_path}")


def main():
    parser = argparse.ArgumentParser(description="Build smooth Surface Nets mesh from image voxels.")
    parser.add_argument("--mask", required=True)
    parser.add_argument("--height", default=None)
    parser.add_argument("--out", required=True)
    parser.add_argument("--res", type=int, default=96)
    parser.add_argument("--depth-scale", type=float, default=0.55)
    parser.add_argument("--mode", choices=["ellipsoid", "revolve", "extrude_bevel"], default="ellipsoid")
    parser.add_argument("--blur-sigma", type=float, default=1.15)
    parser.add_argument("--polish-iters", type=int, default=8)
    args = parser.parse_args()

    vg = VoxelGrid.from_image_relief(
        mask_path=args.mask,
        height_path=args.height,
        res=args.res,
        depth_scale=args.depth_scale,
        mode=args.mode,
    )
    vg.save_smooth_surface_npz(args.out, blur_sigma=args.blur_sigma, polish_iters=args.polish_iters)


if __name__ == "__main__":
    main()
```

### Script 4: `scripts/audit_and_render.py`

```python
#!/usr/bin/env python3
"""
Image3D Blender Auditor & Multi-View Renderer
Runs inside Blender (`blender --background --python audit_and_render.py -- ...`).
1. Executes build_model.py.
2. Audits evaluated meshes for manifoldness, zero n-gons, zero loose verts, and UVs.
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

    return {
        "total_verts": total_verts,
        "total_faces": total_faces,
        "tris": tris,
        "quads": quads,
        "ngons": ngons,
        "is_clean_manifold": (ngons == 0 and non_manifold_edges == 0 and loose_verts == 0 and total_faces > 0),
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
        "is_clean_manifold": audit["is_clean_manifold"],
        "total_faces": audit["total_faces"],
        "tris": audit["tris"],
        "quads": audit["quads"],
        "ngons": audit["ngons"],
        "non_manifold_edges": audit["non_manifold_edges"],
    }, indent=2))


if __name__ == "__main__":
    main()
```

### Script 5: `scripts/compare_render.py`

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
