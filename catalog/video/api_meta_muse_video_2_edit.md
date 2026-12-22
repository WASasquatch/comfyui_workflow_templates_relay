# Muse Video 2.0: Video Editing

[← Video](README.md) · [All categories](../README.md) · [All templates](../all.md) · [Open in browser](https://wasasquatch.github.io/comfyui_workflow_templates_relay/#t=api_meta_muse_video_2_edit)

<img src="https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/api_meta_muse_video_2_edit-1.webp" width="360" alt="Muse Video 2.0: Video Editing api_meta_muse_video_2_edit-1.webp"> <img src="https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/api_meta_muse_video_2_edit-2.webp" width="360" alt="Muse Video 2.0: Video Editing api_meta_muse_video_2_edit-2.webp">

> Replace a ginger cat with a white tiger while keeping the walk and camera motion.

## Get the workflow

- **[Download JSON](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/api_meta_muse_video_2_edit.json)** — save it, then drag it onto the ComfyUI canvas (or *Workflow → Open*).
- [View on GitHub](https://github.com/Comfy-Org/workflow_templates/blob/main/templates/api_meta_muse_video_2_edit.json)

## Details

| | |
|---|---|
| Name | `api_meta_muse_video_2_edit` |
| Category | Foundation › Video |
| Output | video |
| Models | Muse Video 2.0 |
| Tags | API, Video Edit |
| Type | API |
| Date | 2026-12-21 |
| Author | ComfyUI |
| Min ComfyUI version | 0.49.4 |
| Usage | 0 |
| Nodes | 4 |

## Inputs & outputs

| Direction | Node | Media | File |
|---|---|---|---|
| input | `LoadVideo` #1 | video | muse_ginger_cat.mp4 |
| output | `SaveVideo` #3 | video | api_meta_muse_video_2_edit.mp4 |

## Nodes used

| Node | Count | Pack |
|---|---|---|
| `LoadVideo` | 1 |  |
| `MarkdownNote` | 1 |  |
| `MetaMuseVideoEditApi` | 1 |  |
| `SaveVideo` | 1 |  |

## Notes embedded in the workflow

<details><summary>Muse Video 2.0</summary>

## Input Asset

[muse_ginger_cat.mp4](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/refs/heads/main/input/muse_ginger_cat.mp4)

## About this workflow

Use @Video1 to identify the clip. Describe the visual change and specify which movements and cuts to preserve.

Use 24 fps video at 1280 × 720 or another supported size. Each clip must be at least 4 seconds and at most 50 MB. Keep total input within 30 seconds. Input and output seconds are billed.

Sign in to ComfyUI to run this paid API node. The seed triggers a new request and does not reproduce a previous result.

## Report Issue

[Report a template issue](https://github.com/Comfy-Org/workflow_templates/issues/new/choose)

</details>
