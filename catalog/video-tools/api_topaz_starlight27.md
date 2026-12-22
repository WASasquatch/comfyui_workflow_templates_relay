# Video Upscale: Topaz Starlight 2.7

[← Video Tools](README.md) · [All categories](../README.md) · [All templates](../all.md) · [Open in browser](https://wasasquatch.github.io/comfyui_workflow_templates_relay/#t=api_topaz_starlight27)

<img src="https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/api_topaz_starlight27-1.webp" width="360" alt="Video Upscale: Topaz Starlight 2.7 api_topaz_starlight27-1.webp">

> Topaz Starlight 2.7 upscales footage to 1080p or 4K with adjustable sharpness for restoring fine detail in archival films.

## Get the workflow

- **[Download JSON](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/api_topaz_starlight27.json)** — save it, then drag it onto the ComfyUI canvas (or *Workflow → Open*).
- [View on GitHub](https://github.com/Comfy-Org/workflow_templates/blob/main/templates/api_topaz_starlight27.json)

## Details

| | |
|---|---|
| Name | `api_topaz_starlight27` |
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
| input | `LoadVideo` #1 | video | topaz_owl.mp4 |
| output | `SaveVideo` #3 | video | api_topaz_starlight27.mp4 |

## Nodes used

| Node | Count | Pack |
|---|---|---|
| `LoadVideo` | 1 |  |
| `MarkdownNote` | 1 |  |
| `SaveVideo` | 1 |  |
| `TopazVideoEnhanceV3` | 1 |  |

## Notes embedded in the workflow

<details><summary>MarkdownNote</summary>

## Starlight 2.7

**Input Assets**
- [topaz_owl.mp4](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/refs/heads/main/input/topaz_owl.mp4) — source video

The 1080p preset uses **sharpness** 5. Lower it if edges develop bright outlines. Frame interpolation is off.

</details>
