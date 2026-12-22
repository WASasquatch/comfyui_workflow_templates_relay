# Recast Pro: Character Replacement

[← Video Tools](README.md) · [All categories](../README.md) · [All templates](../all.md) · [Open in browser](https://wasasquatch.github.io/comfyui_workflow_templates_relay/#t=api_fal_recast_pro)

<img src="https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/api_fal_recast_pro-1.webp" width="360" alt="Recast Pro: Character Replacement api_fal_recast_pro-1.webp"> <img src="https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/api_fal_recast_pro-2.webp" width="360" alt="Recast Pro: Character Replacement api_fal_recast_pro-2.webp">

> Replace up to two people in a 5 to 45 second video with people from your reference photos. Motion, camera, cuts and the original audio stay the same; output runs at 480p, 720p or 1080p.

## Get the workflow

- **[Download JSON](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/api_fal_recast_pro.json)** — save it, then drag it onto the ComfyUI canvas (or *Workflow → Open*).
- [View on GitHub](https://github.com/Comfy-Org/workflow_templates/blob/main/templates/api_fal_recast_pro.json)

## Details

| | |
|---|---|
| Name | `api_fal_recast_pro` |
| Category | Foundation › Video Tools |
| Output | video |
| Models | Fal Recast Pro |
| Tags | API, Character Replacement, Video, Video Edit |
| Type | API |
| Date | 2026-12-15 |
| Author | ComfyUI |
| Min ComfyUI version | 0.49.2 |
| Usage | 84 |
| Nodes | 5 |

## Inputs & outputs

| Direction | Node | Media | File |
|---|---|---|---|
| input | `LoadVideo` #1 | video | singer_on_stage.mp4 |
| input | `LoadImage` #2 | image | singer_recast_reference.png |
| output | `SaveVideo` #4 | video | api_fal_recast_pro.mp4 |

## Nodes used

| Node | Count | Pack |
|---|---|---|
| `LoadImage` | 1 |  |
| `LoadVideo` | 1 |  |
| `MarkdownNote` | 1 |  |
| `RecastProNode` | 1 |  |
| `SaveVideo` | 1 |  |

## Notes embedded in the workflow

<details><summary>MarkdownNote</summary>

## Recast Pro: Character Replacement

Swap the people in a video for the people in your photos. The motion, the camera, the cuts and the original sound stay the same.

## Input Asset
- [singer_on_stage.mp4](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/refs/heads/main/input/singer_on_stage.mp4)
- [singer_recast_reference.png](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/refs/heads/main/input/singer_recast_reference.png)

## How to use
1. Load Video: the source clip, 5 to 45 seconds long, at least 256 x 256.
2. Load Image: the person to put into the clip. Connect more photos for more people, in socket order: `@Image1` is the first photo.
3. Recast Pro: describe the swap and choose a resolution.
4. Save Video: writes the MP4 with the original audio.

## Prompt
Name the photos by slot and say what must stay: `Replace the woman in the video with the full character, including outfits from @Image1. Keep the motion, camera, cuts and audio the same.`
Always mention the outfit when you want it swapped. Even with keep_original_outfit turned off, the model may keep the source clothing; adding `including outfits from @Image1` to the prompt is what makes it replace the wardrobe as well.

## Settings
- keep_original_outfit: on keeps the replaced person's wardrobe, off lets the model dress the new person like the reference.
- resolution: 480p, 720p or 1080p. Match the source clip.
- seed: 42, fixed for reproducible demos.

</details>
