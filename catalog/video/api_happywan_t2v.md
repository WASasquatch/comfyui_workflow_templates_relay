# HappyWan: Text to Video

[← Video](README.md) · [All categories](../README.md) · [All templates](../all.md) · [Open in browser](https://wasasquatch.github.io/comfyui_workflow_templates_relay/#t=api_happywan_t2v)

<img src="https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/api_happywan_t2v-1.webp" width="360" alt="HappyWan: Text to Video api_happywan_t2v-1.webp">

> Turn a written shot into a finished clip with HappyWan. Describe the scene, the action, the camera and the sound, and the video comes back with a matching audio track in one pass. Generates 2 to 45 second clips at 480P, 720P or 1080P.

## Get the workflow

- **[Download JSON](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/api_happywan_t2v.json)** — save it, then drag it onto the ComfyUI canvas (or *Workflow → Open*).
- [View on GitHub](https://github.com/Comfy-Org/workflow_templates/blob/main/templates/api_happywan_t2v.json)

## Details

| | |
|---|---|
| Name | `api_happywan_t2v` |
| Category | Foundation › Video |
| Output | video |
| Models | HappyWan |
| Tags | API, Text to Video |
| Type | API |
| Date | 2026-12-07 |
| Author | ComfyUI |
| Min ComfyUI version | 0.47.4 |
| Usage | 352 |
| Nodes | 4 |

## Inputs & outputs

| Direction | Node | Media | File |
|---|---|---|---|
| output | `SaveVideo` #2 | video | api_happywan_t2v.mp4 |
| output | `SaveImage` #5 | image | api_happywan_t2v_last_frame.png |

## Nodes used

| Node | Count | Pack |
|---|---|---|
| `HappyWanReferenceToVideoApi` | 1 |  |
| `MarkdownNote` | 1 |  |
| `SaveImage` | 1 |  |
| `SaveVideo` | 1 |  |

## Notes embedded in the workflow

<details><summary>Note: Prompt tips</summary>

## Prompt tips

HappyWan writes sound as well as picture, so direct the audio in the prompt: room tone, effects and music (or explicitly no music) all come from the same pass.

Use the scene, then the action, then the camera, then the light, then the sound. Reference media is optional — the Reference to Video node also runs with a text prompt alone, and this template is that text-only path.

Runs are not deterministic: the same prompt and seed produce a slightly different clip each time, so treat the seed as a re-run trigger only.

## Last frame output

Next to the video the node returns `last_frame`: the final frame of the clip, exported as an image. This template writes it out through **Save Image** (`output/api_happywan_t2v_last_frame_00001_.png`), and it is the cheapest way to keep a sequence continuous: connect it to the `first_frame` input of a following Image to Video run (or feed it in as a reference image) so the next clip starts exactly where this one ended, with the same subject, framing and light. Chaining short passes this way is the practical route to longer shots without re-describing the scene each time.

## Report Issue

Note: Please update ComfyUI first ([guide](https://docs.comfy.org/installation/update_comfyui)) and prepare required models. Desktop/Cloud updates follow stable releases, so some nightly-supported models may not be available yet.

- Cannot run / runtime errors: [ComfyUI/issues](https://github.com/comfyanonymous/ComfyUI/issues)
- UI / frontend issues: [ComfyUI_frontend/issues](https://github.com/Comfy-Org/ComfyUI_frontend/issues)
- Workflow issues: [workflow_templates/issues](https://github.com/Comfy-Org/workflow_templates/issues)

</details>
