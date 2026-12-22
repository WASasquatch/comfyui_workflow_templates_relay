# Creatify Boreal-H3: Text to Video

[← Video](README.md) · [All categories](../README.md) · [All templates](../all.md) · [Open in browser](https://wasasquatch.github.io/comfyui_workflow_templates_relay/#t=api_creatify_boreal_h3_text_to_video)

<img src="https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/api_creatify_boreal_h3_text_to_video-1.webp" width="360" alt="Creatify Boreal-H3: Text to Video api_creatify_boreal_h3_text_to_video-1.webp">

> Follow two performers from a quiet backstage glance through the red curtain to a packed opera house.

## Get the workflow

- **[Download JSON](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/api_creatify_boreal_h3_text_to_video.json)** — save it, then drag it onto the ComfyUI canvas (or *Workflow → Open*).
- [View on GitHub](https://github.com/Comfy-Org/workflow_templates/blob/main/templates/api_creatify_boreal_h3_text_to_video.json)

## Details

| | |
|---|---|
| Name | `api_creatify_boreal_h3_text_to_video` |
| Category | Foundation › Video |
| Output | video |
| Models | Creatify Boreal-H3 |
| Tags | API, Text to Video |
| Type | API |
| Date | 2026-12-21 |
| Author | ComfyUI |
| Min ComfyUI version | 0.47.0 |
| Usage | 0 |
| Nodes | 3 |

## Inputs & outputs

| Direction | Node | Media | File |
|---|---|---|---|
| output | `SaveVideo` #3 | video | api_creatify_boreal_h3_text_to_video.mp4 |

## Nodes used

| Node | Count | Pack |
|---|---|---|
| `CreatifyBorealH3VideoNode` | 1 |  |
| `MarkdownNote` | 1 |  |
| `SaveVideo` | 1 |  |

## Notes embedded in the workflow

<details><summary>Note: Input Asset</summary>

## Text to Video

Follow two performers from the wings to the stage. Give each shot a time range, repeat the wardrobe details and describe what fills the screen at the cut. Leave both image inputs empty.

## Generation settings

Start at **768p** for 8 seconds. Duration ranges from 1 to 15 seconds, or up to 14 at 2k. **none** uses your prompt as written. Try **general** for a rewrite. **auto** and **ads** can add spoken lines.

Sign in to ComfyUI to run this paid API. Check the estimated cost before running. Save Video writes an MP4 to the output folder.

## Report Issue

[Report a template issue](https://github.com/Comfy-Org/workflow_templates/issues/new/choose)

</details>
