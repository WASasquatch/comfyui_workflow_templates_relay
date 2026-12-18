# Arrow 2.5: Image to SVG

[← Vector](README.md) · [All categories](../README.md) · [All templates](../all.md) · [Open in browser](https://wasasquatch.github.io/comfyui_workflow_templates_relay/#t=api_quiver_arrow25_image_to_svg)

<img src="https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/api_quiver_arrow25_image_to_svg-1.webp" width="360" alt="Arrow 2.5: Image to SVG api_quiver_arrow25_image_to_svg-1.webp"> <img src="https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/api_quiver_arrow25_image_to_svg-2.webp" width="360" alt="Arrow 2.5: Image to SVG api_quiver_arrow25_image_to_svg-2.webp">

> Convert a raster image into a clean, editable SVG vector using Arrow 2.5, taking one image and returning one vector output. The model produces cleaner geometry and stronger composition with fewer control points. Ideal for vectorizing illustrations, posters, logos, and line art, or preparing scalable brand and product assets.

## Get the workflow

- **[Download JSON](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/api_quiver_arrow25_image_to_svg.json)** — save it, then drag it onto the ComfyUI canvas (or *Workflow → Open*).
- [View on GitHub](https://github.com/Comfy-Org/workflow_templates/blob/main/templates/api_quiver_arrow25_image_to_svg.json)

## Details

| | |
|---|---|
| Name | `api_quiver_arrow25_image_to_svg` |
| Category | Foundation › Vector |
| Output | image |
| Models | Quiver |
| Tags | API, Vector |
| Type | API |
| Date | 2026-12-17 |
| Author | ComfyUI |
| Min ComfyUI version | 0.49.3 |
| Usage | 0 |
| Nodes | 4 |

## Inputs & outputs

| Direction | Node | Media | File |
|---|---|---|---|
| input | `LoadImage` #22 | image | red_panda_flat_illustration.png |
| output | `SaveSVGNode` #20 | image | api_quiver_arrow25_image_to_svg.svg |

## Nodes used

| Node | Count | Pack |
|---|---|---|
| `LoadImage` | 1 | comfy-core |
| `MarkdownNote` | 1 |  |
| `QuiverImageToSVGNodeV2` | 1 |  |
| `SaveSVGNode` | 1 | comfy-core |

## Notes embedded in the workflow

<details><summary>MarkdownNote</summary>

## Input Asset

- [red_panda_flat_illustration.png](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/refs/heads/main/input/red_panda_flat_illustration.png)

## What it does

Vectorizes a raster image into a clean, editable SVG with Quiver Arrow 2.5. Flat shapes are redrawn as native vector paths; photos and soft gradients stay as embedded bitmaps.

## How to Use

1. Replace `Load Image` with your own artwork.
2. Keep `Model` on `arrow-2.5`; higher `Reasoning Effort` handles denser detail.
3. `Width` and `Height` set the SVG viewBox (0 keeps the source aspect); `Auto Crop` trims to the main subject.

</details>
