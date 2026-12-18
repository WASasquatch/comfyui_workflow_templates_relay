# Seedance 2.6: Video Editing

[← Video](README.md) · [All categories](../README.md) · [All templates](../all.md) · [Open in browser](https://wasasquatch.github.io/comfyui_workflow_templates_relay/#t=api_seedance2_6_video_editing)

<img src="https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/api_seedance2_6_video_editing-1.webp" width="360" alt="Seedance 2.6: Video Editing api_seedance2_6_video_editing-1.webp"> <img src="https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/api_seedance2_6_video_editing-2.webp" width="360" alt="Seedance 2.6: Video Editing api_seedance2_6_video_editing-2.webp">

> Replace the courier with a smiling sloth from a photo while keeping the original shots and timing.

## Get the workflow

- **[Download JSON](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/api_seedance2_6_video_editing.json)** — save it, then drag it onto the ComfyUI canvas (or *Workflow → Open*).
- [View on GitHub](https://github.com/Comfy-Org/workflow_templates/blob/main/templates/api_seedance2_6_video_editing.json)

## Details

| | |
|---|---|
| Name | `api_seedance2_6_video_editing` |
| Category | Foundation › Video |
| Output | video |
| Models | Seedance 2.6 |
| Tags | API, Video Edit |
| Type | API |
| Date | 2026-12-18 |
| Author | ComfyUI |
| Min ComfyUI version | 0.49.3 |
| Usage | 1085 |
| Nodes | 5 |

## Inputs & outputs

| Direction | Node | Media | File |
|---|---|---|---|
| input | `LoadVideo` #35 | video | capybara_pizza_delivery.mp4 |
| input | `LoadImage` #40 | image | sloth_courier.png |
| output | `SaveVideo` #16 | video | api_seedance2_6_video_editing.mp4 |

## Nodes used

| Node | Count | Pack |
|---|---|---|
| `ByteDance2ReferenceNodeV2` | 1 |  |
| `LoadImage` | 1 |  |
| `LoadVideo` | 1 |  |
| `MarkdownNote` | 1 |  |
| `SaveVideo` | 1 |  |

## Notes embedded in the workflow

<details><summary>MarkdownNote</summary>

## Input Asset
- [sloth_courier.png](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/input/sloth_courier.png)
- [capybara_pizza_delivery.mp4](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/input/capybara_pizza_delivery.mp4)

## Task type
Set **`task_type` to `edit`** on the Seedance 2.6 node to modify an existing video. This template already selects `edit`.

- `auto` infers the task from your prompt and inputs.
- `reference` generates a new video using your references.
- `edit` changes the source video and keeps its duration and aspect ratio. The node ignores `duration` and `ratio`.
- `extend` adds footage before or after the source and returns only the new segment.

## About this workflow
Use `@video1` for the source clip and `@image1` for the replacement character. The example replaces the courier with a smiling sloth.

Seedance 2.6 uses Comfy API credits. The default resolution is 720p.

## Report Issue
[Report a workflow issue](https://github.com/Comfy-Org/workflow_templates/issues/new)

</details>
