# Rodin 3D: Rigging

[← 3D & Textures](README.md) · [All categories](../README.md) · [All templates](../all.md) · [Open in browser](https://wasasquatch.github.io/comfyui_workflow_templates_relay/#t=api_rodin3d_rigging)

<img src="https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/api_rodin3d_rigging-1.webp" width="360" alt="Rodin 3D: Rigging api_rodin3d_rigging-1.webp">

> Turn one image into an animated 3D character: build the model with Rodin Gen-2.5, then add a humanoid skeleton, skin weights and a stock animation, saved as a rigged GLB.

## Get the workflow

- **[Download JSON](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/api_rodin3d_rigging.json)** — save it, then drag it onto the ComfyUI canvas (or *Workflow → Open*).
- [View on GitHub](https://github.com/Comfy-Org/workflow_templates/blob/main/templates/api_rodin3d_rigging.json)

## Details

| | |
|---|---|
| Name | `api_rodin3d_rigging` |
| Category | Foundation › 3D & Textures |
| Output | 3d |
| Models | Rodin |
| Tags | 3D, API, Image to 3D |
| Type | API |
| Date | 2026-12-21 |
| Author | ComfyUI |
| Min ComfyUI version | 0.49.3 |
| Usage | 0 |
| Nodes | 6 |

## Inputs & outputs

| Direction | Node | Media | File |
|---|---|---|---|
| input | `LoadImage` #1 | image | racer.png |
| output | `SaveGLB` #6 | 3d | 3d/api_rodin3d_rigging_base.glb |
| output | `SaveGLB` #4 | 3d | 3d/api_rodin3d_rigging.glb |

## Nodes used

| Node | Count | Pack |
|---|---|---|
| `SaveGLB` | 2 |  |
| `LoadImage` | 1 |  |
| `MarkdownNote` | 1 |  |
| `Rodin3D_Gen25_Image` | 1 |  |
| `Rodin3D_Rigging` | 1 |  |

## Notes embedded in the workflow

<details><summary>MarkdownNote</summary>

# Rodin 3D Rigging

## Input Asset

- [racer.png](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/refs/heads/main/input/racer.png)

## About this workflow

Rodin Gen-2.5 saves the original character as `api_rodin3d_rigging_base`. Rigging uses the same task ID and saves a separate GLB with a skeleton, skin weights and a walk cycle.

## How to Use

1. Load a full-body image of one upright character facing the camera.
2. Choose a human animation or select `none` for a rig without motion. Both API steps are billed.
3. To reuse a GLB, disconnect `rodin_task_id`, connect Load 3D to `model_3d` and run only **Save GLB · Rigged model**.

</details>
