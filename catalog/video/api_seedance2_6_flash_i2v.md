# Seedance 2.6 Flash: Image to Video

[← Video](README.md) · [All categories](../README.md) · [All templates](../all.md) · [Open in browser](https://wasasquatch.github.io/comfyui_workflow_templates_relay/#t=api_seedance2_6_flash_i2v)

<img src="https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/api_seedance2_6_flash_i2v-1.webp" width="360" alt="Seedance 2.6 Flash: Image to Video api_seedance2_6_flash_i2v-1.webp">

> Seedance 2.6 Flash animates a still image and can use a second image to define the final frame. Control over both ends of the shot helps with product reveals and transitions between key poses.

## Get the workflow

- **[Download JSON](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/api_seedance2_6_flash_i2v.json)** — save it, then drag it onto the ComfyUI canvas (or *Workflow → Open*).
- [View on GitHub](https://github.com/Comfy-Org/workflow_templates/blob/main/templates/api_seedance2_6_flash_i2v.json)

## Details

| | |
|---|---|
| Name | `api_seedance2_6_flash_i2v` |
| Category | Foundation › Video |
| Output | video |
| Models | Seedance 2.6 Flash |
| Tags | API, Image to Video |
| Type | API |
| Date | 2026-12-22 |
| Author | ComfyUI |
| Min ComfyUI version | 0.49.4 |
| Usage | 0 |
| Nodes | 5 |

## Inputs & outputs

| Direction | Node | Media | File |
|---|---|---|---|
| input | `LoadImage` #41 | image | porch_morning.png |
| input | `LoadImage` #51 | image | porch_sneeze.png |
| output | `SaveVideo` #16 | video | api_seedance2_6_flash_i2v.mp4 |

## Nodes used

| Node | Count | Pack |
|---|---|---|
| `LoadImage` | 2 |  |
| `ByteDance2FirstLastFrameNode` | 1 |  |
| `MarkdownNote` | 1 |  |
| `SaveVideo` | 1 |  |

## Notes embedded in the workflow

<details><summary>MarkdownNote</summary>

## Seedance 2.6 Flash

**Input Assets**
- [porch_morning.png](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/refs/heads/main/input/porch_morning.png) — first frame
- [porch_sneeze.png](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/refs/heads/main/input/porch_sneeze.png) — optional last frame

The first frame sets the aspect ratio. Disconnect the optional last frame to leave the ending open.

Select 720p or 1080p. Defaults are 720p, 5 seconds and audio on.

</details>
