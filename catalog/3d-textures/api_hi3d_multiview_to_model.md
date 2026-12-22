# Hi3D 3.0: Multi-View to Model

[← 3D & Textures](README.md) · [All categories](../README.md) · [All templates](../all.md) · [Open in browser](https://wasasquatch.github.io/comfyui_workflow_templates_relay/#t=api_hi3d_multiview_to_model)

<img src="https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/api_hi3d_multiview_to_model-1.webp" width="360" alt="Hi3D 3.0: Multi-View to Model api_hi3d_multiview_to_model-1.webp"> <img src="https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/api_hi3d_multiview_to_model-2.webp" width="360" alt="Hi3D 3.0: Multi-View to Model api_hi3d_multiview_to_model-2.webp">

> Reconstruct a 3D model from a front view plus optional back, left and right views with Hi3D 3.0. Quality and Master tiers set the face count; extra angles fill hidden surfaces.

## Get the workflow

- **[Download JSON](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/api_hi3d_multiview_to_model.json)** — save it, then drag it onto the ComfyUI canvas (or *Workflow → Open*).
- [View on GitHub](https://github.com/Comfy-Org/workflow_templates/blob/main/templates/api_hi3d_multiview_to_model.json)

## Details

| | |
|---|---|
| Name | `api_hi3d_multiview_to_model` |
| Category | Foundation › 3D & Textures |
| Output | 3d |
| Models | Hi3D |
| Tags | 3D, API, Image to 3D |
| Type | API |
| Date | 2026-12-16 |
| Author | ComfyUI |
| Min ComfyUI version | 0.49.2 |
| Usage | 21 |
| Nodes | 7 |

## Inputs & outputs

| Direction | Node | Media | File |
|---|---|---|---|
| input | `LoadImage` #2 | image | robot_multiview_front.png |
| input | `LoadImage` #3 | image | robot_multiview_back.png |
| input | `LoadImage` #4 | image | robot_multiview_left.png |
| input | `LoadImage` #5 | image | robot_multiview_right.png |
| output | `SaveGLB` #7 | 3d | 3d/api_hi3d_multiview_to_model.glb |

## Nodes used

| Node | Count | Pack |
|---|---|---|
| `LoadImage` | 4 |  |
| `Hi3DMultiViewToModelNode` | 1 |  |
| `MarkdownNote` | 1 |  |
| `SaveGLB` | 1 |  |

## Notes embedded in the workflow

<details><summary>MarkdownNote</summary>

# Hi3D 3.0: Multi-View to Model

Build a 3D mesh from a front view plus optional back, left and right views. Extra angles fill in the surfaces one picture cannot see.

## Input Asset

- [robot_multiview_front.png](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/refs/heads/main/input/robot_multiview_front.png)
- [robot_multiview_left.png](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/refs/heads/main/input/robot_multiview_left.png)
- [robot_multiview_right.png](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/refs/heads/main/input/robot_multiview_right.png)
- [robot_multiview_back.png](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/refs/heads/main/input/robot_multiview_back.png)

## Views

`front` is the only required view. `back`, `left` and `right` are optional: wire any combination or delete the loaders you do not need.

## Controls

- `model`: `Quality` (face_count up to 2000000) or `Master` (up to 5000000).
- `texture`: `geometry only`, `texture`, or `texture + PBR` (adds a metallic-roughness map).
- `remove_background`: on cuts the subject out; off rebuilds the whole scene.
- `format`: `GLB` keeps the texture, `STL` has no texture and is meant for slicers.
- `seed`: only decides whether the node re-runs; results are non-deterministic.

## Report Issue

Note: Please update ComfyUI first ([guide](https://docs.comfy.org/installation/update_comfyui)) and prepare the input asset.

- Cannot run / runtime errors: [ComfyUI/issues](https://github.com/comfyanonymous/ComfyUI/issues)
- UI / frontend issues: [ComfyUI_frontend/issues](https://github.com/Comfy-Org/ComfyUI_frontend/issues)
- Workflow issues: [workflow_templates/issues](https://github.com/Comfy-Org/workflow_templates/issues)

</details>
