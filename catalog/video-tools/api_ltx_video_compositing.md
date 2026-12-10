# Compositing: LTX VFX

[← Video Tools](README.md) · [All categories](../README.md) · [All templates](../all.md) · [Open in browser](https://wasasquatch.github.io/comfyui_workflow_templates_relay/#t=api_ltx_video_compositing)

<img src="https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/api_ltx_video_compositing-1.webp" width="360" alt="Compositing: LTX VFX api_ltx_video_compositing-1.webp"> <img src="https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/api_ltx_video_compositing-2.webp" width="360" alt="Compositing: LTX VFX api_ltx_video_compositing-2.webp">

> Blend a rough composite into a finished shot with LTX VFX through the partner API. Place and track your element over the footage in your editor, then send that single video: the model relights the element to the plate, adds contact shadows and reflections, softens the edges and grades the colour, while keeping the size, frame rate, frame count and audio of the input. Ideal for dropping a CG creature, a prop or a character into live-action footage, or for matching an element to a new background without a render pass.

## Get the workflow

- **[Download JSON](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/api_ltx_video_compositing.json)** — save it, then drag it onto the ComfyUI canvas (or *Workflow → Open*).
- [View on GitHub](https://github.com/Comfy-Org/workflow_templates/blob/main/templates/api_ltx_video_compositing.json)

## Details

| | |
|---|---|
| Name | `api_ltx_video_compositing` |
| Category | Foundation › Video Tools |
| Output | video |
| Models | LTX-2.5 |
| Tags | API, Video, Video Edit |
| Type | API |
| Date | 2026-12-03 |
| Author | ComfyUI |
| Min ComfyUI version | 0.47.2 |
| Usage | 26 |
| Nodes | 4 |

## Inputs & outputs

| Direction | Node | Media | File |
|---|---|---|---|
| input | `LoadVideo` #3 | video | warrior_rough_composite_grassland.mp4 |
| output | `SaveVideo` #4 | video | api_ltx_video_compositing.mp4 |

## Nodes used

| Node | Count | Pack |
|---|---|---|
| `LoadVideo` | 1 |  |
| `LtxApiVideoCompositing` | 1 |  |
| `Note` | 1 |  |
| `SaveVideo` | 1 |  |

## Notes embedded in the workflow

<details><summary>Note</summary>

```text
## LTX Video Compositing

Send one video where the element is already placed over the footage: tracked, scaled and timed in your editor. LTX VFX relights the element to the plate, adds contact shadows and reflections, softens the edges and grades the colour, while keeping the size, frame rate, frame count and audio of the input.

The prompt is optional. Name the element and where it sits, say where the light comes from, then describe the shadows or reflections you want. Naming another object or position makes the model add one.

Input limits: 20 to 60 fps, up to 20 seconds, long side 448 to 3840 px and short side 256 to 2176 px. Frame caps are 1689 at 720p, 761 at 1080p, 417 at 1440p and 185 above 2160p.

## Input Asset

- [warrior_rough_composite_grassland.mp4](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/refs/heads/main/input/warrior_rough_composite_grassland.mp4)


## Report Issue

Note: if this workflow does not run, first make sure ComfyUI is up to date and its models are prepared ([update guide](https://docs.comfy.org/installation/update_comfyui)).

1. **Desktop**: on the build's Overview tab click **Update**; if a node or feature is still missing, switch the update channel there to **Latest on GitHub** and update again (Stable is the default).
2. **Portable**: run `update/update_comfyui.bat`.
3. **Manual install**: `git checkout master && git pull` in the ComfyUI folder.
4. **Comfy Cloud**: follows stable releases only, so this template may not be available there yet.

- Cannot run / runtime errors: [ComfyUI/issues](https://github.com/comfyanonymous/ComfyUI/issues)
- UI / frontend issues: [ComfyUI_frontend/issues](https://github.com/Comfy-Org/ComfyUI_frontend/issues)
- Workflow issues: [workflow_templates/issues](https://github.com/Comfy-Org/workflow_templates/issues)
```

</details>
