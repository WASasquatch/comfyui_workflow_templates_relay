# ByteDance OmniHuman 2.0: Talking Avatar

[← Video](README.md) · [All categories](../README.md) · [All templates](../all.md) · [Open in browser](https://wasasquatch.github.io/comfyui_workflow_templates_relay/#t=api_bytedance_omnihuman_2_0)

<img src="https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/api_bytedance_omnihuman_2_0-1.webp" width="360" alt="ByteDance OmniHuman 2.0: Talking Avatar api_bytedance_omnihuman_2_0-1.webp">

> Turn one portrait and one audio track into a video of that person speaking or singing with ByteDance OmniHuman 2.0. The model drives lip sync, blinks and natural head motion from a single still; a short prompt adds gesture, emotion and camera direction, and with several people in frame you name who speaks. The clip keeps the portrait's framing and runs as long as the audio, 4 to 300 seconds - for narrated avatars, product presenters, character dialogue and localized spokesperson clips.

## Get the workflow

- **[Download JSON](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/api_bytedance_omnihuman_2_0.json)** — save it, then drag it onto the ComfyUI canvas (or *Workflow → Open*).
- [View on GitHub](https://github.com/Comfy-Org/workflow_templates/blob/main/templates/api_bytedance_omnihuman_2_0.json)

## Details

| | |
|---|---|
| Name | `api_bytedance_omnihuman_2_0` |
| Category | Foundation › Video |
| Output | video |
| Models | OmniHuman 2.0, ByteDance |
| Tags | API, Image to Video, Lip Sync |
| Type | API |
| Date | 2026-12-02 |
| Author | ComfyUI |
| Min ComfyUI version | 0.47.1 |
| Usage | 105 |
| Nodes | 5 |

## Inputs & outputs

| Direction | Node | Media | File |
|---|---|---|---|
| input | `LoadImage` #2 | image | curly_hair_portrait.png |
| input | `LoadAudio` #3 | audio | window_notes_narration.mp3 |
| output | `SaveVideo` #5 | video | api_bytedance_omnihuman_2_0.mp4 |

## Nodes used

| Node | Count | Pack |
|---|---|---|
| `ByteDanceTalkingAvatarNode` | 1 |  |
| `LoadAudio` | 1 |  |
| `LoadImage` | 1 |  |
| `MarkdownNote` | 1 |  |
| `SaveVideo` | 1 |  |

## Notes embedded in the workflow

<details><summary>MarkdownNote</summary>

# ByteDance OmniHuman 2.0 — Talking Avatar

## Input Assets
- [curly_hair_portrait.png](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/refs/heads/main/input/curly_hair_portrait.png)
- [window_notes_narration.mp3](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/refs/heads/main/input/window_notes_narration.mp3)

## What it does
One portrait plus one audio track becomes a video of that person speaking or singing. The clip runs as long as the audio (4 to 300 seconds) and keeps the portrait's framing.

## What the model does well
- Lip sync, blinks and natural head motion from a single still image.
- A short prompt can direct gesture, emotion and camera; with several people in frame, name who speaks.
- Two voices in one track are split between two on-screen people automatically.

## How to use
1. Load a front-facing portrait, at least 300 px a side, aspect ratio between 1:2.5 and 2.5:1.
2. Load the speech or the song: it sets the length and the mouth movement.
3. Optionally describe the performance in the prompt; keep any camera instruction short.
4. Queue it. Audio shorter than 4 s or longer than 300 s is rejected before it bills.

</details>
