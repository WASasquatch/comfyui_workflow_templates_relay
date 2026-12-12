# Seed3D 3.0: Image to Mesh

[← 3D Model](README.md) · [All categories](../README.md) · [All templates](../all.md) · [Open in browser](https://wasasquatch.github.io/comfyui_workflow_templates_relay/#t=3d_seed3d_3_0_image_to_mesh)

<img src="https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/3d_seed3d_3_0_image_to_mesh-1.webp" width="360" alt="Seed3D 3.0: Image to Mesh 3d_seed3d_3_0_image_to_mesh-1.webp"> <img src="https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/3d_seed3d_3_0_image_to_mesh-2.webp" width="360" alt="Seed3D 3.0: Image to Mesh 3d_seed3d_3_0_image_to_mesh-2.webp">

> Turn a photo of an object into an untextured 3D mesh with ByteDance Seed3D 3.0, the base-mesh path for 3D printing and DCC retopology. Geometry detail is a five-tier choice with a target face count, and the mesh can be exported as GLB, or as STL/3MF scaled to a printable size in millimetres.

## Get the workflow

- **[Download JSON](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/3d_seed3d_3_0_image_to_mesh.json)** — save it, then drag it onto the ComfyUI canvas (or *Workflow → Open*).
- [View on GitHub](https://github.com/Comfy-Org/workflow_templates/blob/main/templates/3d_seed3d_3_0_image_to_mesh.json)

## Details

| | |
|---|---|
| Name | `3d_seed3d_3_0_image_to_mesh` |
| Category | Foundation › 3D Model |
| Output | 3d |
| Models | ByteDance, Seed3D |
| Tags | 3D, API, Image to 3D |
| Type | API |
| Date | 2026-12-11 |
| Author | ComfyUI |
| Min ComfyUI version | 0.48.3 |
| Distributions | cloud |
| Usage | 0 |
| Nodes | 4 |

## Inputs & outputs

| Direction | Node | Media | File |
|---|---|---|---|
| input | `LoadImage` #1 | image | 3d_seed3d_3_0_image_to_mesh_input_image.png |
| output | `Save3DAdvanced` #3 | 3d | 3d/seed3d_3_0_mesh.glb |

## Nodes used

| Node | Count | Pack |
|---|---|---|
| `ByteDanceSeed3DImageToMesh` | 1 |  |
| `LoadImage` | 1 | comfy-core |
| `MarkdownNote` | 1 |  |
| `Save3DAdvanced` | 1 |  |

## Notes embedded in the workflow

<details><summary>Note: Input asset & how this runs</summary>

## Input Asset

- [3d_seed3d_3_0_image_to_mesh_input_image.png](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/refs/heads/main/input/3d_seed3d_3_0_image_to_mesh_input_image.png)

## How it runs

- Geometry only: no textures, no PBR maps. This is the 3D-print / base-mesh path.
- Front view required; back / left / right / top / bottom are optional and fix the views the front cannot show.
- `geometry_quality` sets the detail tier and target face count — `xhigh` is the 3D-print sweet spot.
- `file_format`: `glb` for DCC work, or `stl` / `3mf` with a `size_mm` for printing; the mesh is scaled so its longest side matches that size.
- Runs on Comfy Cloud / API nodes only (ByteDance Seed3D 3.0).

## Report Issue

- Workflow issues: [workflow_templates/issues](https://github.com/Comfy-Org/workflow_templates/issues)
- Cannot run / runtime errors: [ComfyUI/issues](https://github.com/comfyanonymous/ComfyUI/issues)

</details>
