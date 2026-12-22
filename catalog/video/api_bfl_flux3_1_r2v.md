# FLUX 3.1 Video: Reference to Video

[← Video](README.md) · [All categories](../README.md) · [All templates](../all.md) · [Open in browser](https://wasasquatch.github.io/comfyui_workflow_templates_relay/#t=api_bfl_flux3_1_r2v)

<img src="https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/api_bfl_flux3_1_r2v-1.webp" width="360" alt="FLUX 3.1 Video: Reference to Video api_bfl_flux3_1_r2v-1.webp">

> Direct a clip from references with FLUX 3.1 Video: images carry subjects and settings, a clip lends its motion or is edited in place, and audio becomes the score or the voice. Address each one in the prompt as @Image1, @Video1 or @Audio1; up to eight references can be mixed in one run. 'quality' mode handles references best, and the output is a single clip with synchronized audio.

## Get the workflow

- **[Download JSON](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/api_bfl_flux3_1_r2v.json)** — save it, then drag it onto the ComfyUI canvas (or *Workflow → Open*).
- [View on GitHub](https://github.com/Comfy-Org/workflow_templates/blob/main/templates/api_bfl_flux3_1_r2v.json)

## Details

| | |
|---|---|
| Name | `api_bfl_flux3_1_r2v` |
| Category | Foundation › Video |
| Output | video |
| Models | FLUX 3.1 Video |
| Tags | API, Reference to Video |
| Type | API |
| Date | 2026-12-10 |
| Author | ComfyUI |
| Min ComfyUI version | 0.48.2 |
| Usage | 146 |
| Nodes | 5 |

## Inputs & outputs

| Direction | Node | Media | File |
|---|---|---|---|
| input | `LoadImage` #10 | image | x_robot.png |
| input | `LoadImage` #11 | image | retro_industrial_cityscape.png |
| input | `LoadImage` #12 | image | fox_samurai_katana.png |
| output | `SaveVideo` #2 | video | api_bfl_flux3_1_r2v.mp4 |

## Nodes used

| Node | Count | Pack |
|---|---|---|
| `LoadImage` | 3 |  |
| `Flux31ReferenceToVideoNode` | 1 |  |
| `SaveVideo` | 1 |  |
