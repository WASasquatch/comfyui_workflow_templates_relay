# Hi3D 3.0: Multicolor Model

[← 3D & Textures](README.md) · [All categories](../README.md) · [All templates](../all.md) · [Open in browser](https://wasasquatch.github.io/comfyui_workflow_templates_relay/#t=api_hi3d_multicolor_model)

<img src="https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/api_hi3d_multicolor_model-1.webp" width="360" alt="Hi3D 3.0: Multicolor Model api_hi3d_multicolor_model-1.webp"> <img src="https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/api_hi3d_multicolor_model-2.webp" width="360" alt="Hi3D 3.0: Multicolor Model api_hi3d_multicolor_model-2.webp">

> Reduce a textured 3D model to a few flat colours with Hi3D 3.0 for multi-material printing, outputting GLB or 3MF with one mesh per colour region.

## Get the workflow

- **[Download JSON](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/api_hi3d_multicolor_model.json)** — save it, then drag it onto the ComfyUI canvas (or *Workflow → Open*).
- [View on GitHub](https://github.com/Comfy-Org/workflow_templates/blob/main/templates/api_hi3d_multicolor_model.json)

## Details

| | |
|---|---|
| Name | `api_hi3d_multicolor_model` |
| Category | Foundation › 3D & Textures |
| Output | 3d |
| Models | Hi3D |
| Tags | 3D, API |
| Type | API |
| Date | 2026-12-16 |
| Author | ComfyUI |
| Min ComfyUI version | 0.49.2 |
| Usage | 0 |
| Nodes | 4 |

## Inputs & outputs

| Direction | Node | Media | File |
|---|---|---|---|
| input | `Load3D` #2 | 3d | toy_rocket.glb |
| output | `SaveGLB` #4 | 3d | 3d/api_hi3d_multicolor_model.glb |

## Nodes used

| Node | Count | Pack |
|---|---|---|
| `Hi3DMulticolorModelNode` | 1 |  |
| `Load3D` | 1 |  |
| `MarkdownNote` | 1 |  |
| `SaveGLB` | 1 |  |

## Notes embedded in the workflow

<details><summary>MarkdownNote</summary>

# Hi3D 3.0: Multicolor Model

Reduce a textured model to a few flat colours for multi-material 3D printing. Each colour region comes back as its own mesh so a slicer can assign a filament to it.

## Input Asset

- [toy_rocket.glb](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/refs/heads/main/input/toy_rocket.glb)

## Controls

| control | what it does |
|---|---|
| `colors` | number of flat colours to keep, 0-8; `0` uses as many as the model needs |
| `format` | `GLB` (previews in ComfyUI) or `3MF` (opens in slicers, no preview) |
| `seed` | re-run toggle only, results are non-deterministic |

- Input must be a textured GLB file.

## Report Issue

Note: Please update ComfyUI first ([guide](https://docs.comfy.org/installation/update_comfyui)) and prepare the input asset.

- Cannot run / runtime errors: [ComfyUI/issues](https://github.com/comfyanonymous/ComfyUI/issues)
- UI / frontend issues: [ComfyUI_frontend/issues](https://github.com/Comfy-Org/ComfyUI_frontend/issues)
- Workflow issues: [workflow_templates/issues](https://github.com/Comfy-Org/workflow_templates/issues)

</details>
