# Hi3D 3.0: Texture Model (Multi-View)

[← 3D & Textures](README.md) · [All categories](../README.md) · [All templates](../all.md) · [Open in browser](https://wasasquatch.github.io/comfyui_workflow_templates_relay/#t=api_hi3d_texture_model_multiview)

<img src="https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/api_hi3d_texture_model_multiview-1.webp" width="360" alt="Hi3D 3.0: Texture Model (Multi-View) api_hi3d_texture_model_multiview-1.webp"> <img src="https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/api_hi3d_texture_model_multiview-2.webp" width="360" alt="Hi3D 3.0: Texture Model (Multi-View) api_hi3d_texture_model_multiview-2.webp">

> Repaint an existing GLB model from a front view plus optional back, left and right views with Hi3D 3.0. Geometry stays as it is and a metallic-roughness map can be added.

## Get the workflow

- **[Download JSON](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/api_hi3d_texture_model_multiview.json)** — save it, then drag it onto the ComfyUI canvas (or *Workflow → Open*).
- [View on GitHub](https://github.com/Comfy-Org/workflow_templates/blob/main/templates/api_hi3d_texture_model_multiview.json)

## Details

| | |
|---|---|
| Name | `api_hi3d_texture_model_multiview` |
| Category | Foundation › 3D & Textures |
| Output | 3d |
| Models | Hi3D |
| Tags | 3D, 3D Texturing, API |
| Type | API |
| Date | 2026-12-16 |
| Author | ComfyUI |
| Min ComfyUI version | 0.49.2 |
| Usage | 0 |
| Nodes | 8 |

## Inputs & outputs

| Direction | Node | Media | File |
|---|---|---|---|
| input | `Load3D` #2 | 3d | miner_geometry.glb |
| input | `LoadImage` #3 | image | miner_reference_front.png |
| input | `LoadImage` #4 | image | miner_reference_back.png |
| input | `LoadImage` #5 | image | miner_reference_left.png |
| input | `LoadImage` #6 | image | miner_reference_right.png |
| output | `SaveGLB` #8 | 3d | 3d/api_hi3d_texture_model_multiview.glb |

## Nodes used

| Node | Count | Pack |
|---|---|---|
| `LoadImage` | 4 |  |
| `Hi3DTextureModelMultiViewNode` | 1 |  |
| `Load3D` | 1 |  |
| `MarkdownNote` | 1 |  |
| `SaveGLB` | 1 |  |

## Notes embedded in the workflow

<details><summary>MarkdownNote</summary>

# Hi3D 3.0: Texture Model (Multi-View)

Repaint an existing GLB model from a front view plus optional back, left and right views. The geometry is kept; the views only guide the texture.

## Input Asset

- [miner_geometry.glb](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/refs/heads/main/input/miner_geometry.glb): the geometry to paint
- [miner_reference_front.png](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/refs/heads/main/input/miner_reference_front.png) and the left / right / back views beside it: colour reference

## Views

`front` is required. `back`, `left` and `right` are optional: wire any combination or delete the loaders you do not need.

## Controls

- `pbr`: adds a metallic-roughness map on top of the base colour.
- `seed`: only decides whether the node re-runs; results are non-deterministic.
- Input must be a GLB file; the node checks the format before upload.

## Report Issue

Note: Please update ComfyUI first ([guide](https://docs.comfy.org/installation/update_comfyui)) and prepare the input asset.

- Cannot run / runtime errors: [ComfyUI/issues](https://github.com/comfyanonymous/ComfyUI/issues)
- UI / frontend issues: [ComfyUI_frontend/issues](https://github.com/Comfy-Org/ComfyUI_frontend/issues)
- Workflow issues: [workflow_templates/issues](https://github.com/Comfy-Org/workflow_templates/issues)

</details>
