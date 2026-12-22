# Muse Video 2.0: Video Extend

[← Video Tools](README.md) · [All categories](../README.md) · [All templates](../all.md) · [Open in browser](https://wasasquatch.github.io/comfyui_workflow_templates_relay/#t=api_meta_muse_video_2_extend)

<img src="https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/api_meta_muse_video_2_extend-1.webp" width="360" alt="Muse Video 2.0: Video Extend api_meta_muse_video_2_extend-1.webp">

> Extend a five-second peony time lapse by five seconds to show the flower in full bloom.

## Get the workflow

- **[Download JSON](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/api_meta_muse_video_2_extend.json)** — save it, then drag it onto the ComfyUI canvas (or *Workflow → Open*).
- [View on GitHub](https://github.com/Comfy-Org/workflow_templates/blob/main/templates/api_meta_muse_video_2_extend.json)

## Details

| | |
|---|---|
| Name | `api_meta_muse_video_2_extend` |
| Category | Foundation › Video Tools |
| Output | video |
| Models | Muse Video 2.0 |
| Tags | API, Video Extend |
| Type | API |
| Date | 2026-12-21 |
| Author | ComfyUI |
| Min ComfyUI version | 0.49.4 |
| Usage | 0 |
| Nodes | 4 |

## Inputs & outputs

| Direction | Node | Media | File |
|---|---|---|---|
| input | `LoadVideo` #1 | video | muse_peony_bud.mp4 |
| output | `SaveVideo` #3 | video | api_meta_muse_video_2_extend.mp4 |

## Nodes used

| Node | Count | Pack |
|---|---|---|
| `LoadVideo` | 1 |  |
| `MarkdownNote` | 1 |  |
| `MetaMuseVideoExtendApi` | 1 |  |
| `SaveVideo` | 1 |  |

## Notes embedded in the workflow

<details><summary>Muse Video 2.0</summary>

## Input Asset

[muse_peony_bud.mp4](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/refs/heads/main/input/muse_peony_bud.mp4)

## About this workflow

The input ends as the peony starts to open. Describe what happens next, keeping the camera still. Duration adds 5 seconds here. Save Video saves only the continuation. Join it to the original clip for a continuous sequence.

Use 24 fps video at 1280 × 720 or another supported size. Each clip must be at least 4 seconds and at most 50 MB. Keep total input within 30 seconds. Input and output seconds are billed.

Sign in to ComfyUI to run this paid API node. The seed triggers a new request and does not reproduce a previous result.

## Report Issue

[Report a template issue](https://github.com/Comfy-Org/workflow_templates/issues/new/choose)

</details>
