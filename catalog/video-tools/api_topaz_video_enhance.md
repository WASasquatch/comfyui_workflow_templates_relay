# Video Upscale: Topaz Starlight Fast 3 (Portraits)

[← Video Tools](README.md) · [All categories](../README.md) · [All templates](../all.md) · [Open in browser](https://wasasquatch.github.io/comfyui_workflow_templates_relay/#t=api_topaz_video_enhance)

<img src="https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/api_topaz_video_enhance-1.webp" width="360" alt="Video Upscale: Topaz Starlight Fast 3 (Portraits) api_topaz_video_enhance-1.webp"> <img src="https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/api_topaz_video_enhance-2.webp" width="360" alt="Video Upscale: Topaz Starlight Fast 3 (Portraits) api_topaz_video_enhance-2.webp">

> Topaz Starlight Fast 3 quickly upscales SDR footage to 1080p or 4K for interviews and dialogue scenes while retaining the original frame rate.

## Get the workflow

- **[Download JSON](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/api_topaz_video_enhance.json)** — save it, then drag it onto the ComfyUI canvas (or *Workflow → Open*).
- [View on GitHub](https://github.com/Comfy-Org/workflow_templates/blob/main/templates/api_topaz_video_enhance.json)

## Details

| | |
|---|---|
| Name | `api_topaz_video_enhance` |
| Category | Foundation › Video Tools |
| Output | video |
| Models | Topaz |
| Tags | API, Video Upscale |
| Type | API |
| Date | 2025-11-25 |
| Author | ComfyUI |
| Min ComfyUI version | 0.50.0 |
| Usage | 31 |
| Nodes | 4 |

## Inputs & outputs

| Direction | Node | Media | File |
|---|---|---|---|
| input | `LoadVideo` #8 | video | api_topaz_video_enhance_input_video.mp4 |

## Nodes used

| Node | Count | Pack |
|---|---|---|
| `LoadVideo` | 1 | comfy-core |
| `MarkdownNote` | 1 |  |
| `SaveVideo` | 1 | comfy-core |
| `TopazVideoEnhanceV3` | 1 |  |

## Notes embedded in the workflow

<details><summary>MarkdownNote</summary>

## Starlight Fast 3

**Input Assets**
- [api_topaz_video_enhance_input_video.mp4](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/refs/heads/main/input/api_topaz_video_enhance_input_video.mp4) — source video

The 1080p preset upscales video at the source frame rate when **interpolation_model** is disabled.

</details>
