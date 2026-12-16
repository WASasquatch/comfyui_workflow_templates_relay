# Hi3D 3.0: Split Model

[← 3D & Textures](README.md) · [All categories](../README.md) · [All templates](../all.md) · [Open in browser](https://wasasquatch.github.io/comfyui_workflow_templates_relay/#t=api_hi3d_split_model)

<img src="https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/api_hi3d_split_model-1.webp" width="360" alt="Hi3D 3.0: Split Model api_hi3d_split_model-1.webp"> <img src="https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/api_hi3d_split_model-2.webp" width="360" alt="Hi3D 3.0: Split Model api_hi3d_split_model-2.webp">

> Cut a 3D model into printable parts with Hi3D 3.0. Character mode splits a figure into up to six parts with ball, dovetail or pin joints; general mode splits any mesh by shape.

## Get the workflow

- **[Download JSON](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/api_hi3d_split_model.json)** — save it, then drag it onto the ComfyUI canvas (or *Workflow → Open*).
- [View on GitHub](https://github.com/Comfy-Org/workflow_templates/blob/main/templates/api_hi3d_split_model.json)

## Details

| | |
|---|---|
| Name | `api_hi3d_split_model` |
| Category | Foundation › 3D & Textures |
| Output | 3d |
| Models | Hi3D |
| Tags | 3D, API |
| Type | API |
| Date | 2026-12-16 |
| Author | ComfyUI |
| Min ComfyUI version | 0.49.2 |
| Usage | 0 |
| Nodes | 4 |

## Inputs & outputs

| Direction | Node | Media | File |
|---|---|---|---|
| input | `Load3D` #2 | 3d | toy_knight.glb |
| output | `SaveGLB` #4 | 3d | 3d/api_hi3d_split_model.glb |

## Nodes used

| Node | Count | Pack |
|---|---|---|
| `Hi3DSplitModelNode` | 1 |  |
| `Load3D` | 1 |  |
| `MarkdownNote` | 1 |  |
| `SaveGLB` | 1 |  |

## Notes embedded in the workflow

<details><summary>MarkdownNote</summary>

# Hi3D 3.0: Split Model

Cut a model into printable parts. Every part is a separate mesh inside one GLB, so it opens as a kit in any 3D viewer or slicer.

## Input Asset

- [toy_knight.glb](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/refs/heads/main/input/toy_knight.glb)

## Modes

| mode | inputs | what it does |
|---|---|---|
| `character` | `template`, `joint`, `merge_joints` | splits a figure along a part layout: from 2 parts up to 6 (head, torso, 2 arms, 2 legs) |
| `general` | `detail` | splits any model into parts by shape, `detail` sets how finely (`low` / `medium` / `high`) |

- `joint`: connection style between parts: `none`, `ball`, `dovetail` or `pin` (character mode only).
- `merge_joints`: attaches the joints to the parts instead of making them separate pieces; ignored when `joint` is `none`.
- `seed`: only decides whether the node re-runs; results are non-deterministic.
- Input can be GLB, STL or OBJ, up to 200 MB.

## Report Issue

Note: Please update ComfyUI first ([guide](https://docs.comfy.org/installation/update_comfyui)) and prepare the input asset.

- Cannot run / runtime errors: [ComfyUI/issues](https://github.com/comfyanonymous/ComfyUI/issues)
- UI / frontend issues: [ComfyUI_frontend/issues](https://github.com/Comfy-Org/ComfyUI_frontend/issues)
- Workflow issues: [workflow_templates/issues](https://github.com/Comfy-Org/workflow_templates/issues)

</details>
