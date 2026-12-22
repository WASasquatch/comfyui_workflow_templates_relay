# Video Upscale: Topaz Starlight Fast 3

[← Video Tools](README.md) · [All categories](../README.md) · [All templates](../all.md) · [Open in browser](https://wasasquatch.github.io/comfyui_workflow_templates_relay/#t=api_topaz_starlight_fast3)

<img src="https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/api_topaz_starlight_fast3-1.webp" width="360" alt="Video Upscale: Topaz Starlight Fast 3 api_topaz_starlight_fast3-1.webp">

> Topaz Starlight Fast 3 speeds up SDR upscaling to 1080p or 4K for batch processing and quick-turnaround deliveries.

## Get the workflow

- **[Download JSON](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/api_topaz_starlight_fast3.json)** — save it, then drag it onto the ComfyUI canvas (or *Workflow → Open*).
- [View on GitHub](https://github.com/Comfy-Org/workflow_templates/blob/main/templates/api_topaz_starlight_fast3.json)

## Details

| | |
|---|---|
| Name | `api_topaz_starlight_fast3` |
| Category | Foundation › Video Tools |
| Output | video |
| Models | Topaz |
| Tags | API, Video Upscale |
| Type | API |
| Date | 2026-12-22 |
| Author | ComfyUI |
| Min ComfyUI version | 0.50.0 |
| Usage | 0 |
| Nodes | 4 |

## Inputs & outputs

| Direction | Node | Media | File |
|---|---|---|---|
| input | `LoadVideo` #1 | video | topaz_rally.mp4 |
| output | `SaveVideo` #3 | video | api_topaz_starlight_fast3.mp4 |

## Nodes used

| Node | Count | Pack |
|---|---|---|
| `LoadVideo` | 1 |  |
| `MarkdownNote` | 1 |  |
| `SaveVideo` | 1 |  |
| `TopazVideoEnhanceV3` | 1 |  |

## Notes embedded in the workflow

<details><summary>MarkdownNote</summary>

## Starlight Fast 3

**Input Assets**
- [topaz_rally.mp4](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/refs/heads/main/input/topaz_rally.mp4) — source video

The 1080p preset upscales video at the source frame rate when **interpolation_model** is disabled.

</details>
