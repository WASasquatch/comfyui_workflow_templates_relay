# Rodin 3D: Smart Low-Poly

[← 3D & Textures](README.md) · [All categories](../README.md) · [All templates](../all.md) · [Open in browser](https://wasasquatch.github.io/comfyui_workflow_templates_relay/#t=api_rodin3d_polygen)

<img src="https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/api_rodin3d_polygen-1.webp" width="360" alt="Rodin 3D: Smart Low-Poly api_rodin3d_polygen-1.webp">

> Rebuild any object as a clean low-poly mesh with fresh PBR textures: one to five photos go in and a GLB with a set triangle budget comes out, ready for real-time scenes.

## Get the workflow

- **[Download JSON](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/api_rodin3d_polygen.json)** — save it, then drag it onto the ComfyUI canvas (or *Workflow → Open*).
- [View on GitHub](https://github.com/Comfy-Org/workflow_templates/blob/main/templates/api_rodin3d_polygen.json)

## Details

| | |
|---|---|
| Name | `api_rodin3d_polygen` |
| Category | Foundation › 3D & Textures |
| Output | 3d |
| Models | Rodin |
| Tags | 3D, API, Image to 3D |
| Type | API |
| Date | 2026-12-21 |
| Author | ComfyUI |
| Min ComfyUI version | 0.49.3 |
| Usage | 0 |
| Nodes | 4 |

## Inputs & outputs

| Direction | Node | Media | File |
|---|---|---|---|
| input | `LoadImage` #1 | image | rangefinder.png |
| output | `SaveGLB` #3 | 3d | 3d/api_rodin3d_polygen.glb |

## Nodes used

| Node | Count | Pack |
|---|---|---|
| `LoadImage` | 1 |  |
| `MarkdownNote` | 1 |  |
| `Rodin3D_PolyGen` | 1 |  |
| `SaveGLB` | 1 |  |

## Notes embedded in the workflow

<details><summary>MarkdownNote</summary>

# Rodin 3D Smart Low-Poly

## Input Asset

- [rangefinder.png](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/refs/heads/main/input/rangefinder.png)

## About this workflow

Rebuilds a detailed object as a clean low-poly mesh with fresh textures. This example uses a vintage camera and targets 2,000 triangles. Switch to wireframe view in a 3D editor to inspect the mesh.

## How to Use

1. Load 1-5 photos of the same object; more views keep the silhouette closer to the original.
2. Set `face_count` for the triangle budget and `mesh_mode` for the topology style.
3. Switch `source` to `text`, `Rodin task` or `3D model` to build the low-poly from a prompt or an existing asset.

</details>
