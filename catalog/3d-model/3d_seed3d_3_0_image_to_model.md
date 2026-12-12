# Seed3D 3.0: Image to 3D

[← 3D Model](README.md) · [All categories](../README.md) · [All templates](../all.md) · [Open in browser](https://wasasquatch.github.io/comfyui_workflow_templates_relay/#t=3d_seed3d_3_0_image_to_model)

<img src="https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/3d_seed3d_3_0_image_to_model-1.webp" width="360" alt="Seed3D 3.0: Image to 3D 3d_seed3d_3_0_image_to_model-1.webp"> <img src="https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/3d_seed3d_3_0_image_to_model-2.webp" width="360" alt="Seed3D 3.0: Image to 3D 3d_seed3d_3_0_image_to_model-2.webp">

> Turn a photo of an object into a textured 3D model with ByteDance Seed3D 3.0. The front view is required and a back view fixes the side the front cannot show. Geometry detail is a five-tier choice with a target face count, textures come out at 4K or 8K, and the node also returns the base colour, metallic and roughness maps.

## Get the workflow

- **[Download JSON](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/3d_seed3d_3_0_image_to_model.json)** — save it, then drag it onto the ComfyUI canvas (or *Workflow → Open*).
- [View on GitHub](https://github.com/Comfy-Org/workflow_templates/blob/main/templates/3d_seed3d_3_0_image_to_model.json)

## Details

| | |
|---|---|
| Name | `3d_seed3d_3_0_image_to_model` |
| Category | Foundation › 3D Model |
| Output | 3d |
| Models | ByteDance, Seed3D |
| Tags | 3D, API, Image to 3D |
| Type | API |
| Date | 2026-12-11 |
| Author | ComfyUI |
| Min ComfyUI version | 0.49.0 |
| Distributions | cloud |
| Usage | 0 |
| Nodes | 7 |

## Inputs & outputs

| Direction | Node | Media | File |
|---|---|---|---|
| input | `LoadImage` #1 | image | 3d_seed3d_3_0_image_to_model_input_image.png |
| output | `Save3DAdvanced` #3 | 3d | 3d/seed3d_3_0.glb |
| output | `SaveImageAdvanced` #6 | image | 3d/seed3d_3_0_base_color.png |
| output | `SaveImageAdvanced` #7 | image | 3d/seed3d_3_0_metallic.png |
| output | `SaveImageAdvanced` #8 | image | 3d/roughness.png |

## Nodes used

| Node | Count | Pack |
|---|---|---|
| `SaveImageAdvanced` | 3 |  |
| `ByteDanceSeed3DImageToModel` | 1 |  |
| `LoadImage` | 1 | comfy-core |
| `MarkdownNote` | 1 |  |
| `Save3DAdvanced` | 1 |  |

## Notes embedded in the workflow

<details><summary>Note: Input asset & how this runs</summary>

## Input Asset

- [3d_seed3d_3_0_image_to_model_input_image.png](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/refs/heads/main/input/3d_seed3d_3_0_image_to_model_input_image.png)

## How it runs

- Front view is required; adding a back view fixes the side the front cannot show (left / right / top / bottom are optional too).
- `geometry_quality` sets the detail tier and the target face count. Fine surface relief starts at `high`; `low` and `medium` are for quick drafts.
- `texture_resolution` 4k is the default; 8k doubles the texture tokens.
- The node also returns the base colour, metallic and roughness maps, so you can inspect the PBR output.
- Runs on Comfy Cloud / API nodes only (ByteDance Seed3D 3.0).

## Report Issue

- Workflow issues: [workflow_templates/issues](https://github.com/Comfy-Org/workflow_templates/issues)
- Cannot run / runtime errors: [ComfyUI/issues](https://github.com/comfyanonymous/ComfyUI/issues)

</details>
