# Video Remix: Viggle

[← Video Tools](README.md) · [All categories](../README.md) · [All templates](../all.md) · [Open in browser](https://wasasquatch.github.io/comfyui_workflow_templates_relay/#t=api_viggle_video_remix)

<img src="https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/api_viggle_video_remix-1.webp" width="360" alt="Video Remix: Viggle api_viggle_video_remix-1.webp"> <img src="https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/api_viggle_video_remix-2.webp" width="360" alt="Video Remix: Viggle api_viggle_video_remix-2.webp">

> Transfer a contemporary dance to a performer in a silver jacket while keeping the midnight-blue stage.

## Get the workflow

- **[Download JSON](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/api_viggle_video_remix.json)** — save it, then drag it onto the ComfyUI canvas (or *Workflow → Open*).
- [View on GitHub](https://github.com/Comfy-Org/workflow_templates/blob/main/templates/api_viggle_video_remix.json)

## Details

| | |
|---|---|
| Name | `api_viggle_video_remix` |
| Category | Foundation › Video Tools |
| Output | video |
| Models | Viggle |
| Tags | API, Character Replacement, Video Edit |
| Type | API |
| Date | 2026-12-21 |
| Author | ComfyUI |
| Min ComfyUI version | 0.48.0 |
| Usage | 0 |
| Nodes | 5 |

## Inputs & outputs

| Direction | Node | Media | File |
|---|---|---|---|
| input | `LoadVideo` #1 | video | viggle_midnight_stage.mp4 |
| input | `LoadImage` #2 | image | viggle_silver_jacket.png |
| output | `SaveVideo` #4 | video | api_viggle_video_remix.mp4 |

## Nodes used

| Node | Count | Pack |
|---|---|---|
| `LoadImage` | 1 |  |
| `LoadVideo` | 1 |  |
| `MarkdownNote` | 1 |  |
| `SaveVideo` | 1 |  |
| `ViggleVideoRemixNode` | 1 |  |

## Notes embedded in the workflow

<details><summary>MarkdownNote</summary>

## Input Asset

[viggle_silver_jacket.png](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/refs/heads/main/input/viggle_silver_jacket.png)  
[viggle_midnight_stage.mp4](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/refs/heads/main/input/viggle_midnight_stage.mp4)

## About this workflow

Run the example to transfer the dance to the performer in a silver jacket. **Load Image** sets the character’s appearance. **Load Video** supplies the movement and timing. Viggle replaces the main person near the front and center of the shot. Other people stay in the scene.

Use **V4** to keep the character’s proportions. Try **V3** if a more human silhouette suits the motion.

## Choose a background

Keep **original** to preserve the stage, or select **solid** and pick a flat color. Save Video writes the result as an MP4. To export real transparency, use the Viggle Transparent template.

## For steadier motion

Use one clear full-body image and a clip with one performer (0.5–90 s, up to 100 MB). Keep hands and feet visible. Choose opaque, fitted clothing. Sheer fabric and overlapping limbs can cause flicker or distorted edges.

Sign in to ComfyUI. Viggle charges credits by output duration.

## Report Issue

[Report a template issue](https://github.com/Comfy-Org/workflow_templates/issues/new/choose)

</details>
