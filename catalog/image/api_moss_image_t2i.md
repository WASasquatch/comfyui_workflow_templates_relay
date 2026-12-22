# MOSS Image: Text to Image (API)

[← Image](README.md) · [All categories](../README.md) · [All templates](../all.md) · [Open in browser](https://wasasquatch.github.io/comfyui_workflow_templates_relay/#t=api_moss_image_t2i)

<img src="https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/api_moss_image_t2i-1.webp" width="360" alt="MOSS Image: Text to Image (API) api_moss_image_t2i-1.webp">

> Create a fashion portrait with directional light and a bold color contrast.

## Get the workflow

- **[Download JSON](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/api_moss_image_t2i.json)** — save it, then drag it onto the ComfyUI canvas (or *Workflow → Open*).
- [View on GitHub](https://github.com/Comfy-Org/workflow_templates/blob/main/templates/api_moss_image_t2i.json)

## Details

| | |
|---|---|
| Name | `api_moss_image_t2i` |
| Category | Foundation › Image |
| Output | image |
| Models | MOSS Image |
| Tags | API, Text to Image |
| Type | API |
| Date | 2026-12-21 |
| Author | ComfyUI |
| Min ComfyUI version | 0.49.4 |
| Usage | 0 |
| Nodes | 3 |

## Inputs & outputs

| Direction | Node | Media | File |
|---|---|---|---|
| output | `SaveImage` #3 | image | api_moss_image_t2i.png |

## Nodes used

| Node | Count | Pack |
|---|---|---|
| `MarkdownNote` | 1 |  |
| `MossImageNode` | 1 |  |
| `SaveImage` | 1 |  |

## Notes embedded in the workflow

<details><summary>MOSS Image</summary>

## About this workflow

Generate a fashion portrait from a text prompt. Change the subject, lighting and camera angle to try another scene.

Use **SFT** for lettering or switch to **Base** for a different look. Enable **prompt_enhance** to expand short prompts. This costs extra and can change results even with a fixed seed.

This partner node uses Comfy credits.

## Report Issue

[Report a template issue](https://github.com/Comfy-Org/workflow_templates/issues/new/choose)

</details>
