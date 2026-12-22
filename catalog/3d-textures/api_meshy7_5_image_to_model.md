# Meshy 7.5: Image to Model

[← 3D & Textures](README.md) · [All categories](../README.md) · [All templates](../all.md) · [Open in browser](https://wasasquatch.github.io/comfyui_workflow_templates_relay/#t=api_meshy7_5_image_to_model)

<img src="https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/api_meshy7_5_image_to_model-1.webp" width="360" alt="Meshy 7.5: Image to Model api_meshy7_5_image_to_model-1.webp"> <img src="https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/api_meshy7_5_image_to_model-2.webp" width="360" alt="Meshy 7.5: Image to Model api_meshy7_5_image_to_model-2.webp">

> Turn one photo, render or concept sketch into a textured 3D model with Meshy 7.5. The mesh follows the silhouette and proportions of the image, texturing is optional and can run at 2k, 4k or 8k, and ultra mode rebuilds fine surface detail as real geometry instead of faking it in the texture.

## Get the workflow

- **[Download JSON](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/api_meshy7_5_image_to_model.json)** — save it, then drag it onto the ComfyUI canvas (or *Workflow → Open*).
- [View on GitHub](https://github.com/Comfy-Org/workflow_templates/blob/main/templates/api_meshy7_5_image_to_model.json)

## Details

| | |
|---|---|
| Name | `api_meshy7_5_image_to_model` |
| Category | Foundation › 3D & Textures |
| Output | 3d |
| Models | Meshy |
| Tags | 3D, API, Image to 3D |
| Type | API |
| Date | 2026-12-13 |
| Author | ComfyUI |
| Min ComfyUI version | 0.47.5 |
| Usage | 51 |
| Nodes | 8 |

## Inputs & outputs

| Direction | Node | Media | File |
|---|---|---|---|
| input | `LoadImage` #8 | image | salvage_diver.png |
| output | `Save3DAdvanced` #17 | 3d | 3d/api_meshy7_5_image_to_model.glb |

## Nodes used

| Node | Count | Pack |
|---|---|---|
| `LoadImage` | 1 | comfy-core |
| `MarkdownNote` | 1 |  |
| `MeshyAnimateModelNode` | 1 | comfy-core |
| `MeshyImageToModelNode` | 1 | comfy-core |
| `MeshyRefineNode` | 1 | comfy-core |
| `MeshyRigModelNode` | 1 | comfy-core |
| `MeshyTextureNode` | 1 | comfy-core |
| `Save3DAdvanced` | 1 |  |

## Notes embedded in the workflow

<details><summary>Note: Input Image</summary>

**Input Assets**
- [salvage_diver.png](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/refs/heads/main/input/salvage_diver.png)

## Report Issue

Note: Please update ComfyUI first ([guide](https://docs.comfy.org/installation/update_comfyui)) and prepare required models. Desktop/Cloud updates follow stable releases, so some nightly-supported models may not be available yet.

- Cannot run / runtime errors: [ComfyUI/issues](https://github.com/comfyanonymous/ComfyUI/issues)
- UI / frontend issues: [ComfyUI_frontend/issues](https://github.com/Comfy-Org/ComfyUI_frontend/issues)
- Workflow issues: [workflow_templates/issues](https://github.com/Comfy-Org/workflow_templates/issues)

</details>
