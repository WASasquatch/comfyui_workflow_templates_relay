# Muse Video 2.0: Image to Video

[← Video](README.md) · [All categories](../README.md) · [All templates](../all.md) · [Open in browser](https://wasasquatch.github.io/comfyui_workflow_templates_relay/#t=api_meta_muse_video_2_i2v)

<img src="https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/api_meta_muse_video_2_i2v-1.webp" width="360" alt="Muse Video 2.0: Image to Video api_meta_muse_video_2_i2v-1.webp">

> Animate a submerged city where whales and sharks swim between glowing skyscrapers.

## Get the workflow

- **[Download JSON](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/api_meta_muse_video_2_i2v.json)** — save it, then drag it onto the ComfyUI canvas (or *Workflow → Open*).
- [View on GitHub](https://github.com/Comfy-Org/workflow_templates/blob/main/templates/api_meta_muse_video_2_i2v.json)

## Details

| | |
|---|---|
| Name | `api_meta_muse_video_2_i2v` |
| Category | Foundation › Video |
| Output | video |
| Models | Muse Video 2.0 |
| Tags | API, Image to Video |
| Type | API |
| Date | 2026-12-21 |
| Author | ComfyUI |
| Min ComfyUI version | 0.49.4 |
| Usage | 0 |
| Nodes | 4 |

## Inputs & outputs

| Direction | Node | Media | File |
|---|---|---|---|
| input | `LoadImage` #1 | image | pelagic_avenue.png |
| output | `SaveVideo` #3 | video | api_meta_muse_video_2_i2v.mp4 |

## Nodes used

| Node | Count | Pack |
|---|---|---|
| `LoadImage` | 1 |  |
| `MarkdownNote` | 1 |  |
| `MetaMuseVideoApi` | 1 |  |
| `SaveVideo` | 1 |  |

## Notes embedded in the workflow

<details><summary>Muse Video 2.0</summary>

## Input Asset

[pelagic_avenue.png](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/refs/heads/main/input/pelagic_avenue.png)

## About this workflow

One image sets the first frame. Match its aspect ratio and describe what moves. More images act as references. Use @Image1, @Image2 and so on in connection order.

Sign in to ComfyUI to run this paid API node. The seed triggers a new request and does not reproduce a previous result.

## Report Issue

[Report a template issue](https://github.com/Comfy-Org/workflow_templates/issues/new/choose)

</details>
