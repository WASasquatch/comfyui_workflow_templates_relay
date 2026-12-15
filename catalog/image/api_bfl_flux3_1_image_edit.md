# FLUX 3.1 Image: Image Edit

[← Image](README.md) · [All categories](../README.md) · [All templates](../all.md) · [Open in browser](https://wasasquatch.github.io/comfyui_workflow_templates_relay/#t=api_bfl_flux3_1_image_edit)

<img src="https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/api_bfl_flux3_1_image_edit-1.webp" width="360" alt="FLUX 3.1 Image: Image Edit api_bfl_flux3_1_image_edit-1.webp">

> Edit a photo by describing a single change with FLUX 3.1 Image and keep everything else: restyle hair, swap the outfit, or replace the scene while the face, pose and light direction stay put. Output matches the input size and framing, so the result can be fed straight back in for the next edit in a chain. One image is output up to 4K. Ideal for look development, wardrobe tests and location changes on an approved shot.

## Get the workflow

- **[Download JSON](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/api_bfl_flux3_1_image_edit.json)** — save it, then drag it onto the ComfyUI canvas (or *Workflow → Open*).
- [View on GitHub](https://github.com/Comfy-Org/workflow_templates/blob/main/templates/api_bfl_flux3_1_image_edit.json)

## Details

| | |
|---|---|
| Name | `api_bfl_flux3_1_image_edit` |
| Category | Foundation › Image |
| Output | image |
| Models | FLUX 3.1 Image |
| Tags | Image Edit, API |
| Type | API |
| Date | 2026-12-03 |
| Author | ComfyUI |
| Min ComfyUI version | 0.47.2 |
| Usage | 1120 |
| Nodes | 5 |

## Inputs & outputs

| Direction | Node | Media | File |
|---|---|---|---|
| input | `LoadImage` #1 | image | fashion_model_orange_beaded_shirt.png |
| output | `SaveImageAdvanced` #3 | image | api_bfl_flux3_1_image_edit.png |

## Nodes used

| Node | Count | Pack |
|---|---|---|
| `Flux31ImageNode` | 1 |  |
| `ImageCompare` | 1 |  |
| `LoadImage` | 1 |  |
| `MarkdownNote` | 1 |  |
| `SaveImageAdvanced` | 1 |  |

## Notes embedded in the workflow

<details><summary>MarkdownNote</summary>

## Input Asset

- [fashion_model_orange_beaded_shirt.png](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/refs/heads/main/input/fashion_model_orange_beaded_shirt.png)

**FLUX 3.1 Image - editing with an instruction**

Describe the change in one instruction, then say what must stay: the node expands the prompt and repaints only what you name.

**Referring to images**
- Connected images are called `image 1`, `image 2`, ... in slot order, whatever their file names. Write that name into the sentence: "in image 1, give the woman the coat from image 2".
- `image 1` is the one a mask or `match image 1` applies to, and it sets the framing of the result.
- Boxes from Create Bounding Boxes are cited as `<box_1>`, `<box_2>` in row order.

**Phrasing**
- Ask for a physical outcome: "replace the sleek pulled-back hair with a blunt bob and a heavy fringe" beats "different hair".
- Close with anchors: "keep her face, skin and the shirt exactly as they are". Anything unnamed can be repainted, so repeat the anchors on every pass.
- `mask` white areas may change, black areas stay.

**Controls**
- `quality` for text, fine detail and many references; `fast` for volume.
- `match image 1` keeps the input size and framing, so a result can be fed straight back in.
- `grounding` off for pure edits, `auto` only when the instruction names a real place or product.

</details>
