# MOSS Image: Layout to Image (API)

[← Image](README.md) · [All categories](../README.md) · [All templates](../all.md) · [Open in browser](https://wasasquatch.github.io/comfyui_workflow_templates_relay/#t=api_moss_image_layout)

<img src="https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/api_moss_image_layout-1.webp" width="360" alt="MOSS Image: Layout to Image (API) api_moss_image_layout-1.webp"> <img src="https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/api_moss_image_layout-2.webp" width="360" alt="MOSS Image: Layout to Image (API) api_moss_image_layout-2.webp">

> Design a perfume poster with separate boxes for the brand name, glass bottle and floral collage.

## Get the workflow

- **[Download JSON](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/api_moss_image_layout.json)** — save it, then drag it onto the ComfyUI canvas (or *Workflow → Open*).
- [View on GitHub](https://github.com/Comfy-Org/workflow_templates/blob/main/templates/api_moss_image_layout.json)

## Details

| | |
|---|---|
| Name | `api_moss_image_layout` |
| Category | Foundation › Image |
| Output | image |
| Models | MOSS Image |
| Tags | API, Text to Image, Layout |
| Type | API |
| Date | 2026-12-21 |
| Author | ComfyUI |
| Min ComfyUI version | 0.49.4 |
| Usage | 0 |
| Nodes | 4 |

## Inputs & outputs

| Direction | Node | Media | File |
|---|---|---|---|
| output | `SaveImage` #3 | image | api_moss_image_layout.png |

## Nodes used

| Node | Count | Pack |
|---|---|---|
| `CreateBoundingBoxes` | 1 |  |
| `MarkdownNote` | 1 |  |
| `MossImageNode` | 1 |  |
| `SaveImage` | 1 |  |

## Notes embedded in the workflow

<details><summary>MOSS Image</summary>

## About this workflow

Use **Nodes 2.0** to edit the three boxes in **Create Bounding Boxes**. Edit FORMA in the text box and the label in the bottle description. Update the main prompt to match.

Keep the canvas and output square. With **elements** connected, MOSS ignores prompt enhancement.

This partner node uses Comfy credits.

## Report Issue

[Report a template issue](https://github.com/Comfy-Org/workflow_templates/issues/new/choose)

</details>
