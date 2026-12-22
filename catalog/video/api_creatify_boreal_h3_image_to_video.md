# Creatify Boreal-H3: Image to Video

[← Video](README.md) · [All categories](../README.md) · [All templates](../all.md) · [Open in browser](https://wasasquatch.github.io/comfyui_workflow_templates_relay/#t=api_creatify_boreal_h3_image_to_video)

<img src="https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/api_creatify_boreal_h3_image_to_video-1.webp" width="360" alt="Creatify Boreal-H3: Image to Video api_creatify_boreal_h3_image_to_video-1.webp">

> Start with one photo of two friends in a convertible and cut to a sweeping view of the Riviera.

## Get the workflow

- **[Download JSON](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/api_creatify_boreal_h3_image_to_video.json)** — save it, then drag it onto the ComfyUI canvas (or *Workflow → Open*).
- [View on GitHub](https://github.com/Comfy-Org/workflow_templates/blob/main/templates/api_creatify_boreal_h3_image_to_video.json)

## Details

| | |
|---|---|
| Name | `api_creatify_boreal_h3_image_to_video` |
| Category | Foundation › Video |
| Output | video |
| Models | Creatify Boreal-H3 |
| Tags | API, Image to Video |
| Type | API |
| Date | 2026-12-21 |
| Author | ComfyUI |
| Min ComfyUI version | 0.47.0 |
| Usage | 0 |
| Nodes | 4 |

## Inputs & outputs

| Direction | Node | Media | File |
|---|---|---|---|
| input | `LoadImage` #1 | image | boreal_riviera.png |
| output | `SaveVideo` #3 | video | api_creatify_boreal_h3_image_to_video.mp4 |

## Nodes used

| Node | Count | Pack |
|---|---|---|
| `CreatifyBorealH3VideoNode` | 1 |  |
| `LoadImage` | 1 |  |
| `MarkdownNote` | 1 |  |
| `SaveVideo` | 1 |  |

## Notes embedded in the workflow

<details><summary>Note: Input Asset</summary>

## Input Asset

[boreal_riviera.png](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/refs/heads/main/input/boreal_riviera.png)

## Image to Video

Load a single opening image and keep **aspect_ratio** on **auto**. Describe what moves first, then match the sunlight in the side mirror to the sea in the wide shot. Leave **last_frame** disconnected.

## Generation settings

Start at **768p** for 8 seconds. Duration ranges from 1 to 15 seconds, or up to 14 at 2k. **none** uses your prompt as written. Try **general** for a rewrite. **auto** and **ads** can add spoken lines.

Sign in to ComfyUI to run this paid API. Check the estimated cost before running. Save Video writes an MP4 to the output folder.

## Report Issue

[Report a template issue](https://github.com/Comfy-Org/workflow_templates/issues/new/choose)

</details>
