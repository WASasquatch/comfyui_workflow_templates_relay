# Tripo H3.5: Text to Model

[← 3D & Textures](README.md) · [All categories](../README.md) · [All templates](../all.md) · [Open in browser](https://wasasquatch.github.io/comfyui_workflow_templates_relay/#t=api_tripo3_5_text_to_model)

<img src="https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/api_tripo3_5_text_to_model-1.webp" width="360" alt="Tripo H3.5: Text to Model api_tripo3_5_text_to_model-1.webp">

> Generate a production-ready 3D model from a text prompt with Tripo H3.5, with high-density geometry and PBR materials. The optional upscale step sharpens the generated concept image before it is modelled.

## Get the workflow

- **[Download JSON](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/api_tripo3_5_text_to_model.json)** — save it, then drag it onto the ComfyUI canvas (or *Workflow → Open*).
- [View on GitHub](https://github.com/Comfy-Org/workflow_templates/blob/main/templates/api_tripo3_5_text_to_model.json)

## Details

| | |
|---|---|
| Name | `api_tripo3_5_text_to_model` |
| Category | Foundation › 3D & Textures |
| Output | 3d |
| Models | Tripo |
| Tags | 3D, API, Text to 3D |
| Type | API |
| Date | 2026-11-30 |
| Author | ComfyUI |
| Min ComfyUI version | 0.46.5 |
| Usage | 0 |
| Nodes | 7 |

## Inputs & outputs

| Direction | Node | Media | File |
|---|---|---|---|
| output | `SaveGLB` #2 | 3d | 3d/Tripo3.5_t2m.glb |

## Nodes used

| Node | Count | Pack |
|---|---|---|
| `MarkdownNote` | 1 |  |
| `SaveGLB` | 1 |  |
| `TripoConversionNode` | 1 | comfy-core |
| `TripoRetargetNode` | 1 | comfy-core |
| `TripoRigNode` | 1 | comfy-core |
| `TripoTextToModelNodeV2` | 1 |  |
| `TripoTextureNodeV2` | 1 |  |

## Notes embedded in the workflow

<details><summary>Note</summary>

# Tripo H3.5: Text to Model

Describe the object in `prompt` to generate a textured 3D model. The node returns a GLB or FBX mesh plus a task id you can feed into the Tripo Rig and Retarget nodes.

## model_version

`v3.5-20261108` is the H3.5 model and the default in this template. It resolves thin parts and recessed shapes better than `v3.1-20260211`; `v3.0-20250812` is the lightest option.

## upscale

Upscales the input before modelling (on Text to Model, the generated concept image). Real gain on sources under roughly 256 px, little above that. Only available with `v3.5-20261108`.

## Geometry and texture

`face_limit` -1 lets Tripo decide: about 1.4M faces on v3.1 and 1.9M on v3.5, with 2M on standard and 4.7M on detailed geometry. `quad` requests a quad mesh, which Tripo silently clamps at 150,000 faces. `geometry_quality` detailed and `texture_quality` detailed or extreme each add cost.

## Report Issue

Note: if this workflow does not run, first make sure ComfyUI is up to date and its models are prepared ([update guide](https://docs.comfy.org/installation/update_comfyui)).

1. **Desktop**: on the build's Overview tab click **Update**; if a node or feature is still missing, switch the update channel there to **Latest on GitHub** and update again (Stable is the default).
2. **Portable**: run `update/update_comfyui.bat`.
3. **Manual install**: `git checkout master && git pull` in the ComfyUI folder.
4. **Comfy Cloud**: follows stable releases only, so this template may not be available there yet.

- Cannot run / runtime errors: [ComfyUI/issues](https://github.com/comfyanonymous/ComfyUI/issues)
- UI / frontend issues: [ComfyUI_frontend/issues](https://github.com/Comfy-Org/ComfyUI_frontend/issues)
- Workflow issues: [workflow_templates/issues](https://github.com/Comfy-Org/workflow_templates/issues)
- API nodes: [docs.comfy.org/troubleshooting/overview](https://docs.comfy.org/troubleshooting/overview)

</details>
