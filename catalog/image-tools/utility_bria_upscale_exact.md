# Image Upscale: Bria Upscale Exact

[← Image Tools](README.md) · [All categories](../README.md) · [All templates](../all.md) · [Open in browser](https://wasasquatch.github.io/comfyui_workflow_templates_relay/#t=utility_bria_upscale_exact)

<img src="https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/utility_bria_upscale_exact-1.webp" width="360" alt="Image Upscale: Bria Upscale Exact utility_bria_upscale_exact-1.webp"> <img src="https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/utility_bria_upscale_exact-2.webp" width="360" alt="Image Upscale: Bria Upscale Exact utility_bria_upscale_exact-2.webp">

> Upscale any image up to 4x with Bria Upscale Exact, which rebuilds fine texture and hard edges without inventing new content, so the enlarged frame stays faithful to the original photograph. The workflow takes one input image of at least 256x256 pixels and at most 16.8 megapixels, multiplies width and height by any factor from 1 to 4, and returns a single upscaled image capped at 70 megapixels. Turn on Auto Downscale to let the node lower the factor, or shrink an oversized input, instead of failing, and keep a fixed seed when you want the same detail back every run. Content moderation can be switched on separately for the input and the result, and the Image Compare node lets you scrub between the source and the upscaled output. Ideal for preparing a low-resolution photo for print, enlarging a product shot for a storefront, or giving a small still enough resolution for further editing.

## Get the workflow

- **[Download JSON](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/utility_bria_upscale_exact.json)** — save it, then drag it onto the ComfyUI canvas (or *Workflow → Open*).
- [View on GitHub](https://github.com/Comfy-Org/workflow_templates/blob/main/templates/utility_bria_upscale_exact.json)

## Details

| | |
|---|---|
| Name | `utility_bria_upscale_exact` |
| Category | Foundation › Image Tools |
| Output | image |
| Models | BRIA |
| Tags | API, Image Upscale |
| Type | API |
| Date | 2026-12-01 |
| Author | ComfyUI |
| Min ComfyUI version | 0.47.1 |
| Usage | 174 |
| Nodes | 5 |

## Inputs & outputs

| Direction | Node | Media | File |
|---|---|---|---|
| input | `LoadImage` #2 | image | pocket_watch_on_linen.png |
| output | `SaveImageAdvanced` #3 | image | utility_bria_upscale_exact.png |

## Nodes used

| Node | Count | Pack |
|---|---|---|
| `BriaUpscaleExact` | 1 |  |
| `ImageCompare` | 1 |  |
| `LoadImage` | 1 |  |
| `MarkdownNote` | 1 |  |
| `SaveImageAdvanced` | 1 |  |

## Notes embedded in the workflow

<details><summary>Bria Upscale Exact</summary>

## Input Asset

- [pocket_watch_on_linen.png](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/refs/heads/main/input/pocket_watch_on_linen.png) — 512x512 low-resolution source, upscaled 4x to 2048x2048.

## How to use

- `upscale_factor` takes any value from 1 to 4 in steps of 0.1 and multiplies both sides. The result is capped at 70 megapixels, so a large input needs a smaller factor.
- With `auto_downscale` off, an image that would exceed the cap stops with an error that names the largest factor it supports. Turn it on to let the node pick that factor, or to shrink an input over 16.8 megapixels.
- The input must be at least 256x256 pixels, at most 4096x4096, and its aspect ratio must stay under 15.9:1.
- `seed` only changes the fine detail the model adds; the same seed and the same image give the same result.
- There is no text prompt: this node reconstructs detail, it does not regenerate the picture.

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
