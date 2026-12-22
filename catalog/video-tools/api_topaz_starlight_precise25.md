# Video Upscale: Topaz Starlight 2.7 (Action)

[← Video Tools](README.md) · [All categories](../README.md) · [All templates](../all.md) · [Open in browser](https://wasasquatch.github.io/comfyui_workflow_templates_relay/#t=api_topaz_starlight_precise25)

<img src="https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/api_topaz_starlight_precise25-1.webp" width="360" alt="Video Upscale: Topaz Starlight 2.7 (Action) api_topaz_starlight_precise25-1.webp">

> Topaz Starlight 2.7 upscales action footage to 1080p or 4K with adjustable sharpness for fine textures in sports and wildlife videos.

## Get the workflow

- **[Download JSON](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/api_topaz_starlight_precise25.json)** — save it, then drag it onto the ComfyUI canvas (or *Workflow → Open*).
- [View on GitHub](https://github.com/Comfy-Org/workflow_templates/blob/main/templates/api_topaz_starlight_precise25.json)

## Details

| | |
|---|---|
| Name | `api_topaz_starlight_precise25` |
| Category | Foundation › Video Tools |
| Output | video |
| Models | Topaz |
| Tags | Video Upscale, API |
| Type | API |
| Date | 2026-03-26 |
| Author | ComfyUI |
| Min ComfyUI version | 0.50.0 |
| Usage | 151 |
| Nodes | 4 |

## Inputs & outputs

| Direction | Node | Media | File |
|---|---|---|---|
| input | `LoadVideo` #3 | video | running_horse.mp4 |
| output | `SaveVideo` #4 | video | running_horse.mp4 |

## Nodes used

| Node | Count | Pack |
|---|---|---|
| `LoadVideo` | 1 | comfy-core |
| `MarkdownNote` | 1 |  |
| `SaveVideo` | 1 | comfy-core |
| `TopazVideoEnhanceV3` | 1 |  |

## Notes embedded in the workflow

<details><summary>MarkdownNote</summary>

## Starlight 2.7

**Input Assets**
- [running_horse.mp4](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/refs/heads/main/input/running_horse.mp4) — source video

The 1080p preset uses **sharpness** 5. Lower it if edges develop bright outlines. Frame interpolation is off.

</details>
