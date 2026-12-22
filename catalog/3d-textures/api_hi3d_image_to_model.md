# Hi3D 3.0: Image to Model

[← 3D & Textures](README.md) · [All categories](../README.md) · [All templates](../all.md) · [Open in browser](https://wasasquatch.github.io/comfyui_workflow_templates_relay/#t=api_hi3d_image_to_model)

<img src="https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/api_hi3d_image_to_model-1.webp" width="360" alt="Hi3D 3.0: Image to Model api_hi3d_image_to_model-1.webp"> <img src="https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/api_hi3d_image_to_model-2.webp" width="360" alt="Hi3D 3.0: Image to Model api_hi3d_image_to_model-2.webp">

> Turn one image of an object into a textured 3D model with Hi3D 3.0. Pick the Flash, Quality or Master tier, choose geometry only or a PBR texture, and save GLB or STL.

## Get the workflow

- **[Download JSON](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/api_hi3d_image_to_model.json)** — save it, then drag it onto the ComfyUI canvas (or *Workflow → Open*).
- [View on GitHub](https://github.com/Comfy-Org/workflow_templates/blob/main/templates/api_hi3d_image_to_model.json)

## Details

| | |
|---|---|
| Name | `api_hi3d_image_to_model` |
| Category | Foundation › 3D & Textures |
| Output | 3d |
| Models | Hi3D |
| Tags | 3D, API, Image to 3D |
| Type | API |
| Date | 2026-12-16 |
| Author | ComfyUI |
| Min ComfyUI version | 0.49.2 |
| Usage | 63 |
| Nodes | 4 |

## Inputs & outputs

| Direction | Node | Media | File |
|---|---|---|---|
| input | `LoadImage` #2 | image | minotaur_guard.png |
| output | `SaveGLB` #4 | 3d | 3d/api_hi3d_image_to_model.glb |

## Nodes used

| Node | Count | Pack |
|---|---|---|
| `Hi3DImageToModelNode` | 1 |  |
| `LoadImage` | 1 |  |
| `MarkdownNote` | 1 |  |
| `SaveGLB` | 1 |  |

## Notes embedded in the workflow

<details><summary>MarkdownNote</summary>

# Hi3D 3.0: Image to Model

Turn one picture of an object into a 3D mesh. The node returns a single file: GLB with its texture and PBR maps, or STL for printing.

## Input Asset

- [minotaur_guard.png](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/refs/heads/main/input/minotaur_guard.png)

## Tiers

| tier | face_count | good for |
|---|---|---|
| `Flash` | automatic | quick previews, fastest |
| `Quality` | 100000-2000000 | finished assets |
| `Master` | 100000-5000000 | close-up detail, printing |

## Other controls

- `texture`: `geometry only` skips texturing (GLB or STL), `texture` adds the colour map, `texture + PBR` adds a metallic-roughness map.
- `remove_background`: on cuts the subject out; off rebuilds the whole scene, background included.
- `format`: `GLB` keeps the texture, `STL` has no texture and is meant for slicers.
- `seed`: only decides whether the node re-runs; results are non-deterministic.

## Report Issue

Note: Please update ComfyUI first ([guide](https://docs.comfy.org/installation/update_comfyui)) and prepare the input asset.

- Cannot run / runtime errors: [ComfyUI/issues](https://github.com/comfyanonymous/ComfyUI/issues)
- UI / frontend issues: [ComfyUI_frontend/issues](https://github.com/Comfy-Org/ComfyUI_frontend/issues)
- Workflow issues: [workflow_templates/issues](https://github.com/Comfy-Org/workflow_templates/issues)

</details>
