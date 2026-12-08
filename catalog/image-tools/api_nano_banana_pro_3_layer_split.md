# Layer Decomposition: Nano Banana Pro 3

[← Image Tools](README.md) · [All categories](../README.md) · [All templates](../all.md) · [Open in browser](https://wasasquatch.github.io/comfyui_workflow_templates_relay/#t=api_nano_banana_pro_3_layer_split)

<img src="https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/api_nano_banana_pro_3_layer_split-1.webp" width="360" alt="Layer Decomposition: Nano Banana Pro 3 api_nano_banana_pro_3_layer_split-1.webp">

> Split an image into editable layers with Nano Banana Pro 3: one call returns a clean background plate plus each subject on its own full-canvas transparent layer, three to six images in total. Ask for a single subject instead and the same node isolates it onto a transparent PNG. Ideal for design iteration, e-commerce asset breakdown and element-level retouching.

## Get the workflow

- **[Download JSON](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/api_nano_banana_pro_3_layer_split.json)** — save it, then drag it onto the ComfyUI canvas (or *Workflow → Open*).
- [View on GitHub](https://github.com/Comfy-Org/workflow_templates/blob/main/templates/api_nano_banana_pro_3_layer_split.json)

## Details

| | |
|---|---|
| Name | `api_nano_banana_pro_3_layer_split` |
| Category | Foundation › Image Tools |
| Output | image |
| Models | Nano Banana Pro 3 |
| Tags | API, Layer Decompose |
| Type | API |
| Date | 2026-12-08 |
| Author | ComfyUI |
| Min ComfyUI version | 0.47.5 |
| Usage | 0 |
| Nodes | 5 |

## Inputs & outputs

| Direction | Node | Media | File |
|---|---|---|---|
| input | `LoadImage` #1 | image | jackal_street.png |
| output | `SaveImage` #3 | image | api_nano_banana_pro_3_layer_split.png |

## Nodes used

| Node | Count | Pack |
|---|---|---|
| `GeminiNanoBanana3` | 1 |  |
| `LoadImage` | 1 |  |
| `MarkdownNote` | 1 |  |
| `SaveImage` | 1 |  |
| `SaveText` | 1 |  |

## Notes embedded in the workflow

<details><summary>MarkdownNote</summary>

## Input Asset

- [jackal_street.png](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/refs/heads/main/input/jackal_street.png)

## How to use

1. Connect the image to `images.image_1`.
2. List the elements to separate in the prompt, for example "background plate, the vending cart, the ice cream cone, the jackal and the small black dog".
3. Run the workflow. One run returns the background plate plus one transparent layer per subject, all at the same size, so they arrive as a single batch and `Save Image` writes one file per layer.
4. Add `Image From Batch` with `length` set to 1 to work on a single layer.

The number of layers comes from the prompt. The layers are a re-render, not a pixel-exact cut-out, so elements can shift slightly. Allow up to about 300 seconds per run, or set `thinking_level` to `MINIMAL` for a faster draft.

## Report Issue

- Cannot run / runtime errors: [ComfyUI/issues](https://github.com/comfyanonymous/ComfyUI/issues)
- UI / frontend issues: [ComfyUI_frontend/issues](https://github.com/Comfy-Org/ComfyUI_frontend/issues)
- Workflow issues: [workflow_templates/issues](https://github.com/Comfy-Org/workflow_templates/issues)

</details>
