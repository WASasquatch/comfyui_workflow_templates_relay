# Flux Video Upscale

[← Video Tools](README.md) · [All categories](../README.md) · [All templates](../all.md) · [Open in browser](https://wasasquatch.github.io/comfyui_workflow_templates_relay/#t=api_flux_video_upscale)

<img src="https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/api_flux_video_upscale-1.webp" width="360" alt="Flux Video Upscale api_flux_video_upscale-1.webp">

> Upscale a finished clip with FLUX super-resolution: pick 1080p, 2K or 4K, or a 1.5x to 3x factor, and the model rebuilds every frame instead of stretching pixels. creative restores and invents fine detail for generated footage and scenery, precise sharpens real footage, faces and products without changing them. Accepts 1 to 20 second clips and returns them at 24 fps.

## Get the workflow

- **[Download JSON](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/api_flux_video_upscale.json)** — save it, then drag it onto the ComfyUI canvas (or *Workflow → Open*).
- [View on GitHub](https://github.com/Comfy-Org/workflow_templates/blob/main/templates/api_flux_video_upscale.json)

## Details

| | |
|---|---|
| Name | `api_flux_video_upscale` |
| Category | Foundation › Video Tools |
| Output | video |
| Models | FLUX |
| Tags | API, Upscale, Video |
| Type | API |
| Date | 2026-12-03 |
| Author | ComfyUI |
| Min ComfyUI version | 0.44.0 |
| Usage | 32 |
| Nodes | 4 |

## Inputs & outputs

| Direction | Node | Media | File |
|---|---|---|---|
| input | `LoadVideo` #2 | video | neon_noodle_stall.mp4 |
| output | `SaveVideo` #6 | video | api_flux_video_upscale.mp4 |

## Nodes used

| Node | Count | Pack |
|---|---|---|
| `FluxVideoUpscaleNodeV2` | 1 |  |
| `LoadVideo` | 1 |  |
| `MarkdownNote` | 1 |  |
| `SaveVideo` | 1 |  |

## Notes embedded in the workflow

<details><summary>MarkdownNote</summary>

## Flux Video Upscale

Upscale a finished clip with FLUX super-resolution. The model rebuilds each frame at the higher resolution instead of stretching pixels, so edges, grain and fine texture come back sharper.

- `target_resolution`: **1080p / 2K / 4K** fit the output inside 1920x1080, 2560x1440 or 3840x2160 (turned for portrait clips). **by factor** upscales 1.5x to 3x relative to the source.
- `mode`: **creative** restores and invents fine detail - best for generated footage, scenery and textures. **precise** sharpens the source without changing it - best for faces, products and real footage.
- `prompt` (optional): describes the clip to steer the enhanced detail. Leave empty for a neutral upscale.
- Output is rendered at 24 fps and capped at about 14.4 megapixels per frame; sources above 2560x1440 (or above 2/3 of the target) are downscaled first while `auto_downscale` is on.
- Source clips must be 1 to 20 seconds with an aspect ratio between 1:4 and 4:1.

## Input Asset

- [neon_noodle_stall.mp4](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/refs/heads/main/input/neon_noodle_stall.mp4)


## Report Issue

Note: if this workflow does not run, first make sure ComfyUI is up to date and its models are prepared ([update guide](https://docs.comfy.org/installation/update_comfyui)).

1. **Desktop**: on the build's Overview tab click **Update**; if a node or feature is still missing, switch the update channel there to **Latest on GitHub** and update again (Stable is the default).
2. **Portable**: run `update/update_comfyui.bat`.
3. **Manual install**: `git checkout master && git pull` in the ComfyUI folder.
4. **Comfy Cloud**: follows stable releases only, so this template may not be available there yet.

- Cannot run / runtime errors: [ComfyUI/issues](https://github.com/comfyanonymous/ComfyUI/issues)
- UI / frontend issues: [ComfyUI_frontend/issues](https://github.com/Comfy-Org/ComfyUI_frontend/issues)
- Workflow issues: [workflow_templates/issues](https://github.com/Comfy-Org/workflow_templates/issues)

</details>
