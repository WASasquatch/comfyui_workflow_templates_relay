# Nano Banana Pro 3: Text to Image

[← Image](README.md) · [All categories](../README.md) · [All templates](../all.md) · [Open in browser](https://wasasquatch.github.io/comfyui_workflow_templates_relay/#t=api_nano_banana_pro_3_t2i)

<img src="https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/api_nano_banana_pro_3_t2i-1.webp" width="360" alt="Nano Banana Pro 3: Text to Image api_nano_banana_pro_3_t2i-1.webp">

> Generate images from text with Nano Banana Pro 3, Google's Gemini-based image model, returning one finished image with no input files required. Ships 1K to 8K presets with any aspect ratio, exact custom pixel sizes, and native alpha so the same prompt can produce a poster, a product shot or a transparent sticker. Ideal for brand marketing visuals, e-commerce images and IP character series.

## Get the workflow

- **[Download JSON](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/api_nano_banana_pro_3_t2i.json)** — save it, then drag it onto the ComfyUI canvas (or *Workflow → Open*).
- [View on GitHub](https://github.com/Comfy-Org/workflow_templates/blob/main/templates/api_nano_banana_pro_3_t2i.json)

## Details

| | |
|---|---|
| Name | `api_nano_banana_pro_3_t2i` |
| Category | Foundation › Image |
| Output | image |
| Models | Nano Banana Pro 3 |
| Tags | API, Image, Text to Image |
| Type | API |
| Date | 2026-12-08 |
| Author | ComfyUI |
| Min ComfyUI version | 0.47.5 |
| Usage | 0 |
| Nodes | 4 |

## Inputs & outputs

| Direction | Node | Media | File |
|---|---|---|---|
| output | `SaveImage` #2 | image | api_nano_banana_pro_3_t2i.png |

## Nodes used

| Node | Count | Pack |
|---|---|---|
| `GeminiNanoBanana3` | 1 |  |
| `MarkdownNote` | 1 |  |
| `PreviewAny` | 1 |  |
| `SaveImage` | 1 |  |

## Notes embedded in the workflow

<details><summary>MarkdownNote</summary>

## How to use

1. Describe the image in `prompt`. The default prompt produced this template's preview, so run it once to see the baseline.
2. Pick `resolution`: 1K and 2K for drafts, 4K for print, 8K for the maximum. Set `resolution.aspect_ratio` for the shape.
3. For a cut-out, set `background` to `transparent` and the node writes a real RGBA PNG.
4. Run the workflow. `Save Image` writes the result.

`seed` is ignored. A prompt that asks for variations returns several images and `Save Image` writes them all. `custom` resolution takes exact sizes from 512 to 5632 px in steps of 32.

## Report Issue

- Cannot run / runtime errors: [ComfyUI/issues](https://github.com/comfyanonymous/ComfyUI/issues)
- UI / frontend issues: [ComfyUI_frontend/issues](https://github.com/Comfy-Org/ComfyUI_frontend/issues)
- Workflow issues: [workflow_templates/issues](https://github.com/Comfy-Org/workflow_templates/issues)

</details>
