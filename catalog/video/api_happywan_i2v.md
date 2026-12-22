# HappyWan: Image to Video

[← Video](README.md) · [All categories](../README.md) · [All templates](../all.md) · [Open in browser](https://wasasquatch.github.io/comfyui_workflow_templates_relay/#t=api_happywan_i2v)

<img src="https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/api_happywan_i2v-1.webp" width="360" alt="HappyWan: Image to Video api_happywan_i2v-1.webp">

> Animate a still image with HappyWan. Direct the motion, the camera move and the sound in plain language while the subject and the framing stay locked to the input image. Generates 2 to 45 second clips at 480P, 720P or 1080P with an audio track.

## Get the workflow

- **[Download JSON](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/api_happywan_i2v.json)** — save it, then drag it onto the ComfyUI canvas (or *Workflow → Open*).
- [View on GitHub](https://github.com/Comfy-Org/workflow_templates/blob/main/templates/api_happywan_i2v.json)

## Details

| | |
|---|---|
| Name | `api_happywan_i2v` |
| Category | Foundation › Video |
| Output | video |
| Models | HappyWan |
| Tags | API, Image to Video |
| Type | API |
| Date | 2026-12-07 |
| Author | ComfyUI |
| Min ComfyUI version | 0.47.4 |
| Usage | 1000 |
| Nodes | 5 |

## Inputs & outputs

| Direction | Node | Media | File |
|---|---|---|---|
| input | `LoadImage` #1 | image | spartan_oath_poster.png |
| output | `SaveVideo` #3 | video | api_happywan_i2v.mp4 |

## Nodes used

| Node | Count | Pack |
|---|---|---|
| `HappyWanImageToVideoApi` | 1 |  |
| `LoadImage` | 1 | comfy-core |
| `MarkdownNote` | 1 |  |
| `SaveImage` | 1 |  |
| `SaveVideo` | 1 | comfy-core |

## Notes embedded in the workflow

<details><summary>Note: Input Asset</summary>

**Input Asset**

- [spartan_oath_poster.png](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/refs/heads/main/input/spartan_oath_poster.png) — required workflow input (`input/spartan_oath_poster.png`)

## Prompt tips

Describe motion, camera and sound rather than restating the still: what moves, what stays locked, how the camera behaves, and what the scene should sound like. First frame and last frame cannot be combined with reference images in one request.

Runs are not deterministic: the same prompt and seed produce a slightly different clip each time, so treat the seed as a re-run trigger only.

## Last frame output

Next to the video the node returns `last_frame`: the final frame of the clip, exported as an image. Connect it to the `first_frame` input of a following Image to Video run (or feed it in as a reference image) so the next clip starts exactly where this one ended, with the same subject, framing and light — that is how longer continuous shots are built from short passes without re-describing the scene each time.

## Report Issue

Note: Please update ComfyUI first ([guide](https://docs.comfy.org/installation/update_comfyui)) and prepare required models. Desktop/Cloud updates follow stable releases, so some nightly-supported models may not be available yet.

- Cannot run / runtime errors: [ComfyUI/issues](https://github.com/comfyanonymous/ComfyUI/issues)
- UI / frontend issues: [ComfyUI_frontend/issues](https://github.com/Comfy-Org/ComfyUI_frontend/issues)
- Workflow issues: [workflow_templates/issues](https://github.com/Comfy-Org/workflow_templates/issues)

</details>
