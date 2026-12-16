# Hi3D 3.0: Texture Model

[← 3D & Textures](README.md) · [All categories](../README.md) · [All templates](../all.md) · [Open in browser](https://wasasquatch.github.io/comfyui_workflow_templates_relay/#t=api_hi3d_texture_model)

<img src="https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/api_hi3d_texture_model-1.webp" width="360" alt="Hi3D 3.0: Texture Model api_hi3d_texture_model-1.webp"> <img src="https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/api_hi3d_texture_model-2.webp" width="360" alt="Hi3D 3.0: Texture Model api_hi3d_texture_model-2.webp">

> Repaint an existing GLB model from one reference image with Hi3D 3.0. The geometry is kept while the model tier, PBR maps and texture resolution change the surface.

## Get the workflow

- **[Download JSON](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/api_hi3d_texture_model.json)** — save it, then drag it onto the ComfyUI canvas (or *Workflow → Open*).
- [View on GitHub](https://github.com/Comfy-Org/workflow_templates/blob/main/templates/api_hi3d_texture_model.json)

## Details

| | |
|---|---|
| Name | `api_hi3d_texture_model` |
| Category | Foundation › 3D & Textures |
| Output | 3d |
| Models | Hi3D |
| Tags | 3D, 3D Texturing, API |
| Type | API |
| Date | 2026-12-16 |
| Author | ComfyUI |
| Min ComfyUI version | 0.49.2 |
| Usage | 0 |
| Nodes | 5 |

## Inputs & outputs

| Direction | Node | Media | File |
|---|---|---|---|
| input | `Load3D` #2 | 3d | dragon_geometry.glb |
| input | `LoadImage` #3 | image | dragon_reference.png |
| output | `SaveGLB` #5 | 3d | 3d/api_hi3d_texture_model.glb |

## Nodes used

| Node | Count | Pack |
|---|---|---|
| `Hi3DTextureModelNode` | 1 |  |
| `Load3D` | 1 |  |
| `LoadImage` | 1 |  |
| `MarkdownNote` | 1 |  |
| `SaveGLB` | 1 |  |

## Notes embedded in the workflow

<details><summary>MarkdownNote</summary>

# Hi3D 3.0: Texture Model

Repaint an existing GLB model from one reference image. The geometry is kept, only the surface changes, so it re-skins a scan or a clay model without remeshing.

## Input Asset

- [dragon_geometry.glb](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/refs/heads/main/input/dragon_geometry.glb): the geometry to paint
- [dragon_reference.png](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/refs/heads/main/input/dragon_reference.png): colour reference

## Controls

| control | what it does |
|---|---|
| `model` | `Flash` writes a 4096 px texture, `Quality` 8192 px |
| `pbr` | adds a metallic-roughness map on top of the base colour |
| `seed` | re-run toggle only, results are non-deterministic |

- Input must be a GLB file; the node checks the format before upload.
- One reference image is enough: a view that shows the main colours works best.

## Report Issue

Note: Please update ComfyUI first ([guide](https://docs.comfy.org/installation/update_comfyui)) and prepare the input asset.

- Cannot run / runtime errors: [ComfyUI/issues](https://github.com/comfyanonymous/ComfyUI/issues)
- UI / frontend issues: [ComfyUI_frontend/issues](https://github.com/Comfy-Org/ComfyUI_frontend/issues)
- Workflow issues: [workflow_templates/issues](https://github.com/Comfy-Org/workflow_templates/issues)

</details>
