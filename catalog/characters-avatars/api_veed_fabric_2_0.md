# VEED Fabric 2.0: Talking Photo

[← Characters & Avatars](README.md) · [All categories](../README.md) · [All templates](../all.md) · [Open in browser](https://wasasquatch.github.io/comfyui_workflow_templates_relay/#t=api_veed_fabric_2_0)

<img src="https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/api_veed_fabric_2_0-1.webp" width="360" alt="VEED Fabric 2.0: Talking Photo api_veed_fabric_2_0-1.webp">

> Turn a still photo and a speech track into a talking, lip-synced video with VEED Fabric 2.0. Made for long takes, the face follows the audio for the whole clip, up to 5 minutes, at 720p, 1080p or 2k. Ideal for avatars, narrators and localized spokesperson clips driven by your own voice recording or a TTS node.

## Get the workflow

- **[Download JSON](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/api_veed_fabric_2_0.json)** — save it, then drag it onto the ComfyUI canvas (or *Workflow → Open*).
- [View on GitHub](https://github.com/Comfy-Org/workflow_templates/blob/main/templates/api_veed_fabric_2_0.json)

## Details

| | |
|---|---|
| Name | `api_veed_fabric_2_0` |
| Category | Applied › Characters & Avatars |
| Output | video |
| Models | VEED |
| Tags | API, Image to Video, Lip Sync |
| Type | API |
| Date | 2026-12-16 |
| Author | ComfyUI |
| Min ComfyUI version | 0.49.2 |
| Usage | 15 |
| Nodes | 5 |

## Inputs & outputs

| Direction | Node | Media | File |
|---|---|---|---|
| input | `LoadImage` #1 | image | sea_captain_portrait.png |
| input | `LoadAudio` #6 | audio | sea_captain_narration.flac |
| output | `SaveVideo` #4 | video | api_veed_fabric_2_0.mp4 |

## Nodes used

| Node | Count | Pack |
|---|---|---|
| `LoadAudio` | 1 |  |
| `LoadImage` | 1 |  |
| `MarkdownNote` | 1 |  |
| `SaveVideo` | 1 |  |
| `VeedFabric2Node` | 1 |  |

## Notes embedded in the workflow

<details><summary>Note: how to use</summary>

# VEED Fabric 2.0 — Talking Photo

## Input Assets
- [sea_captain_portrait.png](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/refs/heads/main/input/sea_captain_portrait.png)
- [sea_captain_narration.flac](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/refs/heads/main/input/sea_captain_narration.flac)

## What it does
One still portrait plus one speech track, and the person in the photo says those words in a lip-synced video. Built for long takes: the clip runs as long as the audio, up to 5 minutes, at 720p, 1080p or 2k.

## How to Use
1. Load a portrait with one clear, front-facing face.
2. Load the speech track: it sets the lip movement and the clip length.
3. Pick `resolution` and run.

</details>
