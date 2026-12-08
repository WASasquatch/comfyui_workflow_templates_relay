# Nano Banana Pro 3: Image Edit

[← Image](README.md) · [All categories](../README.md) · [All templates](../all.md) · [Open in browser](https://wasasquatch.github.io/comfyui_workflow_templates_relay/#t=api_nano_banana_pro_3_image_edit)

<img src="https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/api_nano_banana_pro_3_image_edit-1.webp" width="360" alt="Nano Banana Pro 3: Image Edit api_nano_banana_pro_3_image_edit-1.webp">

> Edit images with Nano Banana Pro 3: load a picture, describe the change in plain language, and the workflow returns the edited image. Up to 14 references per call, native alpha for cut-outs, and auto aspect ratio that follows the first input.

## Get the workflow

- **[Download JSON](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/api_nano_banana_pro_3_image_edit.json)** — save it, then drag it onto the ComfyUI canvas (or *Workflow → Open*).
- [View on GitHub](https://github.com/Comfy-Org/workflow_templates/blob/main/templates/api_nano_banana_pro_3_image_edit.json)

## Details

| | |
|---|---|
| Name | `api_nano_banana_pro_3_image_edit` |
| Category | Foundation › Image |
| Output | image |
| Models | Nano Banana Pro 3 |
| Tags | API, Image, Image Edit |
| Type | API |
| Date | 2026-12-08 |
| Author | ComfyUI |
| Min ComfyUI version | 0.47.5 |
| Usage | 0 |
| Nodes | 5 |

## Inputs & outputs

| Direction | Node | Media | File |
|---|---|---|---|
| input | `LoadImage` #1 | image | nano_banana_3_pool_base.jpg |
| output | `SaveImage` #4 | image | api_nano_banana_pro_3_image_edit.png |

## Nodes used

| Node | Count | Pack |
|---|---|---|
| `GeminiNanoBanana3` | 1 |  |
| `ImageCompare` | 1 |  |
| `LoadImage` | 1 |  |
| `MarkdownNote` | 1 |  |
| `SaveImage` | 1 |  |

## Notes embedded in the workflow

<details><summary>MarkdownNote</summary>

## Input Asset

- [nano_banana_3_pool_base.jpg](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/refs/heads/main/input/nano_banana_3_pool_base.jpg)

## How to use

1. Load your image into `Load Image`.
2. Describe the first change in stage 1 and the next change in stage 2. Stage 2 edits the result of stage 1, not the original.
3. To keep going, add another `Nano Banana 3` node and wire the previous node's `image` output into its `images.image_1`.
4. Run the workflow. `Save Image` writes the final stage.

Keep each stage small: long chains drift and soften the image. Each stage accepts up to 14 references. With `aspect_ratio` on `auto`, the output follows the first input's ratio, so pick an explicit ratio for small or odd-sized inputs. `background` on `transparent` returns a cut-out.

## Report Issue

- Cannot run / runtime errors: [ComfyUI/issues](https://github.com/comfyanonymous/ComfyUI/issues)
- UI / frontend issues: [ComfyUI_frontend/issues](https://github.com/Comfy-Org/ComfyUI_frontend/issues)
- Workflow issues: [workflow_templates/issues](https://github.com/Comfy-Org/workflow_templates/issues)

</details>
