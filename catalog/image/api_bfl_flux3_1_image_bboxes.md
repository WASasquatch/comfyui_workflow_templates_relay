# FLUX 3.1 Image: Bounding Box Edit

[← Image](README.md) · [All categories](../README.md) · [All templates](../all.md) · [Open in browser](https://wasasquatch.github.io/comfyui_workflow_templates_relay/#t=api_bfl_flux3_1_image_bboxes)

<img src="https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/api_bfl_flux3_1_image_bboxes-1.webp" width="360" alt="FLUX 3.1 Image: Bounding Box Edit api_bfl_flux3_1_image_bboxes-1.webp">

> Change one object and leave the rest of the photo alone with FLUX 3.1 Image. Draw a box over the area with Create Bounding Boxes, write the change into that box, and the boxes are passed to the model as its layout table; background boxes first so foreground elements sit on top. Output keeps the input size and framing. One image is output up to 4K. Ideal for swapping a prop, recolouring one garment, or turning a background detail into something else without losing the approved frame.

## Get the workflow

- **[Download JSON](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/api_bfl_flux3_1_image_bboxes.json)** — save it, then drag it onto the ComfyUI canvas (or *Workflow → Open*).
- [View on GitHub](https://github.com/Comfy-Org/workflow_templates/blob/main/templates/api_bfl_flux3_1_image_bboxes.json)

## Details

| | |
|---|---|
| Name | `api_bfl_flux3_1_image_bboxes` |
| Category | Foundation › Image |
| Output | image |
| Models | FLUX 3.1 Image |
| Tags | API, Image Edit |
| Type | API |
| Date | 2026-12-03 |
| Author | ComfyUI |
| Min ComfyUI version | 0.47.2 |
| Usage | 176 |
| Nodes | 8 |

## Inputs & outputs

| Direction | Node | Media | File |
|---|---|---|---|
| input | `LoadImage` #2 | image | woman_with_flower_swim_shot.png |
| output | `SaveImageAdvanced` #6 | image | api_bfl_flux3_1_image_bboxes.png |

## Nodes used

| Node | Count | Pack |
|---|---|---|
| `CreateBoundingBoxes` | 1 |  |
| `Flux31ImageNode` | 1 |  |
| `Flux3LayoutPrompt` | 1 |  |
| `ImageCompare` | 1 |  |
| `LoadImage` | 1 |  |
| `MarkdownNote` | 1 |  |
| `PreviewAny` | 1 |  |
| `SaveImageAdvanced` | 1 |  |

## Notes embedded in the workflow

<details><summary>MarkdownNote</summary>

## Input Asset

- [woman_with_flower_swim_shot.png](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/refs/heads/main/input/woman_with_flower_swim_shot.png)

**FLUX 3.1 Image - editing inside boxes**

Draw a box, describe what happens inside it, and the rest of the photo stays. Boxes are how you point at one object instead of the whole frame.

**How to use it**
1. `Load Image` starts with the sample swimmer shot - swap in your own photo.
2. In `Create Bounding Boxes`, left-click and drag over the area to change, then write the change into that box's `desc`. Background boxes first, foreground last, one box per element.
3. `FLUX 3 Image Layout Prompt` adds that table after its own text, and that text is the caption, so state the rule there: change only what the boxes describe, keep everything else as it is.
4. Set the canvas width and height in `Create Bounding Boxes` to the aspect ratio of your output: the 0-1000 grid stretches with the frame, so a mismatched canvas puts boxes in the wrong place.
5. `match image 1` on aspect ratio and resolution keeps your framing and size, so boxes land where you drew them.

**Notes**
- Boxes guide placement, they do not clip. A box that is almost empty gets expanded to about 10% of the frame, so give new elements a real box.
- To add, replace, remove or restyle several things, draw several boxes.
- `mask` is the hard version: white may change, black stays exactly as it is.
- Anything you do not box and do not mention can still be repainted, so name your anchors.

</details>
