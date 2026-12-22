# Meshy: Edit Model

[← 3D & Textures](README.md) · [All categories](../README.md) · [All templates](../all.md) · [Open in browser](https://wasasquatch.github.io/comfyui_workflow_templates_relay/#t=api_meshy_edit_model)

<img src="https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/api_meshy_edit_model-1.webp" width="360" alt="Meshy: Edit Model api_meshy_edit_model-1.webp">

> Use a rear-view reference and a prompt to add wings to a robot. Load an existing watertight, untextured GLB and save the edited model.

## Get the workflow

- **[Download JSON](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/api_meshy_edit_model.json)** — save it, then drag it onto the ComfyUI canvas (or *Workflow → Open*).
- [View on GitHub](https://github.com/Comfy-Org/workflow_templates/blob/main/templates/api_meshy_edit_model.json)

## Details

| | |
|---|---|
| Name | `api_meshy_edit_model` |
| Category | Foundation › 3D & Textures |
| Output | 3d |
| Models | Meshy |
| Tags | 3D, API |
| Type | API |
| Date | 2026-12-22 |
| Author | ComfyUI |
| Min ComfyUI version | 0.49.0 |
| Usage | 0 |
| Nodes | 5 |

## Inputs & outputs

| Direction | Node | Media | File |
|---|---|---|---|
| input | `Load3DAdvanced` #1 | 3d | meshy_orbit_robot.glb |
| input | `LoadImage` #5 | image | meshy_wing_reference.png |
| output | `SaveGLB` #3 | 3d | 3d/api_meshy_edit_model.glb |

## Nodes used

| Node | Count | Pack |
|---|---|---|
| `Load3DAdvanced` | 1 |  |
| `LoadImage` | 1 | comfy-core |
| `MarkdownNote` | 1 |  |
| `MeshyEditModelNode` | 1 |  |
| `SaveGLB` | 1 |  |

## Notes embedded in the workflow

<details><summary>Meshy: Edit Model</summary>

## Input Asset

[Robot GLB](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/refs/heads/main/input/meshy_orbit_robot.glb) · [Wing reference](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/refs/heads/main/input/meshy_wing_reference.png)

Place both files in the ComfyUI input folder or upload them in the two loaders.

## About this workflow

The GLB provides the original shape. The rear view shows the wings to add. Describe the change in one sentence.

- Use a watertight, untextured GLB or disconnect **model_3d** and supply a Meshy task ID.
- Replace the reference in **Load Image**. Connect up to five images. For text alone, disconnect the image and rewrite the prompt.

The result is an untextured, high-poly GLB. It can exceed the rigging limit. For color and materials, connect the output **meshy_task_id** to **Meshy: Texture Model**. Editing and texturing are billed separately.

## Report Issue

[Report a workflow issue](https://github.com/Comfy-Org/workflow_templates/issues/new)

</details>
