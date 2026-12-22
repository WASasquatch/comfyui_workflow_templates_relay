# Seedance 2.6 Flash: Video Editing

[← Video Tools](README.md) · [All categories](../README.md) · [All templates](../all.md) · [Open in browser](https://wasasquatch.github.io/comfyui_workflow_templates_relay/#t=api_seedance2_6_flash_video_editing)

<img src="https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/api_seedance2_6_flash_video_editing-1.webp" width="360" alt="Seedance 2.6 Flash: Video Editing api_seedance2_6_flash_video_editing-1.webp">

> Seedance 2.6 Flash uses separate reference images to change the wardrobe and setting while retaining the source video’s timing and aspect ratio. Fashion and advertising teams can adapt one performance for different collections or markets.

## Get the workflow

- **[Download JSON](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/api_seedance2_6_flash_video_editing.json)** — save it, then drag it onto the ComfyUI canvas (or *Workflow → Open*).
- [View on GitHub](https://github.com/Comfy-Org/workflow_templates/blob/main/templates/api_seedance2_6_flash_video_editing.json)

## Details

| | |
|---|---|
| Name | `api_seedance2_6_flash_video_editing` |
| Category | Foundation › Video Tools |
| Output | video |
| Models | Seedance 2.6 Flash |
| Tags | API, Video Edit |
| Type | API |
| Date | 2026-12-22 |
| Author | ComfyUI |
| Min ComfyUI version | 0.49.4 |
| Usage | 0 |
| Nodes | 6 |

## Inputs & outputs

| Direction | Node | Media | File |
|---|---|---|---|
| input | `LoadVideo` #35 | video | gallery_leap.mp4 |
| input | `LoadImage` #40 | image | mirror_salt_lake.png |
| input | `LoadImage` #51 | image | vermilion_silk.png |
| output | `SaveVideo` #16 | video | api_seedance2_6_flash_video_editing.mp4 |

## Nodes used

| Node | Count | Pack |
|---|---|---|
| `LoadImage` | 2 |  |
| `ByteDance2ReferenceNodeV2` | 1 |  |
| `LoadVideo` | 1 |  |
| `MarkdownNote` | 1 |  |
| `SaveVideo` | 1 |  |

## Notes embedded in the workflow

<details><summary>MarkdownNote</summary>

## Seedance 2.6 Flash editing

**Input Assets**
- @image1 [mirror_salt_lake.png](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/refs/heads/main/input/mirror_salt_lake.png) — background
- @image2 [vermilion_silk.png](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/refs/heads/main/input/vermilion_silk.png) — outfit
- @video1 [gallery_leap.mp4](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/refs/heads/main/input/gallery_leap.mp4) — source video

In **edit** mode, the source video guides timing and framing. Each image supplies a separate visual reference. Check the output length before syncing audio.

Defaults are 720p and audio on.

</details>
