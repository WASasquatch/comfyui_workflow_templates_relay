# HappyWan: Video Extension

[← Video Tools](README.md) · [All categories](../README.md) · [All templates](../all.md) · [Open in browser](https://wasasquatch.github.io/comfyui_workflow_templates_relay/#t=api_happywan_video_extend)

<img src="https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/api_happywan_video_extend-1.webp" width="360" alt="HappyWan: Video Extension api_happywan_video_extend-1.webp">

> Continue a finished clip with a new ending. Load Video is the source, its last frame becomes the first frame of the extension, and one camera move decides what comes into view - here the camera pulls back to reveal the city the subject is flying over. Motion, palette and design are inherited from the source, and sound is generated with the picture.

## Get the workflow

- **[Download JSON](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/api_happywan_video_extend.json)** — save it, then drag it onto the ComfyUI canvas (or *Workflow → Open*).
- [View on GitHub](https://github.com/Comfy-Org/workflow_templates/blob/main/templates/api_happywan_video_extend.json)

## Details

| | |
|---|---|
| Name | `api_happywan_video_extend` |
| Category | Foundation › Video Tools |
| Output | video |
| Models | HappyWan |
| Tags | API, Video Extension |
| Type | API |
| Date | 2026-12-08 |
| Author | ComfyUI |
| Min ComfyUI version | 0.47.4 |
| Usage | 99 |
| Nodes | 4 |

## Inputs & outputs

| Direction | Node | Media | File |
|---|---|---|---|
| input | `LoadVideo` #1 | video | hw_fighter_source.mp4 |
| output | `SaveVideo` #4 | video | api_happywan_video_extend.mp4 |

## Nodes used

| Node | Count | Pack |
|---|---|---|
| `HappyWanVideoExtendApi` | 1 |  |
| `LoadVideo` | 1 |  |
| `MarkdownNote` | 1 |  |
| `SaveVideo` | 1 |  |

## Notes embedded in the workflow

<details><summary>Note: Input Assets</summary>

**Input Assets**

- [hw_fighter_source.mp4](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/refs/heads/main/input/hw_fighter_source.mp4)

## What Video Extension does

Give it a finished clip and it renders what happens next: the last frame of the source is the first frame of the new part, and the camera keeps its momentum, so the two read as one take. Describe the continuation as a camera move and a beat, not as a new scene.

The clip you load is the whole setup — composition, palette, subject design and lighting are inherited. That is why this is the tool for a reveal: let the camera pull back, crane up, drift sideways, or follow the subject, and describe what comes into frame.

Practical notes: the node returns only the NEW part, not source + new (append them yourself if you want one file); `auto` lets the model pick the length up to 45 seconds, and source + output together must stay at or under 90 seconds; audio is generated per pass, so crossfade roughly 0.2s where two parts are joined.

## Prompt tips

- Open with `Continue from the last frame … no cut`, then state the camera move, then what the move reveals.
- Say what must NOT happen: no cut, no snap zoom, no new subject, no scene change. Extensions drift when the move is vague.
- Give the move one direction and one speed. A single slow pull-out or crane-up reads far better than several camera moves in the same pass.
- Anything that is not in the source will be re-imagined, so keep new objects either far away, in silhouette, or out of focus if their design does not exist yet.
- To extend backward instead, start the prompt with `Before this clip, …`.

## Report Issue

Note: Please update ComfyUI first ([guide](https://docs.comfy.org/installation/update_comfyui)) and prepare required models. Desktop/Cloud updates follow stable releases, so some nightly-supported models may not be available yet.

- Cannot run / runtime errors: [ComfyUI/issues](https://github.com/comfyanonymous/ComfyUI/issues)
- UI / frontend issues: [ComfyUI_frontend/issues](https://github.com/Comfy-Org/ComfyUI_frontend/issues)
- Workflow issues: [workflow_templates/issues](https://github.com/Comfy-Org/workflow_templates/issues)

</details>
