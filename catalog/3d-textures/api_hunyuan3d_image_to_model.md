# Hy3D: Image to Model

[← 3D & Textures](README.md) · [All categories](../README.md) · [All templates](../all.md) · [Open in browser](https://wasasquatch.github.io/comfyui_workflow_templates_relay/#t=api_hunyuan3d_image_to_model)

<img src="https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/api_hunyuan3d_image_to_model-1.webp" width="360" alt="Hy3D: Image to Model api_hunyuan3d_image_to_model-1.webp">

> Upload an image to generate a 3D model with geometry and PBR textures.

## Get the workflow

- **[Download JSON](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/api_hunyuan3d_image_to_model.json)** — save it, then drag it onto the ComfyUI canvas (or *Workflow → Open*).
- [View on GitHub](https://github.com/Comfy-Org/workflow_templates/blob/main/templates/api_hunyuan3d_image_to_model.json)

## Details

| | |
|---|---|
| Name | `api_hunyuan3d_image_to_model` |
| Category | Foundation › 3D & Textures |
| Output | 3d |
| Models | Hunyuan3D |
| Tags | 3D, API, Image to 3D |
| Type | API |
| Date | 2026-05-21 |
| Author | ComfyUI |
| Min ComfyUI version | 0.23.0 |
| Usage | 26 |
| Nodes | 10 |

## Inputs & outputs

| Direction | Node | Media | File |
|---|---|---|---|
| input | `LoadImage` #1 | image | pink_robot_front.png |
| input | `LoadImage` #10 | image | pink_robot_back.png |

## Nodes used

| Node | Count | Pack |
|---|---|---|
| `SaveImage` | 4 | comfy-core |
| `LoadImage` | 2 | comfy-core |
| `SaveGLB` | 2 | comfy-core |
| `MarkdownNote` | 1 |  |
| `TencentImageToModelNode` | 1 | comfy-core |

## Notes embedded in the workflow

<details><summary>MarkdownNote</summary>

## Input Assets

- [pink_robot_front.png](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/refs/heads/main/input/pink_robot_front.png)
- [pink_robot_back.png](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/refs/heads/main/input/pink_robot_back.png)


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
