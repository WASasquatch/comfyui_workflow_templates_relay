# Arrow2: Image to SVG

[← Vector](README.md) · [All categories](../README.md) · [All templates](../all.md) · [Open in browser](https://wasasquatch.github.io/comfyui_workflow_templates_relay/#t=api_quiver_arrow2_image_to_svg)

<img src="https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/api_quiver_arrow2_image_to_svg-1.webp" width="360" alt="Arrow2: Image to SVG api_quiver_arrow2_image_to_svg-1.webp"> <img src="https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/api_quiver_arrow2_image_to_svg-2.webp" width="360" alt="Arrow2: Image to SVG api_quiver_arrow2_image_to_svg-2.webp">

> Convert a raster image into a clean, editable SVG vector using Arrow 2, taking one image and returning one vector output. The model produces cleaner geometry and stronger composition with fewer control points. Ideal for vectorizing sketches, logos, and line art, or preparing scalable brand and product assets.

## Get the workflow

- **[Download JSON](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/api_quiver_arrow2_image_to_svg.json)** — save it, then drag it onto the ComfyUI canvas (or *Workflow → Open*).
- [View on GitHub](https://github.com/Comfy-Org/workflow_templates/blob/main/templates/api_quiver_arrow2_image_to_svg.json)

## Details

| | |
|---|---|
| Name | `api_quiver_arrow2_image_to_svg` |
| Category | Foundation › Vector |
| Output | image |
| Models | Quiver |
| Tags | API, Vector |
| Type | API |
| Date | 2026-09-23 |
| Author | ComfyUI |
| Min ComfyUI version | 0.39.2 |
| Usage | 16 |
| Nodes | 4 |

## Inputs & outputs

| Direction | Node | Media | File |
|---|---|---|---|
| input | `LoadImage` #22 | image | retro_office_car_scene.png |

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

- [retro_office_car_scene.png](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/refs/heads/main/input/retro_office_car_scene.png)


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
