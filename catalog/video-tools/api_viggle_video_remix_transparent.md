# Video Remix: Viggle Transparent

[← Video Tools](README.md) · [All categories](../README.md) · [All templates](../all.md) · [Open in browser](https://wasasquatch.github.io/comfyui_workflow_templates_relay/#t=api_viggle_video_remix_transparent)

<img src="https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/api_viggle_video_remix_transparent-1.webp" width="360" alt="Video Remix: Viggle Transparent api_viggle_video_remix_transparent-1.webp"> <img src="https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/api_viggle_video_remix_transparent-2.webp" width="360" alt="Video Remix: Viggle Transparent api_viggle_video_remix_transparent-2.webp">

> Transfer a victory pose to a racing driver and export a transparent WebM for compositing.

## Get the workflow

- **[Download JSON](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/api_viggle_video_remix_transparent.json)** — save it, then drag it onto the ComfyUI canvas (or *Workflow → Open*).
- [View on GitHub](https://github.com/Comfy-Org/workflow_templates/blob/main/templates/api_viggle_video_remix_transparent.json)

## Details

| | |
|---|---|
| Name | `api_viggle_video_remix_transparent` |
| Category | Foundation › Video Tools |
| Output | video |
| Models | Viggle |
| Tags | API, Motion Transfer, Video Edit |
| Type | API |
| Date | 2026-12-21 |
| Author | ComfyUI |
| Min ComfyUI version | 0.48.0 |
| Usage | 0 |
| Nodes | 6 |

## Inputs & outputs

| Direction | Node | Media | File |
|---|---|---|---|
| input | `LoadVideo` #1 | video | viggle_victory.mp4 |
| input | `LoadImage` #2 | image | viggle_podium_driver.png |

## Nodes used

| Node | Count | Pack |
|---|---|---|
| `JoinImageWithAlpha` | 1 |  |
| `LoadImage` | 1 |  |
| `LoadVideo` | 1 |  |
| `MarkdownNote` | 1 |  |
| `SaveWEBM` | 1 |  |
| `ViggleVideoRemixTransparentNode` | 1 |  |

## Notes embedded in the workflow

<details><summary>MarkdownNote</summary>

## Input Asset

[viggle_podium_driver.png](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/refs/heads/main/input/viggle_podium_driver.png)  
[viggle_victory.mp4](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/refs/heads/main/input/viggle_victory.mp4)

## About this workflow

Run the example to see a racing driver celebrating a win. **Load Image** sets the character’s appearance. **Load Video** supplies the movement and timing. Viggle replaces the main person near the front and center of the shot. Other people stay in the scene.

Use **V4** to keep the character’s proportions. Try **V3** if a more human silhouette suits the motion.

## Save with transparency

Viggle returns color frames and a mask at **25 fps**. White marks the background. Connect both outputs directly to **Join Image with Alpha**. It turns the white areas transparent.

Keep **VP9** and **25 fps** in Save WEBM. The clip has no audio. A player may show black behind the character. Place the WebM over a colored layer in an editor that supports alpha to check the edges.

## For steadier motion

Use one clear full-body image and a clip with one performer (0.5–60 s, up to 100 MB). Keep hands and feet visible. Use opaque clothing. Sheer fabrics and crossed arms can leave gaps in the mask.

Sign in to ComfyUI. Viggle charges credits by output duration.

## Report Issue

[Report a template issue](https://github.com/Comfy-Org/workflow_templates/issues/new/choose)

</details>
