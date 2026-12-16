# Meshy 7.5: Text to Model

[← 3D & Textures](README.md) · [All categories](../README.md) · [All templates](../all.md) · [Open in browser](https://wasasquatch.github.io/comfyui_workflow_templates_relay/#t=api_meshy7_5_text_to_model)

<img src="https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/api_meshy7_5_text_to_model-1.webp" width="360" alt="Meshy 7.5: Text to Model api_meshy7_5_text_to_model-1.webp"> <img src="https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/api_meshy7_5_text_to_model-2.webp" width="360" alt="Meshy 7.5: Text to Model api_meshy7_5_text_to_model-2.webp">

> Describe an object and Meshy 7.5 builds a textured 3D mesh from scratch, with baked normal, roughness and base colour maps ready for a game engine, a product page or a 3D print. Ultra mode adds a refinement pass that rebuilds fine surface detail such as stitching, engraving and scales as real geometry, at 2k or 4k.

## Get the workflow

- **[Download JSON](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/api_meshy7_5_text_to_model.json)** — save it, then drag it onto the ComfyUI canvas (or *Workflow → Open*).
- [View on GitHub](https://github.com/Comfy-Org/workflow_templates/blob/main/templates/api_meshy7_5_text_to_model.json)

## Details

| | |
|---|---|
| Name | `api_meshy7_5_text_to_model` |
| Category | Foundation › 3D & Textures |
| Output | 3d |
| Models | Meshy |
| Tags | API, Text to 3D |
| Type | API |
| Date | 2026-12-13 |
| Author | ComfyUI |
| Min ComfyUI version | 0.47.5 |
| Usage | 0 |
| Nodes | 6 |

## Inputs & outputs

| Direction | Node | Media | File |
|---|---|---|---|
| output | `SaveGLB` #14 | 3d | 3d/api_meshy7_5_text_to_model.glb |

## Nodes used

| Node | Count | Pack |
|---|---|---|
| `MeshyAnimateModelNode` | 1 | comfy-core |
| `MeshyRefineNode` | 1 | comfy-core |
| `MeshyRigModelNode` | 1 | comfy-core |
| `MeshyTextToModelNode` | 1 | comfy-core |
| `MeshyTextureNode` | 1 | comfy-core |
| `SaveGLB` | 1 |  |
