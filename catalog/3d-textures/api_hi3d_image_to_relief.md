# Hi3D 3.0: Image to Relief

[← 3D & Textures](README.md) · [All categories](../README.md) · [All templates](../all.md) · [Open in browser](https://wasasquatch.github.io/comfyui_workflow_templates_relay/#t=api_hi3d_image_to_relief)

<img src="https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/api_hi3d_image_to_relief-1.webp" width="360" alt="Hi3D 3.0: Image to Relief api_hi3d_image_to_relief-1.webp">

> Turn one photo into a printable relief mesh with Hi3D 3.0. Width and height are set in millimetres, with emboss or engrave style and an optional base plate, saved as GLB or STL.

## Get the workflow

- **[Download JSON](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/api_hi3d_image_to_relief.json)** — save it, then drag it onto the ComfyUI canvas (or *Workflow → Open*).
- [View on GitHub](https://github.com/Comfy-Org/workflow_templates/blob/main/templates/api_hi3d_image_to_relief.json)

## Details

| | |
|---|---|
| Name | `api_hi3d_image_to_relief` |
| Category | Foundation › 3D & Textures |
| Output | 3d |
| Models | Hi3D |
| Tags | 3D, API, Image to 3D |
| Type | API |
| Date | 2026-12-16 |
| Author | ComfyUI |
| Min ComfyUI version | 0.49.2 |
| Usage | 0 |
| Nodes | 4 |

## Inputs & outputs

| Direction | Node | Media | File |
|---|---|---|---|
| input | `LoadImage` #2 | image | kid_inventor.png |
| output | `SaveGLB` #4 | 3d | 3d/api_hi3d_image_to_relief.glb |

## Nodes used

| Node | Count | Pack |
|---|---|---|
| `Hi3DImageToReliefNode` | 1 |  |
| `LoadImage` | 1 |  |
| `MarkdownNote` | 1 |  |
| `SaveGLB` | 1 |  |

## Notes embedded in the workflow

<details><summary>MarkdownNote</summary>

# Hi3D 3.0: Image to Relief

Turn a picture into a printable relief mesh. Sizes are in millimetres, so the result can go straight to a slicer.

## Input Asset

- [kid_inventor.png](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/refs/heads/main/input/kid_inventor.png)

## Controls

| control | what it does |
|---|---|
| `model` | `pro` (default) or `base` |
| `width_mm` | width of the whole image, transparent margins included (20-600) |
| `height_mm` | relief height in mm (0.1-50) |
| `style` | `emboss` raises the subject, `engrave` cuts it in |
| `background` | `remove` cuts to the subject outline (`strength`), `keep` builds a base plate (`base_shape`, `base_thickness_mm`) |
| `format` | `GLB` or `STL` (STL has no colour) |
| `seed` | re-run toggle only, results are non-deterministic |

## Report Issue

Note: Please update ComfyUI first ([guide](https://docs.comfy.org/installation/update_comfyui)) and prepare the input asset.

- Cannot run / runtime errors: [ComfyUI/issues](https://github.com/comfyanonymous/ComfyUI/issues)
- UI / frontend issues: [ComfyUI_frontend/issues](https://github.com/Comfy-Org/ComfyUI_frontend/issues)
- Workflow issues: [workflow_templates/issues](https://github.com/Comfy-Org/workflow_templates/issues)

</details>
