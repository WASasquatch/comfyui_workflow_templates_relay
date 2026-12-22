# Hy3D 3.6: Multiview to Model

[← 3D & Textures](README.md) · [All categories](../README.md) · [All templates](../all.md) · [Open in browser](https://wasasquatch.github.io/comfyui_workflow_templates_relay/#t=api_hunyuan3d_3_6_multiview_to_model)

<img src="https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/api_hunyuan3d_3_6_multiview_to_model-1.webp" width="360" alt="Hy3D 3.6: Multiview to Model api_hunyuan3d_3_6_multiview_to_model-1.webp">

> Upload up to four views of the same object to reconstruct a textured 3D model with Hy3D 3.6. Extra views improve coverage of recessed shapes. Outputs a GLB mesh, an OBJ with its texture, and the texture map.

## Get the workflow

- **[Download JSON](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/api_hunyuan3d_3_6_multiview_to_model.json)** — save it, then drag it onto the ComfyUI canvas (or *Workflow → Open*).
- [View on GitHub](https://github.com/Comfy-Org/workflow_templates/blob/main/templates/api_hunyuan3d_3_6_multiview_to_model.json)

## Details

| | |
|---|---|
| Name | `api_hunyuan3d_3_6_multiview_to_model` |
| Category | Foundation › 3D & Textures |
| Output | 3d |
| Models | Hunyuan3D |
| Tags | 3D, API, Image to 3D |
| Type | API |
| Date | 2026-11-30 |
| Author | ComfyUI |
| Min ComfyUI version | 0.46.5 |
| Usage | 45 |
| Nodes | 12 |

## Inputs & outputs

| Direction | Node | Media | File |
|---|---|---|---|
| input | `LoadImage` #2 | image | api_hunyuan3d_3_6_multiview_to_model_front.png |
| input | `LoadImage` #7 | image | api_hunyuan3d_3_6_multiview_to_model_left.png |
| input | `LoadImage` #8 | image | api_hunyuan3d_3_6_multiview_to_model_right.png |
| input | `LoadImage` #9 | image | api_hunyuan3d_3_6_multiview_to_model_back.png |
| output | `SaveGLB` #4 | 3d | 3d/hunyuan3d_3_6_multiview_to_model.glb |
| output | `SaveGLB` #5 | 3d | 3d/hunyuan3d_3_6_multiview_to_model.glb |
| output | `SaveImage` #10 | image | 3d/hunyuan3d_3_6_mv2m_roughness.png |
| output | `SaveImage` #11 | image | 3d/hunyuan3d_3_6_mv2m_normal.png |
| output | `SaveImage` #12 | image | 3d/hunyuan3d_3_6_mv2m_texture.png |
| output | `SaveImage` #13 | image | 3d/hunyuan3d_3_6_mv2m_metallic.png |

## Nodes used

| Node | Count | Pack |
|---|---|---|
| `LoadImage` | 4 |  |
| `SaveImage` | 4 |  |
| `SaveGLB` | 2 |  |
| `MarkdownNote` | 1 |  |
| `TencentHunyuan3D36ImageToModelNode` | 1 |  |

## Notes embedded in the workflow

<details><summary>MarkdownNote</summary>

# Hunyuan3D 3.6: Image to Model

Reconstruct a textured 3D model from a front-view image. The node returns a GLB mesh, an OBJ with its texture, and the texture map as a separate image.

## Input Assets

- [api_hunyuan3d_3_6_multiview_to_model_front.png](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/refs/heads/main/input/api_hunyuan3d_3_6_multiview_to_model_front.png)
- [api_hunyuan3d_3_6_multiview_to_model_left.png](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/refs/heads/main/input/api_hunyuan3d_3_6_multiview_to_model_left.png)
- [api_hunyuan3d_3_6_multiview_to_model_right.png](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/refs/heads/main/input/api_hunyuan3d_3_6_multiview_to_model_right.png)
- [api_hunyuan3d_3_6_multiview_to_model_back.png](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/refs/heads/main/input/api_hunyuan3d_3_6_multiview_to_model_back.png)

## Views

`image` is the front view. Wiring `image_left`, `image_right` or `image_back` as well is optional: more angles cover the object more completely and cost more per run.

## generate_type

- `Normal`: textured mesh. `texture_resolution` (2k / 4k / 8k) sets the texture size, `pbr` also returns metal, roughness and normal maps, `bake_lighting` bakes shading into the texture (keep it off so the model relights correctly in other 3D apps).
- `Geometry`: untextured mesh, GLB only, faster.

`face_count` is an approximate target (1000-2000000); the result can differ.

Defaults here are the cheaper ones: a single front view, 2k texture, PBR off, 500k faces.

## Report Issue

Note: if this workflow does not run, first make sure ComfyUI is up to date and its models are prepared ([update guide](https://docs.comfy.org/installation/update_comfyui)).

1. **Desktop**: on the build's Overview tab click **Update**; if a node or feature is still missing, switch the update channel there to **Latest on GitHub** and update again (Stable is the default).
2. **Portable**: run `update/update_comfyui.bat`.
3. **Manual install**: `git checkout master && git pull` in the ComfyUI folder.
4. **Comfy Cloud**: follows stable releases only, so this template may not be available there yet.

- Cannot run / runtime errors: [ComfyUI/issues](https://github.com/comfyanonymous/ComfyUI/issues)
- UI / frontend issues: [ComfyUI_frontend/issues](https://github.com/Comfy-Org/ComfyUI_frontend/issues)
- Workflow issues: [workflow_templates/issues](https://github.com/Comfy-Org/workflow_templates/issues)
- API nodes: [docs.comfy.org/troubleshooting/api-nodes](https://docs.comfy.org/troubleshooting/overview)

</details>
