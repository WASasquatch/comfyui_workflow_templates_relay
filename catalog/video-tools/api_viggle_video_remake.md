# Video Remake: Viggle

[← Video Tools](README.md) · [All categories](../README.md) · [All templates](../all.md) · [Open in browser](https://wasasquatch.github.io/comfyui_workflow_templates_relay/#t=api_viggle_video_remake)

<img src="https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/api_viggle_video_remake-1.webp" width="360" alt="Video Remake: Viggle api_viggle_video_remake-1.webp"> <img src="https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/api_viggle_video_remake-2.webp" width="360" alt="Video Remake: Viggle api_viggle_video_remake-2.webp">

> Replace the people in a clip with characters from images while keeping the clip's motion, camera, timing and audio. Load a 5-16 s clip and one character image; the result renders at 24 fps.

## Get the workflow

- **[Download JSON](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/api_viggle_video_remake.json)** — save it, then drag it onto the ComfyUI canvas (or *Workflow → Open*).
- [View on GitHub](https://github.com/Comfy-Org/workflow_templates/blob/main/templates/api_viggle_video_remake.json)

## Details

| | |
|---|---|
| Name | `api_viggle_video_remake` |
| Category | Foundation › Video Tools |
| Output | video |
| Models | Viggle |
| Tags | API, Video Edit |
| Type | API |
| Date | 2026-12-07 |
| Author | ComfyUI |
| Min ComfyUI version | 0.47.4 |
| Usage | 19 |
| Nodes | 5 |

## Inputs & outputs

| Direction | Node | Media | File |
|---|---|---|---|
| input | `LoadVideo` #1 | video | viggle_remake_ballet_driving.mp4 |
| input | `LoadImage` #2 | image | viggle_remake_goose_character.png |
| output | `SaveVideo` #4 | video | api_viggle_video_remake.mp4 |

## Nodes used

| Node | Count | Pack |
|---|---|---|
| `LoadImage` | 1 |  |
| `LoadVideo` | 1 |  |
| `MarkdownNote` | 1 |  |
| `SaveVideo` | 1 |  |
| `ViggleRemakeNode` | 1 | comfy-core |

## Notes embedded in the workflow

<details><summary>Note: how to use</summary>

## Video Remake: Viggle

**Input Assets**
- [viggle_remake_ballet_driving.mp4](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/refs/heads/main/input/viggle_remake_ballet_driving.mp4)
- [viggle_remake_goose_character.png](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/refs/heads/main/input/viggle_remake_goose_character.png)

## How to use
Load a 5-16 s clip in `LoadVideo` (up to 100 MB) and one character image in `LoadImage`,
then queue. The output keeps the clip's motion, camera, timing and audio; it renders at
24 fps. `mode` on Viggle Remake has three tiers:

- `normal` - cheapest (480p, one character), may restyle the scene
- `planner` - about 736p, up to 10 characters, each mapped to a person with a `targets` line
- `agent` - about 736p, 5-60 s clips, driven by a plain-words `instruction`

## Prompt
| mode | What defines the edit |
| --- | --- |
| `normal` | No text prompt; the character image defines the edit |
| `planner` | `targets` line: one line per character naming which person it replaces |
| `agent` | `instruction`: plain words describing the edit |

## Default parameters
- mode: planner (`targets`: the dancer in the white dress) · seed: 42 (fixed; results are non-deterministic regardless of seed)

## Weights and requirements
Runs on Comfy Cloud through the partner API node `ViggleRemakeNode`; no local weights.
Billed per second of the driving video by tier - see the pricing page.

## Known limits
- Driving video: 5-16 s for normal and planner, 5-60 s for agent; 100 MB after MP4/H.264.
- Odd source dimensions are cropped by one pixel before upload.
- Output is always 24 fps and follows the driving clip's length.

</details>
