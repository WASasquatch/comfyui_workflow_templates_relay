# Layout to Render: LTX VFX

[← Video Tools](README.md) · [All categories](../README.md) · [All templates](../all.md) · [Open in browser](https://wasasquatch.github.io/comfyui_workflow_templates_relay/#t=api_ltx_video_layout_to_render)

<img src="https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/api_ltx_video_layout_to_render-1.webp" width="360" alt="Layout to Render: LTX VFX api_ltx_video_layout_to_render-1.webp">

> Turn a rough 3D clay layout into a finished shot with LTX VFX through the partner API. Render a grey playblast in Blender or any 3D tool, give the layout's first frame a final-look image, and the model rebuilds the whole clip in that look while keeping the layout's camera, motion and timing. Ideal for previewing blocking as a photoreal, stylised or fantasy shot before committing to a full render.

## Get the workflow

- **[Download JSON](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/api_ltx_video_layout_to_render.json)** — save it, then drag it onto the ComfyUI canvas (or *Workflow → Open*).
- [View on GitHub](https://github.com/Comfy-Org/workflow_templates/blob/main/templates/api_ltx_video_layout_to_render.json)

## Details

| | |
|---|---|
| Name | `api_ltx_video_layout_to_render` |
| Category | Foundation › Video Tools |
| Output | video |
| Models | LTX-2.5 |
| Tags | API, Video |
| Type | API |
| Date | 2026-12-16 |
| Author | ComfyUI |
| Min ComfyUI version | 0.49.2 |
| Usage | 16 |
| Nodes | 5 |

## Inputs & outputs

| Direction | Node | Media | File |
|---|---|---|---|
| input | `LoadVideo` #1 | video | whale_sky_sea_layout.mp4 |
| input | `LoadImage` #2 | image | whale_sky_sea_look.png |
| output | `SaveVideo` #4 | video | api_ltx_video_layout_to_render.mp4 |

## Nodes used

| Node | Count | Pack |
|---|---|---|
| `LoadImage` | 1 |  |
| `LoadVideo` | 1 |  |
| `LtxApiVideoLayoutToRender` | 1 |  |
| `MarkdownNote` | 1 |  |
| `SaveVideo` | 1 |  |

## Notes embedded in the workflow

<details><summary>MarkdownNote</summary>

# LTX Video Layout to Render

Turn a rough grey-clay 3D layout into a finished shot. Block the camera move and action in Blender or any 3D tool, render a cheap clay playblast, and let LTX VFX restyle it: the layout drives the camera, motion and timing, while the look image decides materials, lighting and style.

The look image becomes the first frame of the result. Render or image-edit the layout's first frame in the final look — photoreal, stylised or full fantasy — and the whole clip follows it. Keep the subject's size, pose and position in the look matching the layout's first frame.

- Layout video: 20–60 fps, up to 385 frames, long side up to 1920 px, short side at least 512 px. Size, frame rate, frame count and audio carry over.
- `keyframes` (0–3): pin extra layout frames. Set the frame index and a still rendered in the same look; `strength` near 1 holds the still firmly, below 0.5 it can flash. Use it when the camera travels far.
- `prompt`: describe the action, light and atmosphere. Naming an object, such as distant seabirds or a glowing sea of clouds, can make it appear even if the layout has none.
- Placeholder geometry is restyled, not replaced: keep the layout clean where the look should be empty, and give clouds, trees or props the silhouette you want rendered.
- Give the subject a ground or cloud layer to travel over — motion over a surface reads as flight far better than a subject hovering in an empty sky.
- The demo used seed 210.

## Input Asset

- [whale_sky_sea_layout.mp4](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/refs/heads/main/input/whale_sky_sea_layout.mp4) — 6 s, 1280x720, 24 fps clay layout: whale gliding above a cloud deck
- [whale_sky_sea_look.png](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/refs/heads/main/input/whale_sky_sea_look.png) — 1280x720 look: the first frame rendered as a celestial fantasy whale

## Report Issue

Note: this workflow needs a ComfyUI build newer than the current stable release. Switch to the nightly channel and update first — Desktop: Manage → Update → Latest on GitHub; Portable: `update/update_comfyui.bat`; manual install: `git pull` — then prepare the required models ([update guide](https://docs.comfy.org/installation/update_comfyui)). Comfy Cloud follows stable releases, so this template may not be available there yet.

- Cannot run / runtime errors: [ComfyUI/issues](https://github.com/comfyanonymous/ComfyUI/issues)
- UI / frontend issues: [ComfyUI_frontend/issues](https://github.com/Comfy-Org/ComfyUI_frontend/issues)
- Workflow issues: [workflow_templates/issues](https://github.com/Comfy-Org/workflow_templates/issues)

</details>
