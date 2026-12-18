# FLUX 3.1 Image: Text to Image

[← Image](README.md) · [All categories](../README.md) · [All templates](../all.md) · [Open in browser](https://wasasquatch.github.io/comfyui_workflow_templates_relay/#t=api_bfl_flux3_1_t2i)

<img src="https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/api_bfl_flux3_1_t2i-1.webp" width="360" alt="FLUX 3.1 Image: Text to Image api_bfl_flux3_1_t2i-1.webp">

> Generate an image from a text prompt with FLUX 3.1 Image, the fast photoreal model from Black Forest Labs: pick the quality mode for typography, fine detail and many references, or fast mode for volume. No input files are required, sixteen aspect ratios are available up to 4K, and one image is output. Prompt expansion and web grounding run before generation. Ideal for editorial and product photography, poster mockups, and rapid visual exploration.

## Get the workflow

- **[Download JSON](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/api_bfl_flux3_1_t2i.json)** — save it, then drag it onto the ComfyUI canvas (or *Workflow → Open*).
- [View on GitHub](https://github.com/Comfy-Org/workflow_templates/blob/main/templates/api_bfl_flux3_1_t2i.json)

## Details

| | |
|---|---|
| Name | `api_bfl_flux3_1_t2i` |
| Category | Foundation › Image |
| Output | image |
| Models | FLUX 3.1 Image |
| Tags | Text to Image, API |
| Type | API |
| Date | 2026-12-03 |
| Author | ComfyUI |
| Min ComfyUI version | 0.47.2 |
| Usage | 1202 |
| Nodes | 2 |

## Inputs & outputs

| Direction | Node | Media | File |
|---|---|---|---|
| output | `SaveImageAdvanced` #2 | image | api_bfl_flux3_1_t2i.png |

## Nodes used

| Node | Count | Pack |
|---|---|---|
| `Flux31ImageNode` | 1 |  |
| `SaveImageAdvanced` | 1 |  |
