# Muse Image 2.0: Image Edit

[← Image](README.md) · [All categories](../README.md) · [All templates](../all.md) · [Open in browser](https://wasasquatch.github.io/comfyui_workflow_templates_relay/#t=api_meta_muse_image_2_edit)

<img src="https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/api_meta_muse_image_2_edit-1.webp" width="360" alt="Muse Image 2.0: Image Edit api_meta_muse_image_2_edit-1.webp"> <img src="https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/api_meta_muse_image_2_edit-2.webp" width="360" alt="Muse Image 2.0: Image Edit api_meta_muse_image_2_edit-2.webp">

> Turn a studio portrait into layered paper art while keeping the same expression.

## Get the workflow

- **[Download JSON](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/api_meta_muse_image_2_edit.json)** — save it, then drag it onto the ComfyUI canvas (or *Workflow → Open*).
- [View on GitHub](https://github.com/Comfy-Org/workflow_templates/blob/main/templates/api_meta_muse_image_2_edit.json)

## Details

| | |
|---|---|
| Name | `api_meta_muse_image_2_edit` |
| Category | Foundation › Image |
| Output | image |
| Models | Muse Image 2.0 |
| Tags | API, Image Edit |
| Type | API |
| Date | 2026-12-21 |
| Author | ComfyUI |
| Min ComfyUI version | 0.49.4 |
| Usage | 0 |
| Nodes | 4 |

## Inputs & outputs

| Direction | Node | Media | File |
|---|---|---|---|
| input | `LoadImage` #1 | image | saffron_studio_portrait.png |
| output | `SaveImage` #3 | image | api_meta_muse_image_2_edit.png |

## Nodes used

| Node | Count | Pack |
|---|---|---|
| `LoadImage` | 1 |  |
| `MarkdownNote` | 1 |  |
| `MetaMuseImageEditApi` | 1 |  |
| `SaveImage` | 1 |  |

## Notes embedded in the workflow

<details><summary>Muse Image 2.0</summary>

## Input Asset

[saffron_studio_portrait.png](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/refs/heads/main/input/saffron_studio_portrait.png)

## About this workflow

Use @Image1 for the first input. Describe what must stay fixed before changing the season or lighting. Add up to 10 images and refer to them in connection order.

Sign in to ComfyUI to run this paid API node. The seed triggers a new request and does not reproduce a previous result.

## Report Issue

[Report a template issue](https://github.com/Comfy-Org/workflow_templates/issues/new/choose)

</details>
