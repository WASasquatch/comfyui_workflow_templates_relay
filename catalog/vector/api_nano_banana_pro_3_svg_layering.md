# Nano Banana 3: Layered SVG

[← Vector](README.md) · [All categories](../README.md) · [All templates](../all.md) · [Open in browser](https://wasasquatch.github.io/comfyui_workflow_templates_relay/#t=api_nano_banana_pro_3_svg_layering)

<img src="https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/api_nano_banana_pro_3_svg_layering-1.webp" width="360" alt="Nano Banana 3: Layered SVG api_nano_banana_pro_3_svg_layering-1.webp">

> Turn a flat design into an editable vector file with Nano Banana 3: one call returns a layered SVG with real paths, editable text and named layers, plus the model's own render of it. Or create a new layered SVG from a prompt alone. Best for posters, logos and labels that have to stay crisp at any size.

## Get the workflow

- **[Download JSON](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/api_nano_banana_pro_3_svg_layering.json)** — save it, then drag it onto the ComfyUI canvas (or *Workflow → Open*).
- [View on GitHub](https://github.com/Comfy-Org/workflow_templates/blob/main/templates/api_nano_banana_pro_3_svg_layering.json)

## Details

| | |
|---|---|
| Name | `api_nano_banana_pro_3_svg_layering` |
| Category | Foundation › Vector |
| Output | image |
| Models | Nano Banana 3 |
| Tags | API, Vector |
| Type | API |
| Date | 2026-12-21 |
| Author | ComfyUI |
| Min ComfyUI version | 0.47.5 |
| Usage | 0 |
| Nodes | 5 |

## Inputs & outputs

| Direction | Node | Media | File |
|---|---|---|---|
| input | `LoadImage` #1 | image | strelitzia.png |
| output | `SaveImage` #4 | image | api_nano_banana_pro_3_svg_layering.png |

## Nodes used

| Node | Count | Pack |
|---|---|---|
| `GeminiNanoBanana3SVG` | 1 |  |
| `LoadImage` | 1 |  |
| `MarkdownNote` | 1 |  |
| `SaveImage` | 1 |  |
| `SaveSVGNode` | 1 |  |

## Notes embedded in the workflow

<details><summary>MarkdownNote</summary>

# Nano Banana 3 · layered SVG
## Input Asset
- [strelitzia.png](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/refs/heads/main/input/strelitzia.png)

## About this workflow
Recreate a botanical print as four editable groups for the background, sun, monstera leaf and flower. Open the SVG in a vector editor to toggle the layers.

## How to use
1. Put a flat design in `Load Image` (poster, logo or label) and describe the vector file you want in `prompt`.
2. Run the workflow: `Save SVG` writes the editable layered file and `Save Image` writes the model's own render.
3. To change only wording or colours, keep the image and ask for that change. To draw something new, remove `Load Image` and describe the artwork.

Flat graphics come back as real paths with editable text and named layers; photos inside the design stay as embedded images. Dense artwork can simplify, so ask for dense vector detail and set `thinking_level` to `HIGH`. SVG runs take several minutes. Use `resolution` `2K` to keep embedded photos sharp when zoomed.

</details>
