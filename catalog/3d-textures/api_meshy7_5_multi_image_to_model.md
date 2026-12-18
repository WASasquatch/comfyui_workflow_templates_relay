# Meshy 7.5: Multi-Image to Model

[← 3D & Textures](README.md) · [All categories](../README.md) · [All templates](../all.md) · [Open in browser](https://wasasquatch.github.io/comfyui_workflow_templates_relay/#t=api_meshy7_5_multi_image_to_model)

<img src="https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/api_meshy7_5_multi_image_to_model-1.webp" width="360" alt="Meshy 7.5: Multi-Image to Model api_meshy7_5_multi_image_to_model-1.webp"> <img src="https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/api_meshy7_5_multi_image_to_model-2.webp" width="360" alt="Meshy 7.5: Multi-Image to Model api_meshy7_5_multi_image_to_model-2.webp">

> Give Meshy 7.5 two to four views of the same subject and it fuses them into one textured mesh, which reads the back and the sides the single-image path has to guess. Ultra mode runs the refinement pass at 2k or 4k, and 4k is only available on Meshy 7.5 and latest.

## Get the workflow

- **[Download JSON](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/api_meshy7_5_multi_image_to_model.json)** — save it, then drag it onto the ComfyUI canvas (or *Workflow → Open*).
- [View on GitHub](https://github.com/Comfy-Org/workflow_templates/blob/main/templates/api_meshy7_5_multi_image_to_model.json)

## Details

| | |
|---|---|
| Name | `api_meshy7_5_multi_image_to_model` |
| Category | Foundation › 3D & Textures |
| Output | 3d |
| Models | Meshy |
| Tags | 3D, API, Image to 3D |
| Type | API |
| Date | 2026-12-13 |
| Author | ComfyUI |
| Min ComfyUI version | 0.47.5 |
| Usage | 23 |
| Nodes | 10 |

## Inputs & outputs

| Direction | Node | Media | File |
|---|---|---|---|
| input | `LoadImage` #8 | image | api_meshy7_5_mi2m_crab_front.png |
| input | `LoadImage` #18 | image | api_meshy7_5_mi2m_crab_side.png |
| input | `LoadImage` #19 | image | api_meshy7_5_mi2m_crab_back.png |
| output | `Save3DAdvanced` #17 | 3d | 3d/api_meshy7_5_multi_image_to_model.glb |

## Nodes used

| Node | Count | Pack |
|---|---|---|
| `LoadImage` | 3 | comfy-core |
| `MarkdownNote` | 1 |  |
| `MeshyAnimateModelNode` | 1 | comfy-core |
| `MeshyMultiImageToModelNode` | 1 |  |
| `MeshyRefineNode` | 1 | comfy-core |
| `MeshyRigModelNode` | 1 | comfy-core |
| `MeshyTextureNode` | 1 | comfy-core |
| `Save3DAdvanced` | 1 |  |

## Notes embedded in the workflow

<details><summary>Note: Input Image</summary>

**Input Assets**
- [api_meshy7_5_mi2m_crab_front.png](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/refs/heads/main/input/api_meshy7_5_mi2m_crab_front.png)
- [api_meshy7_5_mi2m_crab_side.png](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/refs/heads/main/input/api_meshy7_5_mi2m_crab_side.png)
- [api_meshy7_5_mi2m_crab_back.png](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/refs/heads/main/input/api_meshy7_5_mi2m_crab_back.png)

## Report Issue

Note: Please update ComfyUI first ([guide](https://docs.comfy.org/installation/update_comfyui)) and prepare required models. Desktop/Cloud updates follow stable releases, so some nightly-supported models may not be available yet.

- Cannot run / runtime errors: [ComfyUI/issues](https://github.com/comfyanonymous/ComfyUI/issues)
- UI / frontend issues: [ComfyUI_frontend/issues](https://github.com/Comfy-Org/ComfyUI_frontend/issues)
- Workflow issues: [workflow_templates/issues](https://github.com/Comfy-Org/workflow_templates/issues)

</details>
