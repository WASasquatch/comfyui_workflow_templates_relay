# Seedance 2.5: 3D Blockout to Video

[← Video](README.md) · [All categories](../README.md) · [All templates](../all.md) · [Open in browser](https://wasasquatch.github.io/comfyui_workflow_templates_relay/#t=api_seedance2_5_blockout_to_video)

<img src="https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/api_seedance2_5_blockout_to_video-1.webp" width="360" alt="Seedance 2.5: 3D Blockout to Video api_seedance2_5_blockout_to_video-1.webp"> <img src="https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/api_seedance2_5_blockout_to_video-2.webp" width="360" alt="Seedance 2.5: 3D Blockout to Video api_seedance2_5_blockout_to_video-2.webp">

> Upload a grey-box 3D blockout and reference images of the cast, props and set. Seedance 2.5 renders the final shot and keeps the camera move, blocking and timing of the blockout across 4 to 30 seconds.

## Get the workflow

- **[Download JSON](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/api_seedance2_5_blockout_to_video.json)** — save it, then drag it onto the ComfyUI canvas (or *Workflow → Open*).
- [View on GitHub](https://github.com/Comfy-Org/workflow_templates/blob/main/templates/api_seedance2_5_blockout_to_video.json)

## Details

| | |
|---|---|
| Name | `api_seedance2_5_blockout_to_video` |
| Category | Foundation › Video |
| Output | video |
| Models | Seedance 2.5 |
| Tags | API, Reference to Video |
| Type | API |
| Date | 2026-12-02 |
| Author | ComfyUI |
| Min ComfyUI version | 0.33.2 |
| Usage | 198 |
| Nodes | 8 |

## Inputs & outputs

| Direction | Node | Media | File |
|---|---|---|---|
| input | `LoadVideo` #25 | video | subway_blockout.mp4 |
| input | `LoadImage` #26 | image | subway_pov_woman.png |
| input | `LoadImage` #32 | image | subway_interior.png |
| input | `LoadImage` #36 | image | subway_eyeless_woman.png |
| input | `LoadImage` #37 | image | subway_passengers.png |
| output | `SaveVideo` #16 | video | api_seedance2_5_blockout_to_video.mp4 |

## Nodes used

| Node | Count | Pack |
|---|---|---|
| `LoadImage` | 4 |  |
| `ByteDance2ReferenceNodeV2` | 1 |  |
| `LoadVideo` | 1 |  |
| `MarkdownNote` | 1 |  |
| `SaveVideo` | 1 |  |

## Notes embedded in the workflow

<details><summary>How to use this template</summary>

# Seedance 2.5: Blockout to Video

## Input Assets
- [subway_blockout.mp4](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/refs/heads/main/input/subway_blockout.mp4)
- [subway_pov_woman.png](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/refs/heads/main/input/subway_pov_woman.png)
- [subway_interior.png](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/refs/heads/main/input/subway_interior.png)
- [subway_passengers.png](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/refs/heads/main/input/subway_passengers.png)
- [subway_eyeless_woman.png](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/refs/heads/main/input/subway_eyeless_woman.png)

## What it does
A grey-box 3D blockout drives the camera, blocking and timing. Reference images define
who and what is in the shot. Seedance 2.5 renders the finished 21-second clip with sound.

## The technique
- `video_1` is the authority for camera path, shot order and pacing. Say so in the prompt
  and never restate the timing yourself.
- Give every reference image a named role in the first lines of the prompt: wardrobe,
  environment, character. Unnamed references get merged or ignored.
- Rule out what would fight the blockout (extra shots, extra appearances) inside the
  prompt instead of leaving it to chance.
- Quote dialogue word for word, and ask for language and voice in a separate line.

## How to use
1. Connect the blockout to `video_1`, or any clip whose camera and timing you want kept.
2. Connect one image per character, prop or location to `image_1`, `image_2` and so on.
   One run takes up to 30 images, 10 videos and 10 audio clips, 30 seconds of reference
   video in total.
3. Rewrite the prompt sections: reference roles, action beats, camera, audio.
4. Set duration to the blockout length, 4 to 30 seconds, and keep `task_type` on reference.
5. Queue it. This is a Partner Node, so each run spends Comfy Credits.

## Note
Keep `auto_downscale` on to shrink reference videos that exceed the pixel budget of the
selected resolution.

</details>
