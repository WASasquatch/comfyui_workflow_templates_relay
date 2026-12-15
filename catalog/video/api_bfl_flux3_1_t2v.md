# FLUX 3.1 Video: Text to Video

[← Video](README.md) · [All categories](../README.md) · [All templates](../all.md) · [Open in browser](https://wasasquatch.github.io/comfyui_workflow_templates_relay/#t=api_bfl_flux3_1_t2v)

<img src="https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/api_bfl_flux3_1_t2v-1.webp" width="360" alt="FLUX 3.1 Video: Text to Video api_bfl_flux3_1_t2v-1.webp">

> Generate a clip with synchronized audio from a text prompt with FLUX 3.1 Video. The prompt is expanded into one continuous shot with motion, physics and sound: 'quality' mode gives the best result, 'fast' returns sooner and costs less per second. Choose an aspect ratio from 9:21 to 21:9, 5 to 20 seconds, and 720p to 2160p. No input files are needed, which makes it the quickest way to test an idea, a look or a sound design.

## Get the workflow

- **[Download JSON](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/api_bfl_flux3_1_t2v.json)** — save it, then drag it onto the ComfyUI canvas (or *Workflow → Open*).
- [View on GitHub](https://github.com/Comfy-Org/workflow_templates/blob/main/templates/api_bfl_flux3_1_t2v.json)

## Details

| | |
|---|---|
| Name | `api_bfl_flux3_1_t2v` |
| Category | Foundation › Video |
| Output | video |
| Models | FLUX 3.1 Video |
| Tags | API, Text to Video |
| Type | API |
| Date | 2026-12-10 |
| Author | ComfyUI |
| Min ComfyUI version | 0.48.2 |
| Usage | 148 |
| Nodes | 2 |

## Inputs & outputs

| Direction | Node | Media | File |
|---|---|---|---|
| output | `SaveVideo` #2 | video | api_bfl_flux3_1_t2v.mp4 |

## Nodes used

| Node | Count | Pack |
|---|---|---|
| `Flux31TextToVideoNode` | 1 |  |
| `SaveVideo` | 1 |  |
